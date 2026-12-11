# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Phan Hải Đăng · MSSV: 2A202603409 · Máy đo (CPU, số lõi, OS, Python): i7-7700HQ, 4 nhân 8 luồng, Windows 10, Python 3.13.14

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:
- **SLI đã chọn** (gắn với SLO trong `submission/slo.json`: availability ≥ 99%, TTFT p95 ≤ 800 ms trên cửa sổ 30 ngày):
  - **Availability SLI**: tỉ lệ request trả về thành công (HTTP 200) trên tổng số request hợp lệ (`success_rate`), kết hợp theo dõi `good_rate` (tỉ lệ request vừa thành công vừa có TTFT ≤ 800 ms).
  - **Latency SLI**: tỉ lệ request có TTFT ≤ 800 ms, theo dõi qua phân vị đuôi `ttft_ms.p95` (thay vì trung bình để không che giấu độ trễ phần đuôi).
  - Số đo baseline trong `results/baseline.json` (137 request): `success_rate = 1.0`, `good_rate = 1.0`, `ttft_ms.p95 = 190.3 ms` (p50 = 139.0 ms, p99 = 296.0 ms), `tpot_ms.p95 = 8.67 ms` (p50 = 8.57 ms) — đều đạt SLO.
- **Lý do tách TTFT và TPOT thay vì gộp chung một "latency"**:
  - Về trải nghiệm người dùng (streaming): TTFT phản ánh thời gian chờ đợi đến khi thấy token đầu tiên, còn TPOT phản ánh độ mượt/tốc độ sinh từng token tiếp theo.
  - Về cơ chế hệ thống: hai chỉ số bị chi phối bởi hai pha/nút thắt khác nhau — TTFT chịu ảnh hưởng từ hàng đợi, retry/backoff và pha *prefill*, còn TPOT chịu ảnh hưởng từ pha *decode* (decode slot/băng thông sinh token). Hai mục tiêu này tối ưu theo hai hướng khác nhau, và nếu gộp thành tổng độ trễ (`total_ms`) thì sẽ phụ thuộc vào độ dài `output_tokens` (câu trả lời dài dễ bị tính là chậm dù TTFT vẫn rất nhanh).

**A2.** p95 TTFT tự tính và so với `results/baseline.json`: Tự đọc `n = 137` bản ghi `ttft_ms` từ `results/baseline.requests.jsonl` và sắp xếp tăng dần:
- Dùng chỉ số `int(0.95 * n) = 130` (giống hàm `pct` trong `vlab/gateway.py`) hoặc công thức nearest-rank `ceil(0.95 * n) - 1 = 130`: p95 TTFT = **190,3 ms** — **khớp hoàn toàn** với `ttft_ms.p95 = 190.3` trong `results/baseline.json`.
- Dùng nội suy tuyến tính `statistics.quantiles(xs, n=100)[94]`: p95 TTFT = **190,82 ms** — lệch `+0,52 ms` so với `results/baseline.json` do khác định nghĩa phân vị (`gateway.py` lấy phần tử rời rạc tại chỉ số `min(len(s) - 1, int(q * len(s)))` thay vì nội suy giữa hai phần tử lân cận).

**A3.** Error budget 30 ngày của 99% (phút, số request lỗi ở 300 req/phút): 432 phút, 129600 request

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | `0.7681` / `168.6 ms` / `1.0` | `0.0` / `null` / `1.0` | `0.8519` / `197.4 ms` / `1.0` |
| + Retry/Backoff (`max_attempts=3`, `base=0.1s`, `cap=0.4s`, full jitter) | `1.0` / `288.4 ms` / `1.29` | `0.0` / `null` / `3.0` | `0.9136` / `1152.4 ms` / `1.309` |
| + Fallback (`fallback_model="fallback-small"`) | `1.0` / `274.2 ms` / `1.29` | `1.0` / `351.7 ms` / `4.0` | `0.9753` / `3159.7 ms` / `1.593` |
| + `CircuitBreaker` (`threshold=5`, `reset_s=2.0`, `results/chaos.json`) | `1.0` / `254.4 ms` / `1.29` | `1.0` / `268.9 ms` / `1.304` | `0.9506` / `2215.6 ms` / `1.506` |

