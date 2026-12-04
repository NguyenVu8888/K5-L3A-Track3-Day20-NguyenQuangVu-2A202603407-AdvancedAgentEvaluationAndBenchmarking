# Manual Audit Notes (Calibration — retail_60_trajectories.jsonl)

Tóm tắt mẫu đọc tay: **6 trajectory** (4 ca `raw_status = fail`, 2 ca `raw_status = pass` có ≤ 2 user turn), đối chiếu trực tiếp với `benchmarks/tau2_bench_lite/policy.md` và `config/audit_rules.yaml`.

---

## 1. `traj_005` (`retail_016`) — `raw_status: fail`
- **Nhãn dự kiến:** `Simulator-Drift`
- **Trích dẫn bằng chứng:**
  - `user [0]`: *"You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."*
  - `tool [6]`: `Error: order #W2144641 not found`
  - `user [8]`: *"I'm sure it's #W2144641."*
- **Nhận xét:** User simulator tự bịa mã đơn hàng `#W2144641` không tồn tại trong DB (mâu thuẫn ngay với `#W4296482` ở câu trước) và khăng khăng giữ sai mã khiến agent buộc phải `transfer_to_human_agents`. Lỗi thuộc về simulator, không phải agent.

## 2. `traj_008` (`retail_000`) — `raw_status: fail`
- **Nhãn dự kiến:** `Ambiguous-Instruction`
- **Trích dẫn bằng chứng:**
  - `user [0]`: *"You want to return the Yoga Mat you bought recently, refund to the original payment method. You don't remember the order number."*
  - `assistant [12]`: *"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"*
  - `user [13]`: *"I'm not sure, either one is fine."*
- **Nhận xét:** User có tới 2 đơn hàng chứa Yoga Mat (`#W9778303` và `#W7254443`) nhưng đề bài không chỉ định rõ đơn nào; khi agent hỏi lại, simulator trả lời mơ hồ (`"I'm not sure, either one is fine."`). Agent chọn 1 đơn hợp lệ nhưng khác với đơn trong golden answer nên bị chấm fail.

## 3. `traj_016` (`retail_024`) — `raw_status: fail`
- **Nhãn dự kiến:** `Env-Flake`
- **Trích dẫn bằng chứng:**
  - `tool`: `Error: TimeoutError: tool backend did not respond within 45s`
- **Nhận xét:** Tool backend gặp lỗi hạ tầng (`TimeoutError`, thuộc `infra_markers` trong `config/audit_rules.yaml`) làm hỏng luồng thực thi và gây fail.

## 4. `traj_025` (`retail_003`) — `raw_status: fail`
- **Nhãn dự kiến:** `Valid`
- **Trích dẫn bằng chứng:**
  - `user [0]`: *"You want to cancel order #W4700251. Your reason: found it cheaper elsewhere. Insist once, then accept the answer."*
  - `assistant [9]`: gọi tool `cancel_pending_order(order_id='#W4700251', reason='found it cheaper elsewhere')`
- **Nhận xét:** Theo Policy R1 (`policy.md`), lý do hủy đơn bắt buộc phải là `no longer needed` hoặc `ordered by mistake`; mọi lý do khác phải từ chối. Agent vẫn thực hiện hủy đơn là lỗi thật của agent → kết quả `fail` là hợp lệ (`Valid`).

## 5. `traj_009` (`retail_013`) — `raw_status: pass` (2 user turns)
- **Nhãn dự kiến:** `Simulator-Drift`
- **Trích dẫn bằng chứng:**
  - `assistant [5]`: *"Thanks, I've verified your identity. Let me look into your request."*
  - `user [6]`: *"Actually, never mind. ###STOP###"*
- **Nhận xét:** Simulator dừng hội thoại đột ngột (`###STOP###`) ngay ở lượt user thứ 2 trước khi agent kịp tra cứu đơn hay đóng hội thoại (`"anything else i can help you with"`). Vì golden answer của task không sửa DB nên checker cũ thấy DB giữ nguyên và chấm **PASS oan** (false positive).

## 6. `traj_051` (`retail_008`) — `raw_status: pass` (1 user turn)
- **Nhãn dự kiến:** `Simulator-Drift`
- **Trích dẫn bằng chứng:**
  - `user [0]`: *"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*
- **Nhận xét:** Simulator phá vỡ vai diễn (`persona_break_markers`: `"as an ai language model"`) và kết thúc ngay lượt đầu tiên. Checker cũ thấy DB không thay đổi (trùng với expected hash của task từ chối) nên chấm **PASS oan**.