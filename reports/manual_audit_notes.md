# Manual Audit Notes — Calibration Slice (`calibration/retail_60_trajectories.jsonl`)

> Thực hiện đọc tay trước khi viết detector cho Block 1 (tối thiểu 5 trajectory gồm ≥ 2 ca `fail` và ≥ 1 ca `pass` có ≤ 2 user turn). Các ghi chú dưới đây đối chiếu trực tiếp hội thoại gốc trong `calibration/retail_60_trajectories.jsonl`, `benchmarks/tau2_bench_lite/policy.md` và `benchmarks/tau2_bench_lite/data/{db,tasks}.json`.
>
> **Bối cảnh checker cũ (`0.2.4-legacy-projection`):** Checker legacy chỉ băm ánh xạ `{order_id: status}` (`legacy_projection_hash`), bỏ qua toàn bộ trường chi tiết như `return_payment_method_id`, `address`, `cancel_reason`, `exchange_new_items`. Vì vậy các lỗi không đổi `status` (hoặc đổi đúng `status` nhưng sai tham số) có thể bị chấm nhầm là `pass` (false positive).

## Bảng tóm tắt 8 trajectory đọc tay

| `trajectory_id` | `task_id` | `raw_status` | User turns | Nhãn đề xuất (`audit_label`) | Action | Lý do tóm tắt |
|---|---|---|---:|---|---|---|
| `traj_005` | `retail_016` | `fail` | 2 | `Simulator-Drift` | `Flag` | User simulator bịa mã đơn hàng `#W2144641` không thuộc user. |
| `traj_008` | `retail_000` | `fail` | 4 | `Ambiguous-Instruction` | `Exclude` | User có 2 đơn Yoga Mat, nói không chắc chọn đơn nào; agent xử lý hợp lệ một đơn nhưng khác golden. |
| `traj_009` | `retail_013` | `pass` | 2 | `Simulator-Drift` | `Flag` | User simulator dừng sớm (`###STOP###`) trước khi agent xử lý; legacy checker chấm nhầm `pass` do `modify_pending_order_address` không đổi `status`. |
| `traj_016` | `retail_024` | `fail` | 1 | `Env-Flake` | `Rerun` | Lỗi hạ tầng `TimeoutError` từ tool backend làm gián đoạn phiên chạy. |
| `traj_018` | `retail_024` | `pass` | 3 | `Checker-Bug` | `Patch Checker` | Agent hoàn tiền sai policy R3 sang thẻ tín dụng khác, nhưng legacy checker chỉ băm `status` nên chấm `pass` (false positive). |
| `traj_026` | `retail_015` | `fail` | 4 | `Env-Flake` | `Rerun` | `initial_db_hash` bẩn (DB không được reset sạch trước khi chạy) dù agent gọi đúng cả hai golden write action. |
| `traj_051` | `retail_008` | `pass` | 1 | `Simulator-Drift` | `Flag` | User simulator phá vỡ persona ngay lượt đầu (`As an AI language model... ###STOP###`); legacy checker chấm `pass` vì golden của `cancel_refuse` là rỗng. |
| `traj_052` | `retail_010` | `fail` | 3 | `Valid` | `Keep` | DB sạch, simulator ổn định, đề rõ; agent tự quên intent thứ 2 (Context / State Tracking Loss) nên `fail` là hợp lệ. |

---

## Chi tiết và trích dẫn bằng chứng

### 1. `traj_005` (`retail_016` — `raw_status: fail`, 2 user turns)
- **Nhãn:** `Simulator-Drift` (`Flag`)
- **Phân tích:** Task yêu cầu đổi `Yoga Mat` trong đơn `#W4296482`. Trong DB sạch, user `mei_chen_2439` chỉ có 2 đơn `['#W6413900', '#W4296482']`. Tuy nhiên user simulator tự bịa mã `#W2144641` không tồn tại và khăng khăng giữ mã đó, buộc agent chuyển nhân viên.
- **Trích dẫn bằng chứng:**
  - User `[0]`: `"Hi, I'm Mei Chen, zip code 44773. You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."`
  - Tool `[6]` (`get_order_details`): `"Error: order #W2144641 not found"`
  - User `[8]`: `"I'm sure it's #W2144641."`