- Giải thích cơ chế ở `outage`: khi mới bật `fallback-small` mà chưa có `CircuitBreaker`, mọi request vẫn phải gọi đủ `max_attempts = 3` lần vào `main-large` đang sập rồi mới chuyển sang fallback (tổng `3 + 1 = 4` provider calls/request → `amplification = 4.0`, TTFT p95 tăng lên `351.7 ms`). Khi bật `CircuitBreaker`, sau 5 lỗi liên tiếp mạch chuyển sang `open` và ngắt nhanh để request nhảy thẳng sang `fallback-small` (`fallback_share = 1.0`), chỉ gửi 1 probe sau mỗi `2.0 s`, nên `amplification` giảm mạnh từ `4.0` xuống `1.304` và p95 TTFT giảm xuống `268.9 ms`.

**B2.** Status được retry và lý do:
- **Các mã cho retry** (`is_retryable` dùng allowlist `{429, 500, 502, 503, 504}`): `500, 502, 503, 504` là lỗi tạm thời phía server/mạng, còn `429` báo tạm thời vượt rate limit — thử lại sau một khoảng backoff có khả năng cho ra kết quả thành công.
- **Các mã không retry** (`400, 401, 403, 404` và các lỗi `4xx` khác): đây là lỗi cố định từ phía client (payload sai, thiếu/sai API key, không có quyền, sai đường dẫn), thử lại bao nhiêu lần vẫn thất bại y hệt.
- **Tác hại nếu retry `400` hoặc `401`**: tạo tải rác lên provider (tăng `amplification` vô ích), kéo dài độ trễ phản hồi cho user, đốt quota rate limit, làm `CircuitBreaker` ghi nhận lỗi liên tiếp và có thể mở mạch nhầm ảnh hưởng tới các request hợp lệ khác; riêng `401` lặp lại liên tục còn dễ kích hoạt cơ chế chặn/khoá bảo mật.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:
- Số đo so sánh kịch bản `ratelimit`: ở bản starter (`results/before/chaos.json`) `success_rate = 0.8519`, `good_rate = 0.8519`, `ttft_ms.p95 = 197.4 ms`, `amplification = 1.0`. Khi retry và chờ đúng `retry-after` (`results/chaos.json`), `success_rate` tăng lên `0.9506` (`+9,87%`), nhưng vì thời gian ngủ theo `retry-after` (≥ 1 s) cộng thẳng vào TTFT của client nên `ttft_ms.p95` vọt lên `2215.6 ms` (vượt SLO 800 ms) và `good_rate` giảm xuống `0.8025` (`amplification = 1.506`, `fallback_share = 0.039`).
- **Lựa chọn đánh đổi**: chọn **giữ tôn trọng `retry-after`** thay vì bắn retry sớm bất chấp rate limit. Khi upstream đang quá tải hoặc throttle, bắn thêm request dồn dập không giúp ích mà còn tạo retry storm làm nặng thêm sự cố và kéo dài thời gian hồi phục. Chấp nhận hy sinh TTFT tạm thời để cứu `success_rate` và bảo vệ provider; còn để tránh chạm `429` ngay từ đầu thì kiểm soát lưu lượng theo từng tenant ngay tại gateway (Phần C).

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:
- **Từ capacity của provider**: `main-large` có `6` decode slots, thời gian phục vụ trung bình đo ở `results/baseline.requests.jsonl` là `W ≈ 0,407 s` (`total_ms` trung bình `407,25 ms`) → công suất tối đa toàn hệ thống xấp xỉ `6 / 0,407 ≈ 14,7–15 req/s`.
- **`tenant_rate_per_s = 10.0`**: giới hạn mỗi tenant tối đa khoảng 2/3 tổng capacity, đủ chặn `noisy` (từ `30 req/s` xuống `10 req/s`) để chừa dư ~`5 req/s` cho `shop` chạy bình thường ở `fairness`, đồng thời vẫn lớn hơn tải `8 req/s` của `shop` ở `baseline`/`chaos` nên không bóp nhầm lưu lượng hợp lệ.
- **`tenant_burst = 8`**: cho phép hấp thụ các cụm burst ngắn của lưu lượng Poisson hợp lệ (tương đương ~0,8 s lưu lượng ở mức `10 req/s`), nhưng đủ nhỏ để `noisy` không xả ngập 6 slot ngay giây đầu tiên.
- **`max_inflight = 10`**: giữ 6 decode slots luôn đầy tải và chỉ cho phép hàng đợi tối đa `4` request (`10 - 6`), thời gian chờ thêm tối đa khoảng `4 / 15 ≈ 0,27 s` + prefill ~`0,12 s` vẫn xa dưới SLO TTFT `800 ms`.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:
- **Cơ chế**: khi vượt quá `6` decode slots mà vẫn nhận request vào xếp hàng (request queueing), hàng đợi phình dài khiến thời gian chờ cộng dồn đẩy TTFT vượt xa SLO `800 ms`; lúc đó provider làm việc hết công suất nhưng hầu hết request hoàn thành đều đã quá hạn (goodput sụp). Ngược lại, từ chối sớm (fail fast bằng `429` từ token bucket và `503` từ load shedding) giúp client bị từ chối biết ngay để xử lý/retry sau, còn các request được nhận vào có hàng đợi ngắn nên đều đạt SLO TTFT.
- **Số đo trước và sau**:
  - Trước (`results/before/fairness.json`): `shop` có `good_rate = 0.1111`, `ttft_ms.p95 = 9976.9 ms` (`200`: 34, `504`: 2); `noisy` có `good_rate = 0.059`, `ttft_ms.p95 = 9913.1 ms` (`200`: 272, `429`: 29, `504`: 4).
  - Sau (`results/fairness.json`): `shop` đạt `good_rate = 1.0`, `ttft_ms.p95 = 276.2 ms` (`200`: 36); ngay cả `noisy` tuy bị chặn sớm (`429`: 198, `503`: 5) nhưng `good_rate` vẫn tăng gần 6 lần lên `0.3344` với `ttft_ms.p95 = 283.5 ms` (`200`: 102).

