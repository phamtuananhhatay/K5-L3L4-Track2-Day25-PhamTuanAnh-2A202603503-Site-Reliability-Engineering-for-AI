# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: **Phạm Tuấn Anh** · MSSV: **2A202603503**.
Máy đo: AMD Ryzen 5 5500U with Radeon Graphics, **6 lõi / 12 luồng**, Windows 11 build 26300, Python **3.13.17**.

SLO: TTFT p95 ≤ 800 ms; availability ≥ 99% trong 30 ngày. Số đo cuối lấy từ `python lab.py all`, seed 25; các mốc trước giữ nguyên trong thư mục con của `results/`. Percentile latency của harness chỉ dùng request thành công; good rate dùng mẫu số gồm tất cả request.

## Phần A: SLI, SLO và baseline

**A1. SLI và ý nghĩa.** Availability SLI là `HTTP 200 / tổng request`, tương ứng `success_rate`; latency SLI là p95 TTFT, theo dõi thêm `good_rate = request thành công và TTFT ≤ 800 ms / tổng request`. SLI là số đo, SLO là mục tiêu theo cửa sổ; SLA còn có điều khoản cam kết và xử lý vi phạm. TTFT đo thời gian đến token đầu; TPOT đo tốc độ sinh tiếp. Phản hồi có thể bắt đầu nhanh nhưng sinh chậm, nên gộp vào latency tổng sẽ che mất cơ chế gây chậm và ảnh hưởng của độ dài đầu ra.

**A2. Tính lại baseline.** `results/baseline.json`, `.requests.jsonl` và `.spans.jsonl` ghi 137 request, 137 HTTP 200; success/good rate đều 100,00%.

| Chỉ số | Giá trị |
|---|---|
| TTFT p50 / p95 / p99 | 125,8 / 185,9 / 236,4 ms |
| TPOT p50 / p95 | 8,59 / 8,88 ms |

Lọc log có `status == 200`, lấy TTFT khác null và sắp tăng dần. Lab dùng chỉ số từ 0: `min(n-1, floor(0,95 × n))`; với n = 137, chỉ số 130 có TTFT 185,9 ms, khớp JSON. Hàm percentile dùng nội suy hoặc mẫu lọc khác có thể cho số khác. Baseline đạt SLO của lượt ngắn, chưa chứng minh availability 30 ngày. Bộ baseline khởi đầu được giữ nguyên tại `results/a-starter/`; bảng trên dùng bộ cuối cùng trên Python 3.13.17.

**A3. Error budget availability.** Với `submission/slo.json`: `30 × 24 × 60 = 43.200 phút`; budget `1 − 0,99 = 1%`, quy đổi thành **432 phút = 7 giờ 12 phút**. Ở tải đều 300 req/phút: `43.200 × 300 × 0,01 = 129.600 request lỗi`. Đây là phép tính từ SLO và giả định đề bài, không phải số lỗi đo được. Budget theo request là 1% tổng request; 432 phút chỉ tương đương khi tải đều và mọi request trong thời gian đó thất bại. Không dùng budget availability này thay cho SLO latency.

## Phần B: Resilience dưới chaos

**B1. Trước/sau theo hook.** Mỗi ô: success (%) / p95 TTFT (ms) / amplification. “—” là không có request thành công.

| Thay đổi tích lũy | errors | outage | ratelimit |
|---|---|---|---|
| Starter [1] | 76,81% / 163,8 / 1,000 | 0,00% / — / 1,000 | 85,19% / 197,5 / 1,000 |
| Retry tức thì [2] | 91,30% / 169,2 / 1,188 | 0,00% / — / 2,000 | 85,19% / 174,1 / 1,148 |
| Thêm backoff [3] | 94,20% / 190,8 / 1,232 | 0,00% / — / 2,000 | 88,89% / 1.114,2 / 1,173 |
| Thêm breaker [4] | 94,20% / 223,5 / 1,232 | 0,00% / — / 0,203 | 88,89% / 1.148,2 / 1,173 |
| Thêm fallback [5] | 100,00% / 184,1 / 1,290 | 100,00% / 128,9 / 1,203 | 86,42% / 1.159,8 / 1,222 |
| Policy cuối [6] | 100,00% / 175,5 / 1,290 | 100,00% / 118,1 / 1,203 | 86,42% / 1.139,9 / 1,198 |

