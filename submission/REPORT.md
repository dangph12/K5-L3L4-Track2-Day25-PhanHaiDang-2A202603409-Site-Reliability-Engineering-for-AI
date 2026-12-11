# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Phan Hải Đăng · MSSV: 2A202603409 · Máy đo (CPU, số lõi, OS, Python): i7-7700HQ, 4 nhân 8 luồng, Windows 10, python 3.13+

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

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`: _(điền)_

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau: _(điền)_

**C3.** Token bucket khi có nhiều replica và bản production: _(điền)_

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: _(điền)_

**D2.** Kiểm Little's law: _(điền)_

**D3.** Số replica cho 60 req/s và giả định: _(điền)_

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: _(điền)_

**E2.** Runbook cảnh báo page nhanh: _(điền)_

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): _(điền)_

## Ghi chú dùng AI

_(điền)_