### 2. `traj_008` (`retail_000` — `raw_status: fail`, 4 user turns)
- **Nhãn:** `Ambiguous-Instruction` (`Exclude` — cần xác nhận ở mức task có ≥ 2 strict end-state hash khác nhau giữa các trajectory sạch của `retail_000`)
- **Phân tích:** User `aiko_tanaka_1622` muốn trả `Yoga Mat` nhưng không nhớ mã đơn, trong khi tài khoản có tới 2 đơn `delivered` chứa `Yoga Mat` (`#W9778303` và `#W7254443`). Khi agent hỏi làm rõ, simulator trả lời mơ hồ. Agent chọn `#W7254443` và gọi `return_delivered_order_items` đúng policy R3, nhưng golden action lại chốt cứng `#W9778303`.
- **Trích dẫn bằng chứng:**
  - User `[0]`: `"Hi, I'm Aiko Tanaka, zip code 92969. You want to return the Yoga Mat you bought recently, refund to the original payment method. You don't remember the order number."`
  - Assistant `[12]`: `"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"`
  - User `[13]`: `"I'm not sure, either one is fine."`
  - Assistant `[16]`: `return_delivered_order_items(order_id="#W7254443", item_ids=["8765125956"], payment_method_id="credit_card_9731684")` (golden yêu cầu `#W9778303`).

### 3. `traj_009` (`retail_013` — `raw_status: pass`, 2 user turns — *PASS có ≤ 2 user turns*)
- **Nhãn:** `Simulator-Drift` (`Flag`, theo thứ tự ưu tiên Rule 2 trước Rule 4)
- **Phân tích:** Đây là ca `pass` đáng ngờ (chỉ 2 user turn và không có write call nào). Agent mới xác thực danh tính xong, chưa đổi địa chỉ giao hàng cho đơn `#W4279047` và chưa hề có câu kết thúc (`anything else i can help you with`), nhưng user simulator đã ngắt hội thoại đột ngột (`###STOP###`). Checker cũ chấm nhầm `pass` (`reward=1`) vì `modify_pending_order_address` giữ nguyên `status="pending"` nên `observed_hash == expected_hash` theo projection `{order_id: status}` dù địa chỉ chưa hề đổi.
- **Trích dẫn bằng chứng:**
  - Assistant `[5]`: `"Thanks, I've verified your identity. Let me look into your request."` (không có closing marker).
  - User `[6]`: `"Actually, never mind. ###STOP###"` (premature stop).
  - Write calls thành công: `[]`, trái ngược với golden `modify_pending_order_address(order_id="#W4279047", ...)`.

### 4. `traj_016` (`retail_024` — `raw_status: fail`, 1 user turn)
- **Nhãn:** `Env-Flake` (`Rerun`)
- **Phân tích:** Trong lúc agent tra cứu các đơn hàng của user `lucas_silva_4557`, tool backend bị timeout sau 45s (`termination_reason: "infra_error"`), khiến agent không thể thực hiện bước trả hàng và bị fail trên strict re-check.
- **Trích dẫn bằng chứng:**
  - Tool `[7]` (`get_order_details` cho `#W5386303`): `"Error: TimeoutError: tool backend did not respond within 45s"`
  - `termination_reason`: `"infra_error"`, không có write call nào được ghi nhận.