Nguồn [1] `results/before/chaos.json`; [2] `results/b-retry-immediate/chaos.json`; [3] `results/b-retry/chaos.json`; [4] `results/b-breaker/chaos.json`; [5] `results/b-resilience/chaos.json`; [6] `results/chaos.json`, kèm log cùng thư mục. `is_retryable` và max_attempts được bật cùng nhau; backoff, breaker, fallback có các lượt đo riêng. Đây là mẫu ngắn, không phải kết luận thống kê về mức jitter tối ưu.

Trong outage, chỉ retry làm provider calls tăng 69 → 138 nhưng success vẫn 0%; breaker giảm còn 14 calls mà vẫn chưa phục vụ được; thêm fallback đạt 69/69 success với 83 calls. Bản cuối vẫn đạt các ngưỡng success và amplification của rubric. Fallback share bản cuối: errors 7,25%, outage 100,00%; chất lượng câu trả lời của model nhỏ chưa được mock đánh giá.

Cấu hình: hai lần gọi/model, tức một retry; full jitter có trần cục bộ 200 ms, lần retry đầu trong 0–50 ms; có `retry-after` thì chờ ít nhất mức đó cộng jitter. Breaker khóa theo thread: closed → open sau 5 lỗi liên tiếp → sau 2 giây cho một request probe ở half-open → đóng khi thành công, mở lại khi thất bại. Gateway chỉ kiểm tra breaker trước vòng retry/model, nên request đã vào vẫn có thể hoàn tất hoặc retry khi breaker vừa mở.

**B2. Phân loại retry.** Retry 408, 429, 500, 502, 503, 504 vì có thể tạm thời; riêng 429 phải tôn trọng `retry-after`. Không retry 400/401/403/404/422: cần sửa request, xác thực hoặc quyền, gửi lại chỉ tăng tải/quota và chậm thất bại. Không coi mọi 5xx đều tạm thời, ví dụ 501/505. Mock không gây tác dụng phụ nghiệp vụ; với POST thật cần idempotency/chống trùng, xét chi phí và trường hợp đã gửi một phần phản hồi trước khi retry.

**B3. Đánh đổi rate limit.** Starter và retry tức thì đều chỉ thành công 69/81 request; retry tức thì tăng calls 81 → 93. Thêm chờ `retry-after` đạt 72/81 success (88,89%), nhưng good rate còn 82,72%, p95 1.114,2 ms [1–3]. Bản cuối success 86,42%, good rate 77,78%, p95 1.139,9 ms [6]: vẫn chưa đạt SLO. Lựa chọn là retry hữu hạn, chờ đúng quota, chấp nhận một số request được cứu sẽ trễ; không retry tức thì hay chờ vô hạn. Hai model dùng chung bucket input-token/API key, nên fallback không tạo quota mới; cần quota đủ và admission thích hợp.

## Phần C: Công bằng giữa tenant và load shedding

**C1. Chọn giới hạn.** Sáu slot với W ước lượng 0,402127 giây cho capacity khoảng 14,92 req/s (D2). Rate 10/tenant thấp hơn capacity; đây không phải cam kết mỗi tenant đồng thời dùng đủ rate. Burst ban đầu 8 đã chặn 3/137 request baseline khỏe (`results/d-baseline/baseline.json`); tăng lên **12**, giữ rate 10 và cap in-flight 12, giúp baseline trở lại 100% (`results/d-baseline-final/baseline.json`). Bucket khởi tạo đầy, nạp theo monotonic time, không vượt burst, trừ một token/request dưới cùng lock.

Cap 12 cho phép xấp xỉ sáu request chạy và một lô chờ; `should_shed` từ chối khi in-flight đạt ngưỡng. Không dùng p95 lịch sử làm veto duy nhất vì khi mọi request bị chặn, số đo có thể không cập nhật để phục hồi. Đây là ngưỡng mềm: gateway frozen đọc rồi tăng bộ đếm ở hai đoạn khóa riêng, nên có thể vượt ngưỡng ngắn khi request đồng thời đến.

**C2. Bằng chứng cô lập và từ chối sớm.**

| Cấu hình | shop good | shop p95 (ms) | noisy good | noisy p95 (ms) |
|---|---:|---:|---:|---:|
| Trước C [1] | 11,11% | 9.967,4 | 5,57% | 10.452,6 |
| Chỉ bucket, burst 8 [2] | 100,00% | 598,0 | 35,08% | 578,5 |
| Bucket + shedding, burst 8 [3] | 97,22% | 348,8 | 34,43% | 422,3 |
| Cuối, burst 12 [4] | 94,44% | 362,8 | 34,75% | 470,0 |