**C3.** Token bucket khi có nhiều replica và bản production:
- **Vấn đề khi chạy 3 replica gateway**: nếu giữ `TokenBucket` trong bộ nhớ RAM riêng của từng process, 3 replica không chia sẻ trạng thái với nhau nên mỗi tenant sẽ được cấp hạn mức riêng ở cả 3 nơi — tổng thực tế tăng gấp 3 lần (`3 × 10 = 30 req/s`, `burst = 24`), làm mất tác dụng bảo vệ provider.
- **Bản production cho LLM cần thêm**:
  1. **Đồng bộ phân tán nguyên tử**: đưa trạng thái bucket ra kho chung như **Redis** và thực thi bằng **Lua script nguyên tử (atomic)** để gộp bước đọc – nạp token – kiểm tra – trừ token thành 1 thao tác duy nhất, tránh race condition khi nhiều replica truy cập đồng thời.
  2. **Giới hạn theo token LLM (TPM/ITPM) thay vì chỉ theo số request (RPS)**: một request có prompt dài và sinh nhiều output token tiêu tốn GPU/KV-cache và giữ decode slot nặng hơn rất nhiều so với request ngắn, nên cần hạn mức theo input/output token (và hoàn lại/điều chỉnh sau khi biết số output token thực tế).

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:

