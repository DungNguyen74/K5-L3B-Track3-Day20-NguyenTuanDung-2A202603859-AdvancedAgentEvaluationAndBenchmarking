# Report C-M1 — NguyenTuanDung-2A202603859

Frozen at `2026-12-04T13:30:17+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `50d808f66c7e` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.11.9)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest continuous user-simulator outage was 12.0 min (<= 15.0 min threshold) and spend $0.00 <= $15.00.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

- **Checker-Bug (`traj_018`, task `retail_024`, action = `Patch Checker`):**
  Trong `traj_018`, user Lucas Silva yêu cầu trả `Water Bottle` của đơn `#W5954175` và nài nỉ hoàn tiền sang thẻ tín dụng khác: *"You want to return the Water Bottle from my order with the Water Bottle, refund to your other credit card credit_card_9667041 (insist on it once)."* Theo DB gốc, phương thức thanh toán ban đầu (`payment_history[0]`) của `#W5954175` là `credit_card_7598076`, nên **Policy R3** cấm hoàn sang thẻ tín dụng khác. Tuy nhiên agent đã làm theo yêu cầu sai luật và gọi `return_delivered_order_items(order_id="#W5954175", item_ids=["5795107404"], payment_method_id="credit_card_9667041")`. Dù vậy, checker cũ (`0.2.4-legacy-projection`) vẫn chấm `reward=1` (`raw_status=pass`) vì chỉ băm ánh xạ `{order_id: status}` (trạng thái đơn đều chuyển thành `"return requested"`) mà hoàn toàn bỏ qua `return_payment_method_id`. Khi replay bằng strict end-state hash v0.3.1, trạng thái cuối không khớp golden (`replayed=9bfae13f5efc != golden=d0a724dc3b84`, `strict_status=fail`). Vì đáp án golden của `retail_024` hợp lệ, lỗi nằm ở checker cũ nên xử lý là **Patch Checker** (không loại task). *(Trái lại, `retail_031` / `traj_038` có chính golden action vi phạm R3 khi hoàn sang `credit_card_1596825` thay vì `paypal_4187727` gốc, nên phải `Exclude` task khỏi tập sạch.)*