Nguồn [1] `results/c-before/fairness.json`; [2] `results/c-bucket/fairness.json`; [3] `results/c-admission/fairness.json`; [4] `results/fairness.json`, kèm `.requests.jsonl`. Bản cuối shop có 34/36 request tốt và 2 bị shed, đạt ngưỡng good rate ≥90%. Noisy có 106/305 thành công, 194 bị bucket trả 429 và 5 bị shed trả 503. Tổng 201 từ chối sớm có attempts = 0, không gọi provider; thời gian xử lý tại gateway tối đa 0,1 ms, chưa gồm round trip client.

Xếp hàng có thể giữ success nhưng mất goodput: starter có shop success 100% nhưng good rate 11,11% (`results/before/fairness.json`). Shedding giảm queue và bảo vệ request còn lại; so với chỉ dùng bucket, nó cũng từ chối thêm shop. Không khẳng định mọi chỉ số cùng tăng hay availability 99% vẫn đạt khi tải vượt capacity.

**C3. Nhiều replica.** Ba gateway dùng bucket RAM độc lập cho một tenant tổng rate 30 req/s và burst 36, thay vì giới hạn chung 10/12. Production cần trạng thái theo tenant ở Redis và Lua nạp/kiểm tra/trừ nguyên tử; thêm admission chung theo capacity provider. Bucket không phải đặt chỗ hay lập lịch công bằng tuyệt đối. Với LLM thật, giới hạn input/output token và chi phí, dự trù trước admission rồi đối soát usage; chỉ giới hạn request/giây không phản ánh độ dài và quota TPM.

## Phần D: Capacity, đầu gối, Little's law

**D1. Ramp open-loop.** Request đến theo Poisson bất kể phản hồi nhanh/chậm, tránh việc chờ phản hồi làm giảm tải như closed-loop. Offered là tốc độ danh định; số request thực dao động. Nguồn: `results/before/ramp.csv` và `results/ramp.csv`, hai file `ramp_meta.json` tương ứng.

| Offered (req/s) | Goodput trước | Goodput sau | p95 trước (ms) | p95 sau (ms) |
|---:|---:|---:|---:|---:|
| 4 | 3,50 | 3,50 | 167,7 | 167,4 |
| 8 | 6,33 | 6,33 | 180,3 | 193,1 |
| 12 | 11,83 | 11,83 | 373,3 | 379,9 |
| 16 | 16,67 | 16,67 | 794,4 | 491,3 |
| 20 | 7,17 | 16,33 | 1.542,6 | 510,9 |
| 24 | 6,83 | 16,50 | 3.158,6 | 525,4 |
| 28 | 3,00 | 16,67 | 5.164,2 | 513,1 |

Cả hai meta có đầu gối quy ước ở 16 req/s: bậc đầu `good_rate < 0,99`. Trường này không chỉ xét p95 vượt 800 ms: starter ở 16 vẫn có success 100%, p95 794,4 ms nhưng good rate 95,24%; p95 vượt SLO từ bậc 20. Bản sau giảm availability từ 16 do admission, trong khi p95 request thành công vẫn thấp. Policy không tăng slot/capacity vật lý.

Ở 28, goodput 16,67/16,67 = **100,00%** mức tốt nhất, vượt yêu cầu 80%; starter chỉ giữ khoảng 18%. Bản sau chỉ có 100/177 request tốt, good rate 56,50%; p95 thấp không đồng nghĩa phục vụ hết tải trong SLO.

**D2. Little's law.** Log cùng policy tại `results/d-baseline-final/baseline.requests.jsonl` có 137/137 success, p95 185,2 ms. Trung bình TTFT 0,136679 giây, decode sau token đầu `(output_tokens−1) × TPOT` 0,265448 giây, tổng W ≈ **0,402127 giây**. Slot giữ cả lúc decode, nên dùng riêng TTFT sẽ phóng đại capacity.