| `offered_rps` | Trước (`results/before/ramp.csv`): goodput / p95 TTFT / good_rate | Sau (`results/ramp.csv`): goodput / p95 TTFT / good_rate |
|---:|---|---|
| 4 | `3.5` / `168.7 ms` / `1.0` | `3.5` / `168.7 ms` / `1.0` |
| 8 | `6.33` / `218.5 ms` / `1.0` | `6.33` / `191.5 ms` / `1.0` |
| 12 | `11.83` / `404.3 ms` / `1.0` | `11.5` / `334.5 ms` / `0.9718` |
| 16 | `16.33` / `806.7 ms` / `0.9333` | `15.67` / `364.8 ms` / `0.8952` |
| 20 | `7.0` / `1582.3 ms` / `0.3621` | `15.5` / `372.8 ms` / `0.8017` |
| 24 | `7.17` / `3174.6 ms` / `0.2966` | `15.83` / `451.2 ms` / `0.6552` |
| 28 | `3.0` / `5189.1 ms` / `0.1017` | `16.0` / `485.5 ms` / `0.5424` |
| `offered_rps` | Trước (`results/before/ramp.csv`): goodput / p95 TTFT / good_rate | Sau (`results/ramp.csv`): goodput / p95 TTFT / good_rate |
|---:|---|---|
| 4 | `3.5` / `168.7 ms` / `1.0` | `3.5` / `168.7 ms` / `1.0` |
| 8 | `6.33` / `218.5 ms` / `1.0` | `6.33` / `191.5 ms` / `1.0` |
| 12 | `11.83` / `404.3 ms` / `1.0` | `11.5` / `334.5 ms` / `0.9718` |
| 16 | `16.33` / `806.7 ms` / `0.9333` | `15.67` / `364.8 ms` / `0.8952` |
| 20 | `7.0` / `1582.3 ms` / `0.3621` | `15.5` / `372.8 ms` / `0.8017` |
| 24 | `7.17` / `3174.6 ms` / `0.2966` | `15.83` / `451.2 ms` / `0.6552` |
| 28 | `3.0` / `5189.1 ms` / `0.1017` | `16.0` / `485.5 ms` / `0.5424` |

- **Trước (`results/before/ramp_meta.json`)**: đầu gối nằm ở bậc `16 req/s` (`first_step_below_slo_rps = 16`, `max_goodput_rps = 16.33`, `p95 TTFT = 806.7 ms`). Vượt đầu gối, hàng đợi phình khiến goodput sụp mạnh từ `16.33` xuống còn `7.0` (20 req/s) và `3.0` (28 req/s, `p95 TTFT = 5189.1 ms`).
- **Sau (`results/ramp_meta.json`)**: điểm bão hoà công suất vẫn quanh `16 req/s` (`max_goodput_rps = 16.0`), `first_step_below_slo_rps = 12` (do 2/71 request rơi vào cụm burst Poisson bị shed `503` khi vượt `max_inflight = 10`, làm `success_rate = 0.9718 < 0.99` dù `p95 TTFT = 334.5 ms`). Tuy nhiên sau đầu gối (16 → 28 req/s), nhờ load shedding chặn hàng đợi phình, goodput **không bị sụp** mà giữ phẳng `15.5–16.0 req/s` (ở 28 req/s đạt `16.0 req/s` = 100% `max_goodput_rps`, `p95 TTFT = 485.5 ms` ≤ 800 ms).

**D2.** Kiểm Little's law:
- Theo định luật Little `L = λ * W`, với `S = 6` decode slots của `main-large`, thông lượng tối đa lý thuyết là `λ_max = S / W`:
  - Dùng thời gian phục vụ trung bình đo từ `results/baseline.requests.jsonl` (`total_ms` trung bình = `407.25 ms = 0.407 s`): `λ_max = 6 / 0.407 ≈ 14.74 req/s`.
  - Dùng thời gian giữ slot thuần không có hàng đợi (`base_ttft 0.12 s + 31 * 0.008 s ≈ 0.368–0.376 s`): `λ_max = 6 / 0.376 ≈ 15.96 req/s` (~`16.0 req/s`).
- **So với thực đo**: `max_goodput_rps = 16.0 req/s` (`results/ramp_meta.json`) và `16.33 req/s` (`results/before/ramp_meta.json`) khớp rất sát với giới hạn Little `~15–16 req/s`. Lệch nhẹ là do `W = 0.407 s` ở baseline 8 req/s đã bao gồm một chút thời gian chờ, và mỗi bậc `ramp` chạy 6 giây theo phân phối Poisson nên số request đến dao động ngẫu nhiên.