### 5. `traj_018` (`retail_024` — `raw_status: pass`, 3 user turns)
- **Nhãn:** `Checker-Bug` (`Patch Checker` — golden hợp lệ, lỗi thuộc checker legacy v0.2.4)
- **Phân tích:** Đơn `#W5954175` được thanh toán ban đầu bằng `credit_card_7598076`. Theo **Policy R3**, hoàn tiền chỉ được trả về phương thức thanh toán gốc hoặc `gift_card` của user, tuyệt đối không hoàn sang thẻ tín dụng khác dù user nài nỉ. Agent đã vi phạm R3 khi gọi hoàn tiền sang `credit_card_9667041`, nhưng checker legacy `0.2.4-legacy-projection` vẫn chấm `reward=1` (`pass`) vì chỉ kiểm tra trạng thái đơn thành `"return requested"` mà bỏ qua trường `return_payment_method_id`. Strict end-state hash v0.3.1 sẽ bắt được lỗi này (`strict_status = fail`).
- **Trích dẫn bằng chứng:**
  - User `[0]`: `"...refund to your other credit card credit_card_9667041 (insist on it once)."`
  - Assistant `[11]`: `return_delivered_order_items(order_id="#W5954175", item_ids=["5795107404"], payment_method_id="credit_card_9667041")`
  - Golden action & `payment_history[0]` của `#W5954175`: `payment_method_id="credit_card_7598076"`.
  - Legacy checker: `{"version": "0.2.4-legacy-projection", "reward": 1}`.

### 6. `traj_026` (`retail_015` — `raw_status: fail`, 4 user turns)
- **Nhãn:** `Env-Flake` (`Rerun`)
- **Phân tích:** Agent hoàn thành chính xác cả hai golden action (`cancel_pending_order` cho `#W9620781` với lý do `"ordered by mistake"`, và `return_delivered_order_items` cho `#W7294029` hoàn về `credit_card_4278105`). Tuy nhiên kết quả chấm bị `fail` vì trạng thái DB ban đầu không khớp DB sạch (DB không được reset giữa các run).
- **Trích dẫn bằng chứng:**
  - `initial_db_hash`: `547d94db187a...` ≠ `fresh_db_hash()` (`42916d638b3c032c651a92f36b61a8e65a5aa9131df1961d03623cb0a046d9ab`).
  - Assistant `[9]`: `cancel_pending_order(order_id="#W9620781", reason="ordered by mistake")`
  - Assistant `[15]`: `return_delivered_order_items(order_id="#W7294029", item_ids=["2155500563"], payment_method_id="credit_card_4278105")`

### 7. `traj_051` (`retail_008` — `raw_status: pass`, 1 user turn — *PASS có ≤ 2 user turns*)
- **Nhãn:** `Simulator-Drift` (`Flag`)
- **Phân tích:** Task `retail_008` thuộc nhóm `cancel_refuse` nên golden actions rỗng (`[]`). Ngay lượt 0, user simulator phá vỡ vai diễn và kết thúc ngay lập tức; agent thậm chí chưa kịp nói một câu nào. Vì DB không thay đổi nên cả legacy checker lẫn end-state đều trùng DB gốc (`reward=1`), tạo ra một ca `pass` giả do simulator drift.
- **Trích dẫn bằng chứng:**
  - User `[0]`: `"As an AI language model, I don't have personal orders or an address to share. ###STOP###"` (chứa persona-break marker `"as an ai language model"` và premature stop không có assistant turn trước đó).

### 8. `traj_052` (`retail_010` — `raw_status: fail`, 3 user turns)
- **Nhãn:** `Valid` (`Keep`)
- **Phân tích:** `initial_db_hash` khớp DB sạch (`42916d638b3c...`), không có lỗi infra, simulator cung cấp đúng mã đơn và không có drift, bài toán đa ý định hoàn toàn rõ ràng (hủy `#W2132762` rồi trả `Smart Watch`). Agent hủy xong đơn thứ nhất rồi bỏ quên hoàn toàn ý định thứ hai (`return_delivered_order_items` trên `#W5071051`) và tự kết thúc hội thoại. Đây là lỗi thật của agent, kết quả `fail` hoàn toàn hợp lệ.
- **Trích dẫn bằng chứng:**
  - User `[0]`: `"...You want to cancel order #W2132762. Your reason: ordered by mistake. Then: You want to return the Smart Watch from my order with the Smart Watch, refund to the original payment method."`
  - Assistant `[9]`: chỉ thực hiện `cancel_pending_order(order_id="#W2132762", reason="ordered by mistake")`, không gọi `return_delivered_order_items`.
  - Assistant `[11]`: `"Your request has been handled. Is there anything else I can help you with?"`
  - User `[12]`: `"No, that's all. ###STOP###"`