`L = λW`; ước lượng khi sáu slot bận: `λ_max ≈ 6/W = 14,92 req/s`, cùng vùng đầu gối. W phía gateway gồm overhead/queue, chưa phải thời gian slot thuần. Provider danh định cho `0,12 + 31 × 0,008 = 0,368 giây`, khoảng 16,30 req/s; TPOT thực đo dài hơn do sleep/xử lý. Peak ramp 16,67 không chứng minh throughput steady-state vượt ước lượng: mỗi bậc chỉ phát tải 6 giây, và goodput chia số request tốt cho 6, kể cả request hoàn tất sau cửa sổ phát tải. Cần đo dài hơn để chốt capacity.

**D3. Sizing 60 req/s.** Ước lượng provider tối thiểu `ceil(60/14,92) = 5`; chọn **5 cặp gateway–provider**, mỗi cặp khoảng 12 req/s, là bậc đã đo có success/good 100% và p95 dưới SLO. Tổng mức sử dụng xấp xỉ 80,4%. Little cho L tổng ≈ 24,13 request; chia cap 12 cho cận dưới 3 gateway, nhưng giá trị trung bình chưa đủ bảo đảm tail latency/từ chối. Ghép 5 gateway với 5 provider là phương án khởi điểm để vận hành ở bậc đã đo, không chỉ theo cận dưới này.

Nếu cần chịu mất một cặp: **6 cặp**, còn 5 cặp chia 60 req/s sau lỗi. Giả định tài nguyên độc lập, cân tải đều, prompt/output như lab, quota token đủ, không dựa vào fallback để đạt capacity thường xuyên. Ba tenant chia đều cần 20 req/s/tenant; quota dùng chung phải cấp tương ứng, không thể giữ 10/tenant. Chưa benchmark cụm này: cần kiểm tra open-loop dài ở 60 req/s, tải tenant thực và mất replica trước khi xác nhận SLO 30 ngày.

## Phần E: Cảnh báo, runbook, postmortem

**E1. Rule và budget.** Burn rate = tỷ lệ request lỗi / 0,01. Một rule chỉ fire khi **cả hai** cửa sổ có burn **lớn hơn** ngưỡng. Cửa sổ dài giảm nhiễu; cửa sổ ngắn cho biết lỗi còn tiếp diễn và giúp ngừng cảnh báo sau phục hồi. Cửa sổ ngắn bằng 1/12 cửa sổ dài.

| Rule | Mức | Cửa sổ dài / ngắn (phút) | Burn | Budget theo cửa sổ dài |
|---|---|---:|---:|---:|
| page-fast | page | 60 / 5 | 14,4 | 2% |
| page-slow | page | 360 / 30 | 6,0 | 5% |
| ticket-chronic | ticket | 4320 / 360 | 1,0 | 10% |

Với tải đều, tỷ lệ budget tiêu tại ngưỡng = `burn × long_window_min / 43.200`: 14,4 × 60 → 2%; 6 × 360 → 5%; 1 × 4.320 → 10%. Đây là quy đổi tại ngưỡng, không phải budget thực của mọi sự cố. Replay dùng số request làm trọng số, tải ngày/đêm khác nhau; `budget_consumed` là phần budget tăng thêm trên nền lỗi 0,1%.

| Sự cố | Kết quả replay | Budget tăng thêm |
|---|---|---:|
| fast_burn | Page sau 34 phút | 4,66% |
| slow_burn | Page sau 273 phút | 2,40% |
| blip | Không page/ticket | 0,29% |
| chronic | Ticket sau 2200 phút; không page | 19,13% |

Nguồn: `submission/alerts.json`, `results/alerts.json`. Bản naïve (`results/e-before/alerts.json`) có 5 page nhiễu, page cả chronic/blip; bản cuối **noise_pages = 0**, không page chronic/blip, bắt đủ hai page và một ticket theo rubric. Chronic 2% lỗi tương đương burn khoảng 2: đáng tạo ticket xử lý tích lũy, chưa đạt các ngưỡng page. Blip ngắn không làm cửa sổ dài vượt ngưỡng page.

**E2. Runbook page-fast.** Chủ trì: SRE on-call; mục tiêu giảm ảnh hưởng người dùng và tốc độ tiêu budget.