**D3.** Số replica cho 60 req/s và giả định:
- **Provider replica**: không chia cho đỉnh bão hoà `16 req/s` (vì ở 16 req/s hệ thống đã chạm đầu gối và rớt SLO availability). Đặt mức tải an toàn dưới đầu gối khoảng `70%` đỉnh (~`10–11 req/s` mỗi replica để hấp thụ burst Poisson mà vẫn giữ TTFT p95 ≤ 800 ms và availability ≥ 99%): cần `ceil(60 / 10) = 6` replica chạy tải, cộng dự phòng **N+1** (chịu 1 replica sập hoặc bảo trì) → **7 replica provider**.
- **Gateway replica**: gateway chủ yếu là I/O-bound nên rất nhẹ, nhưng không thể chạy 1 replica vì tạo Single Point of Failure (SPOF). Cần tối thiểu **2–3 replica gateway** sau load balancer để đảm bảo HA và rolling deploy không downtime (đi kèm Redis chung chạy Lua script nguyên tử cho token bucket phân tán).
- **Giả định**: kích thước prompt/output tương đương baseline (~72 input tokens, 32 output tokens, `W ≈ 0.4 s`), load balancer chia đều tải giữa các replica, lưu lượng đến theo Poisson, và các replica provider độc lập nhau về slot/hạn mức.
- **Trước (`results/before/ramp_meta.json`)**: đầu gối nằm ở bậc `16 req/s` (`first_step_below_slo_rps = 16`, `max_goodput_rps = 16.33`, `p95 TTFT = 806.7 ms`). Vượt đầu gối, hàng đợi phình khiến goodput sụp mạnh từ `16.33` xuống còn `7.0` (20 req/s) và `3.0` (28 req/s, `p95 TTFT = 5189.1 ms`).
- **Sau (`results/ramp_meta.json`)**: điểm bão hoà công suất vẫn quanh `16 req/s` (`max_goodput_rps = 16.0`), `first_step_below_slo_rps = 12` (do 2/71 request rơi vào cụm burst Poisson bị shed `503` khi vượt `max_inflight = 10`, làm `success_rate = 0.9718 < 0.99` dù `p95 TTFT = 334.5 ms`). Tuy nhiên sau đầu gối (16 → 28 req/s), nhờ load shedding chặn hàng đợi phình, goodput **không bị sụp** mà giữ phẳng `15.5–16.0 req/s` (ở 28 req/s đạt `16.0 req/s` = 100% `max_goodput_rps`, `p95 TTFT = 485.5 ms` ≤ 800 ms).

**D2.** Kiểm Little's law:
- Theo định luật Little `L = λ * W`, với `S = 6` decode slots của `main-large`, thông lượng tối đa lý thuyết là `λ_max = S / W`:
  - Dùng thời gian phục vụ trung bình đo từ `results/baseline.requests.jsonl` (`total_ms` trung bình = `407.25 ms = 0.407 s`): `λ_max = 6 / 0.407 ≈ 14.74 req/s`.
  - Dùng thời gian giữ slot thuần không có hàng đợi (`base_ttft 0.12 s + 31 * 0.008 s ≈ 0.368–0.376 s`): `λ_max = 6 / 0.376 ≈ 15.96 req/s` (~`16.0 req/s`).
- **So với thực đo**: `max_goodput_rps = 16.0 req/s` (`results/ramp_meta.json`) và `16.33 req/s` (`results/before/ramp_meta.json`) khớp rất sát với giới hạn Little `~15–16 req/s`. Lệch nhẹ là do `W = 0.407 s` ở baseline 8 req/s đã bao gồm một chút thời gian chờ, và mỗi bậc `ramp` chạy 6 giây theo phân phối Poisson nên số request đến dao động ngẫu nhiên.