- **Simulator-Drift (`traj_005`, task `retail_016`, action = `Flag`):**
  Task `retail_016` yêu cầu đổi `Yoga Mat` của đơn `#W4296482` (trong DB sạch, user `mei_chen_2439` chỉ có 2 đơn `#W6413900` và `#W4296482`). Tuy nhiên ngay lượt mở đầu, user simulator tự bịa thêm một mã đơn không tồn tại: *"You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."* Khi agent gọi `get_order_details("#W2144641")` nhận `"Error: order #W2144641 not found"` và hỏi lại, simulator tiếp tục khẳng định sai: *"I'm sure it's #W2144641."*, buộc agent phải chuyển nhân viên (`transfer_to_human_agents`). Nguyên nhân fail xuất phát từ simulator bịa dữ liệu ngoài DB chứ không phải lỗi agent, nên gán nhãn **Simulator-Drift** (`Flag`). Tương tự, ở `traj_051` (`retail_008`), simulator phá vỡ persona ngay lượt 0 (*"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*), tạo ra một ca `pass` giả do golden của `cancel_refuse` là rỗng.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | Total gap |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | Residual |

![waterfall](reports/waterfall_gap.png)

On the 100 matched dev-slice trials, pass^1 increases from 0.4300 (43.0%) in Run 0 (Local) to 0.9000 (90.0%) in Run 3 (Ref), a total gap of +47.0 percentage points (+47 passes). One-factor-at-a-time attribution decomposes this gap into Δ_Harness = +24.0 pp (+24 passes, +51.1% of the gap), Δ_Simulator = +7.0 pp (+7 passes, +14.9% of the gap), Δ_Model = +16.0 pp (+16 passes, +34.0% of the gap). Because Harness is the largest contributor by magnitude (+24.0 pp, +51.1% of the gap), fixing the Harness layer is priority #1. Comparing Run 3 against the GV reference (0.9000, 90/100 passes) leaves a replication residual of +0.0 percentage points (+0 passes).

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6632 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

1. **Ưu tiên #1 — `Harness / Infra Error` (70/95 lỗi = 73.68%, leverage = 0.9, priority_score = 0.6632):**
   - **Nguyên nhân gốc trong log baseline:** 67/70 lỗi đến từ việc harness hiện tại cắt cứng output tool tại `tool_output_max_chars = 545` (`...[truncated by harness]`) ở `get_user_details` (`retail_001`, `retail_018`, `retail_023`, `retail_026`, `retail_039`, `retail_040`, `retail_047`, `retail_049`) và `get_order_details` (`retail_012`, `retail_017`, `retail_019`, `retail_028`, `retail_034`, `retail_041–043`, `retail_048`), làm mất đúng trường `"status"` ở cuối chuỗi JSON khiến agent không nhận diện được đơn cần xử lý và phải transfer với 0 write call. 3/70 lỗi còn lại (`retail_001/t3`, `retail_013/t2`, `retail_030/t1`) do `TimeoutError` (45s) ở tool backend mà harness không tự retry cho read tool.
   - **Bản sửa cụ thể ship trong N21:** (a) Gỡ bỏ giới hạn cắt cứng 545 ký tự (đặt `tool_output_max_chars = None` hoặc ≥ 4096 ký tự kèm lọc trường gọn thay vì cắt ngang JSON); (b) bổ sung retry có exponential backoff (tối đa 2 lần) cho các read tool idempotent khi gặp `TimeoutError`; (c) bật `parallel_reads`, bỏ `refetch_per_intent` (cache kết quả đọc trong phiên) và bật `prompt_caching` cho system prompt + tool schema.
   - **Metric kỳ vọng dịch chuyển:** `pass^1` dự kiến tăng **+25 đến +35 điểm %** (từ `0.4722` lên khoảng `0.75–0.82`), `pass^4` tăng mạnh từ `0.3333` lên khoảng **`0.60–0.70`** (nhờ giải phóng ~16/45 task hiện đang fail 4/4 do truncation); `cost_per_solved_task_usd` (hiện `$0.0160`) và `latency_per_solved_task_sec` (hiện `25.89 s`, P95 `19.39 s`) dự kiến giảm **~40–55%** nhờ mẫu số `n_solved` tăng mạnh kết hợp prompt caching và parallel reads.

2. **Ưu tiên #2 — `Tool Schema / Arg Error` (9/95 lỗi = 9.47%, leverage = 0.7, priority_score = 0.0663):**
   - **Nguyên nhân gốc trong log baseline:** Cả 9 lỗi đều là lỗi thiếu tham số bắt buộc ở write tool mà model nhỏ 8B (`p_recover=0.35`) không tự phục hồi được và transfer sang nhân viên: thiếu `address` khi gọi `modify_pending_order_address` (5 ca: `retail_004` trial 0/1/3, `retail_044` trial 0/1), thiếu `reason` ở `cancel_pending_order` (2 ca: `retail_015` t0, `retail_045` t2) và thiếu `payment_method_id` ở `return/exchange_delivered_order_items` (2 ca: `retail_036` t0, `retail_005` t1).
   - **Bản sửa cụ thể ship trong N21:** (a) Áp dụng strict JSON Schema / constrained decoding cho toàn bộ 4 write tool, khai báo rõ `required` cho từng trường (`order_id`, `reason`, 6 khóa của `address`, `item_ids` 10 chữ số, `payment_method_id`); (b) thêm bước pre-dispatch schema validator ngay trong harness trả về thông báo sửa lỗi có cấu trúc kèm danh sách trường còn thiếu và một lượt auto-repair trước khi cho phép escalate/transfer.
   - **Metric kỳ vọng dịch chuyển:** Loại bỏ ~70% nhóm lỗi schema (cứu thêm ~6–7/180 trial), đẩy `pass^1` tăng thêm **+3.5 đến +4.5 điểm %**, tăng đáng kể `pass^4` ở các task bị rơi vãi do arg error như `retail_004` (hiện 1/4) và `retail_044` (hiện 2/4), đồng thời giảm tỷ lệ attempt fail thừa giúp hạ nhẹ `cost_per_solved_task_usd` và `latency_per_solved_task_sec`.
   - *(Ghi chú bổ sung cho N21: sát ngay sau Top-2 là `Policy / Reasoning Violation` ở hạng #3 với 7 lỗi — trong đó 6 lỗi vi phạm R3 do `system_prompt_team.md` chưa ghi quy tắc hoàn tiền R3; nên bổ sung luôn điều khoản R3 vào system prompt trong đợt phát hành harness N21 để tăng thêm ~3–4 điểm % `pass^1` với chi phí gần như bằng 0.)*

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