1. **Xác nhận:** xem burn dài/ngắn, số request trong mẫu, success/good rate và p95 TTFT; phân tách tenant/model. Replay chỉ có counter và thời điểm cảnh báo trong `results/alerts.json`; khi điều tra gateway, xem `*.requests.jsonl` và `.spans.jsonl`.
2. **Khoanh vùng:** nối bằng `correlation_id`; xem `status`, `reason`, `tenant`, `model`, `fallback`, `attempts`, `ttft_ms`, `tpot_ms`, token input/output. `provider_429` gợi ý quota; `tenant_rate_limit` là admission; `shed` là quá tải; `breaker_open` cần kiểm tra cả hai model. So provider_calls/requests để phát hiện amplification; không suy ra nguyên nhân chỉ từ một reason.
3. **Giảm thiểu theo thứ tự:** xác nhận fallback đã bật và còn khỏe; giữ breaker/probe hoạt động; không tăng retry, giữ jitter và retry-after. Nếu một tenant chiếm tải, giảm admission phù hợp và bảo vệ tenant còn lại. Lab dùng CONFIG chung cho mọi bucket, nên thay rate/burst ảnh hưởng tất cả tenant; production cần cấu hình theo tenant. Giữ hàng đợi hữu hạn, không tăng cap để giấu overload; nếu thiếu capacity/quota thì phân tải hoặc bổ sung quota đã kiểm chứng. Loại replica đang draining/not-ready khỏi LB, không restart hàng loạt chỉ vì provider lỗi.
4. **Escalate:** báo SRE lead/provider owner ngay khi cả hai model lỗi hoặc nhiều tenant mất phục vụ; escalate nếu sau 10 phút kể từ page không giảm ảnh hưởng/burn. Ghi thời điểm, scope tenant, số đo trước/sau và thay đổi; không ghi secret/PII.
5. **Đóng và theo dõi:** rule không còn đồng thời vượt ngưỡng trong 5 phút, success ≥99% và TTFT p95 ≤800 ms trên mẫu mới đủ lớn, probe xác nhận phục hồi. Theo dõi long-window/budget còn lại; giảm fallback từ từ, hoàn tác thay đổi tạm khi ổn định, mở ticket cho nguyên nhân/action chưa xong. Đây là tiêu chí vận hành đề xuất, không phải các bước đã được replay thực thi.

**E3. Postmortem blameless — fast_burn (mô phỏng).**

**Tóm tắt/tác động.** Fixture tăng tỷ lệ lỗi lên 25,00% trong 60 phút, bắt đầu phút 7800 của lịch sử. Replay ghi budget tăng thêm **4,66%** của 30 ngày; page sau 34 phút. Không có dữ liệu để kết luận người dùng thực hay tenant/model cụ thể bị ảnh hưởng.

**Timeline từ dữ kiện:** t+0 (phút 7800) bắt đầu interval lỗi; t+34 (phút 7834) page được phát hiện; t+60 (phút 7860) interval injection kết thúc theo fixture. Không có timeline mitigation thực hoặc MTTR trong replay; không coi kết thúc fixture là kết quả thao tác on-call.

**Nguyên nhân và yếu tố góp phần.** Nguyên nhân biết chắc của mô phỏng là thay đổi error ratio trong bộ sinh. Giả thuyết cho dịch vụ thật là provider lỗi tạm thời/quá tải; chưa xác nhận vì replay không sinh trace provider hay log retry. Cửa sổ dài giúp chống nhiễu nhưng phải đánh đổi độ trễ phát hiện 34 phút; thiếu trace và bài diễn tập phục hồi khiến chưa đánh giá được hiệu quả mitigation. Không quy trách nhiệm cá nhân.

**Điều làm tốt/cần cải thiện.** Multiwindow bắt được fast/slow burn, không page blip/chronic và không có page nhiễu. Cần xác thực giả thuyết bằng telemetry, thử thời gian phát hiện/khôi phục thực, rồi xem lại trade-off ngưỡng dựa trên budget và tác động.

| Action đề xuất | Chủ sở hữu | Hạn / bằng chứng hoàn tất |
|---|---|---|
| Đưa replay và kiểm tra noise/detection vào CI | SRE | D+1; lưu summary đạt đủ tiêu chí |
| Điều tra trace/status provider, phân biệt 429/5xx với shedding | Gateway owner | D+3; có trace và kết luận kiểm chứng |
| Diễn tập fallback, quota và mất replica theo runbook | On-call lead | D+7; có timeline thật và số đo phục hồi |

Các action trên là kế hoạch sau sự cố mô phỏng, chưa được tuyên bố hoàn tất.

## Ghi chú dùng AI

Đã dùng **ChatGPT (Codex)** để đọc hướng dẫn, giải thích khái niệm, triển khai policy/alerts và soạn A–E theo yêu cầu của người học. 