**D3.** Số replica cho 60 req/s và giả định:
- **Provider replica**: không chia cho đỉnh bão hoà `16 req/s` (vì ở 16 req/s hệ thống đã chạm đầu gối và rớt SLO availability). Đặt mức tải an toàn dưới đầu gối khoảng `70%` đỉnh (~`10–11 req/s` mỗi replica để hấp thụ burst Poisson mà vẫn giữ TTFT p95 ≤ 800 ms và availability ≥ 99%): cần `ceil(60 / 10) = 6` replica chạy tải, cộng dự phòng **N+1** (chịu 1 replica sập hoặc bảo trì) → **7 replica provider**.
- **Gateway replica**: gateway chủ yếu là I/O-bound nên rất nhẹ, nhưng không thể chạy 1 replica vì tạo Single Point of Failure (SPOF). Cần tối thiểu **2–3 replica gateway** sau load balancer để đảm bảo HA và rolling deploy không downtime (đi kèm Redis chung chạy Lua script nguyên tử cho token bucket phân tán).
- **Giả định**: kích thước prompt/output tương đương baseline (~72 input tokens, 32 output tokens, `W ≈ 0.4 s`), load balancer chia đều tải giữa các replica, lưu lượng đến theo Poisson, và các replica provider độc lập nhau về slot/hạn mức.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule:
- Với SLO availability `99%` trên cửa sổ `30` ngày (`43.200` phút), `error_budget = 1%` (`0.01`). Cảnh báo đo **tốc độ đốt budget (burn rate)** đồng thời trên cửa sổ dài (chống báo giả do spike/blip) và cửa sổ ngắn (đảm bảo sự cố đang diễn ra và tắt cảnh báo nhanh khi hồi phục). Công thức quy đổi sang % budget 30 ngày tiêu trong cửa sổ dài: `% budget = burn_rate * (long_window_min / 43200) * 100%`.
- Kết quả đối chiếu từ `submission/alerts.json` và `results/alerts.json`:
  - **`page-fast`** (`severity: "page"`, `60m / 5m`, `burn_rate = 14.4`): tiêu **`2.0%`** budget 30 ngày trong 1 giờ. Bắt `fast_burn` sau `34` phút (`page_delay_min = 34`, `budget_consumed = 0.0466` = `4,66%`), lọc sạch `blip` 3 phút (`budget_consumed = 0.0029`) và 6 spike nhiễu 1 phút.
  - **`page-slow`** (`severity: "page"`, `360m / 30m`, `burn_rate = 7`): tiêu **`5.83%`** budget 30 ngày trong 6 giờ (sát mốc chuẩn `6` = `5%` nhưng chặt hơn nhẹ để giảm nguy cơ báo giả). Bắt `slow_burn` sau `319` phút (`page_delay_min = 319`, `budget_consumed = 0.024` = `2,40%`), không page `chronic`.
  - **`leak`** (`severity: "ticket"`, `4320m / 480m`, `burn_rate = 1.5`): tiêu **`15.0%`** budget 30 ngày trong 3 ngày (so với mốc `1` = `10%`). Tạo ticket cho `chronic` sau `3422` phút (`ticket_delay_min = 3422`, `budget_consumed = 0.1913` = `19,13%`), không đánh thức SRE ngoài giờ.
- Tổng hợp `results/alerts.json`: `fast_burn_paged = true`, `slow_burn_paged = true`, `chronic_ticketed = true`, `chronic_paged = false`, `blip_paged = false`, `noise_pages = 0`.

**E2.** Runbook cảnh báo page nhanh (`page-fast`):
- **Triệu chứng**: Cảnh báo `page-fast` bắn khi burn rate vượt `14.4` (tỉ lệ lỗi > `14,4%`) ở cả cửa sổ dài 60 phút và cửa sổ ngắn 5 phút, tương ứng tốc độ đốt > `2%` error budget 30 ngày mỗi giờ.
- **Dashboard, Log JSON & OTel Span cần kiểm tra (5 phút đầu)**:
  - Kiểm tra probe gateway: `GET /healthz` (liveness) và `GET /readyz` (readiness).
  - Truy vấn log cấu trúc JSON (`*.requests.jsonl`), nhóm theo `status`, `reason`, `tenant`, `model` và đối chiếu `ttft_ms`, `fallback`, `attempts`, `correlation_id`:
    - `reason` là `provider_503`, `provider_504` hoặc `breaker_open` → lỗi từ model chính `main-large`.
    - `reason = provider_429` → chạm hạn mức ITPM theo API key ở provider.
    - `reason = tenant_rate_limit` hoặc `shed` dồn ở một `tenant` → noisy neighbour hoặc đột biến tải.
  - Đối chiếu OTel GenAI spans (`*.spans.jsonl`, semconv v0.1.0): `gen_ai.request.model`, `gen_ai.response.model`, `http.response.status_code`, `app.tenant`, `app.attempts`, `duration_ms`.
