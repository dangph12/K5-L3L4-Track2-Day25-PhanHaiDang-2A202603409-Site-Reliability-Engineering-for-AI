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
**A2.** p95 TTFT tự tính và so với `results/baseline.json`: Tự đọc `n = 137` bản ghi `ttft_ms` từ `results/baseline.requests.jsonl` và sắp xếp tăng dần:
- Dùng chỉ số `int(0.95 * n) = 130` (giống hàm `pct` trong `vlab/gateway.py`) hoặc công thức nearest-rank `ceil(0.95 * n) - 1 = 130`: p95 TTFT = **190,3 ms** — **khớp hoàn toàn** với `ttft_ms.p95 = 190.3` trong `results/baseline.json`.
- Dùng nội suy tuyến tính `statistics.quantiles(xs, n=100)[94]`: p95 TTFT = **190,82 ms** — lệch `+0,52 ms` so với `results/baseline.json` do khác định nghĩa phân vị (`gateway.py` lấy phần tử rời rạc tại chỉ số `min(len(s) - 1, int(q * len(s)))` thay vì nội suy giữa hai phần tử lân cận).

**A3.** Error budget 30 ngày của 99% (phút, số request lỗi ở 300 req/phút): 432 phút, 129600 request

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | _(điền)_ | _(điền)_ | _(điền)_ |
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

**B2.** Status được retry và lý do: _(điền)_

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: _(điền)_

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