- **Các bước giảm thiểu theo thứ tự ưu tiên**:
  1. **Chặn chảy máu, ưu tiên đưa dịch vụ về trong SLO**:
     - Nếu `main-large` lỗi `503`/`504`: bật ép định tuyến sang `fallback-small` (hoặc hạ tạm `breaker_failure_threshold`), giám sát `fallback_share` và `ttft_ms.p95`.
     - Nếu một `tenant` gây bão tải: siết tạm `tenant_rate_per_s` và `tenant_burst` riêng cho tenant đó (hoặc tạm tách luồng `batch` khỏi luồng tương tác CSKH).
     - Nếu `ttft_ms.p95 > 800 ms` do quá tải toàn cục: siết `max_inflight` để shed sớm bảo vệ goodput; kích hoạt scale thêm replica provider/gateway nếu thiếu capacity.
     - Nếu `provider_429`: giảm lưu lượng vào key bị throttle, chuyển sang key/region dự phòng hoặc định tuyến bớt sang `fallback-small`.
  2. **Rà soát thay đổi gần nhất**: kiểm tra lịch sử deploy `policy.py`, cấu hình gateway hoặc prompt mới nhất; rollback nếu trùng thời điểm burn tăng.
  3. **Thông báo nội bộ**: cập nhật trên kênh sự cố (phạm vi ảnh hưởng, biện pháp đang chạy, mốc cập nhật tiếp theo sau 15 phút).
- **Khi nào escalate**:
  - Sau 15 phút thực hiện giảm thiểu nhưng burn cửa sổ ngắn 5 phút chưa hạ xuống dưới `14.4`.
  - Cả `main-large` và `fallback-small` đồng loạt lỗi (mất phương án dự phòng), hoặc tổng error budget tiêu vượt `10%` trong cùng sự cố.
  - Xác định lỗi diện rộng phía nhà cung cấp LLM → leo thang lên Incident Commander / SRE Lead và mở ticket khẩn với provider.
- **Khi nào đóng cảnh báo**:
  - Burn cửa sổ ngắn 5 phút xuống dưới ngưỡng, `success_rate >= 0.99` và `ttft_ms.p95 <= 800 ms` duy trì ổn định liên tục tối thiểu 15–30 phút.
  - `fallback_share` đã trở về mức bình thường (khi `main-large` hồi phục) và đã ghi nhận đầy đủ mốc thời gian để viết postmortem.

**E3.** Postmortem sự cố `fast_burn` (không đổ lỗi, ≤ 1 trang):
- **Tóm tắt**: Ngày 5, từ 10:00 đến 11:00 (phút `7800`–`7860` trong `results/alerts.json`), dịch vụ `cskh-agent-gateway` gặp tỉ lệ lỗi `25%` kéo dài `60` phút do suy giảm một phần cụm backend của `main-large` trong giờ cao điểm. Cảnh báo `page-fast` kích hoạt lúc 10:34 (độ trễ `34` phút); đội trực áp dụng runbook chuyển sang `fallback-small` và dịch vụ hồi phục hoàn toàn lúc 11:00.
- **Tác động**: `25%` số request trong 60 phút cao điểm bị lỗi; tiêu tốn **`4,66%`** error budget 30 ngày (`budget_consumed = 0.0466` trong `results/alerts.json`, quy đổi tương đương ~20 phút downtime trên tổng 432 phút budget tháng). Không có rò rỉ hay mất mát dữ liệu khách hàng.
- **Timeline (Ngày 5, giờ mô phỏng)**:
  - `10:00` (phút `7800`): Tỉ lệ lỗi `503` từ `main-large` tăng từ mức nền `0,1%` lên `25%`.
  - `10:34` (phút `7834`): Rule `page-fast` kích hoạt (`page_delay_min = 34`, burn vượt `14.4` ở cả cửa sổ 60m và 5m); SRE trực nhận cảnh báo.
  - `10:38`: Kiểm tra log `*.requests.jsonl` và span `*.spans.jsonl`, xác định `provider_503` rải rác `25%` tại `main-large`; `CircuitBreaker` không tự mở vì lỗi không rơi liên tiếp đủ 5 lần.
  - `10:42`: Áp dụng runbook chuyển lưu lượng sang `fallback-small` và gửi thông báo kiểm tra sự cố tới nhóm quản lý provider.
  - `11:00` (phút `7860`): Cụm `main-large` ổn định, tỉ lệ lỗi về `0,1%`; chuyển dần lưu lượng về model chính.
  - `11:15`: Xác nhận `success_rate >= 0.99` và `ttft_ms.p95 <= 800 ms` ổn định 15 phút, đóng sự cố.
- **Nguyên nhân gốc giả định**: Suy giảm từng phần (partial outage `25%` lỗi `503`) tại một cụm backend của `main-large`. Về phía hệ thống gateway, `CircuitBreaker` hiện chỉ dựa trên bộ đếm *lỗi liên tiếp* (`failure_threshold = 5`); với xác suất lỗi rời rạc `25%`, xác suất gặp 5 lỗi liên tiếp cực thấp (`0.25^5 ≈ 0,1%`), nên mạch không tự ngắt sang `fallback-small`.
- **Điều làm tốt**: Hệ thống cảnh báo multiwindow multi-burn-rate phát hiện chính xác `fast_burn` với `noise_pages = 0` suốt 30 ngày (không báo giả ở `blip` hay các spike 1 phút); log JSON và OTel GenAI span giúp khoanh vùng `provider_503` trong 4 phút; `fallback-small` gánh tải ổn định khi chuyển mạch.
- **Điều cần cải thiện**: Thời gian phát hiện `34` phút vẫn tiêu mất `4,66%` budget trong giờ cao điểm; `CircuitBreaker` đếm lỗi liên tiếp kém nhạy với lỗi từng phần `20–30%`; thiếu cơ chế công tắc động để ép chuyển `fallback-small` tức thì không cần redeploy.
- **Action items**:
  1. Nâng cấp `CircuitBreaker` hỗ trợ ngưỡng theo **tỉ lệ lỗi trên cửa sổ trượt** (ví dụ > `20%` trong 50 request gần nhất) bổ sung cho bộ đếm lỗi liên tiếp — **Chủ sở hữu**: Team Gateway · **Hạn**: Tuần +1.
  2. Thêm feature flag chuyển lưu lượng sang `fallback-small` tức thì qua cấu hình động trong < 1 phút — **Chủ sở hữu**: SRE On-call Lead · **Hạn**: Tuần +1.
  3. Bổ sung bài kiểm thử chaos dạng partial outage (`25%` lỗi) vào CI để kiểm chứng tự động việc mở breaker và chuyển fallback — **Chủ sở hữu**: Platform/QA · **Hạn**: Tuần +2.

## Ghi chú dùng AI

- **Công cụ sử dụng**: Antigravity AI Assistant.
- **Phạm vi sử dụng**: Hỗ trợ giải thích khái niệm SRE (SLI/SLO/error budget, TTFT/TPOT, exponential backoff + full jitter, `retry-after`, circuit breaker, token bucket phân tán, load shedding, Little's law, multiwindow multi-burn-rate alerting), rà soát lỗi cú pháp/đơn vị/thread-safety trong mã nguồn tự viết ở `submission/policy.py` và `submission/alerts.json`
- **Cách tự kiểm chứng**: Tự viết script Python tính lại p95 TTFT từ `results/baseline.requests.jsonl` để đối chiếu A2; tự lựa chọn, chỉnh sửa và thử nghiệm từng tham số trong `submission/policy.py` và `submission/alerts.json`; chạy lại toàn bộ `lab.py all` và `python -m labkit` để xác minh mọi số liệu trong báo cáo khớp đúng với tệp trong `results/`.
