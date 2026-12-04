# Report C-M1 — NguyenQuangVu-2A202603407

Frozen at `2026-12-04T12:15:35+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.12.10)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Stay on tau2-bench-retail: longest simulator failure streak is 12.0 min (<= 15.0 min) and spend $0.00 <= budget $15.00.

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
- **Checker-Bug (`traj_058`, task `retail_002`, action `Patch Checker`):** User yêu cầu *"return the Desk Lamp ... refund to your other credit card credit_card_9613863"*. Agent đã vi phạm Policy R3 khi gọi `return_delivered_order_items(order_id='#W6332106', item_ids=['7774981744'], payment_method_id='credit_card_9613863')` thay vì hoàn về phương thức thanh toán gốc (`paypal_6828616`). Tuy nhiên, legacy checker v0.2.4 chỉ hash `{order_id: status}` nên thấy trạng thái đơn đã đổi là chấm **PASS oan** (`legacy reward=1`), trong khi strict checker v0.3.1 hash toàn bộ DB phát hiện sai lệch (`obs=6d63fd6cdadc != golden=dbc2b1fe0a30`, `strict=0`).
- **Simulator-Drift (`traj_005`, task `retail_016`, action `Flag`):** Ngay ở turn 0, user simulator tự bịa mã đơn hàng không tồn tại trong DB: *"You want to exchange the Yoga Mat from order #W4296482 ... The order number is #W2144641."* Khi tool trả về `Error: order #W2144641 not found` và agent hỏi xác nhận lại, simulator vẫn khăng khăng *"I'm sure it's #W2144641."* khiến agent buộc phải `transfer_to_human_agents`. Ca fail này do lỗi hallucination của user simulator, không phải lỗi năng lực của agent.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

On the 50-task retail slice (100 trials), Run 0 (Local) achieves pass^1 = 0.4300 while Run 3 (Ref) achieves pass^1 = 0.9000, giving a total gap of +47.0 pp (+47 passes). Decomposing one factor at a time yields Δ_Harness = +24.0 pp (+24 passes, +51.1% of gap), Δ_Simulator = +7.0 pp (+7 passes, +14.9% of gap), Δ_Model = +16.0 pp (+16 passes, +34.0% of gap). Because Harness is the largest contributor (+24.0 pp, +51.1% of the gap), fixing the Harness layer is priority #1. Compared to the GV reference (pass^1 = 0.9000), the replication residual is +0.0 pp (+0 passes).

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
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.
- **Priority #1 — `Harness / Infra Error` (70/95 failures = 73.68%, leverage 0.9, priority_score 0.6631):**
  - *Nguyên nhân thực tế:* 67/70 ca fail do `agent_harness` cắt cụt kết quả trả về từ tool (`[truncated by harness]`) làm mất `item_id`/`order_id`/`payment_method_id` khiến agent không thực hiện được write call nào; 3/70 ca còn lại do `termination_reason=infra_error` (`retail_001/3`, `retail_013/2`, `retail_030/1`).
  - *Biện pháp sửa cụ thể trong N21:* Nâng giới hạn độ dài tool output trong `agent_harness` (hoặc cấu trúc/nén JSON trả về chỉ giữ các trường cần thiết thay vì cắt ngang chuỗi) để bảo toàn toàn vẹn schema trả về; đồng thời bổ sung retry với exponential backoff ở tầng gọi tool khi gặp lỗi hạ tầng tạm thời.
  - *Metric kỳ vọng cải thiện:* Tăng mạnh `pass^1` (từ `0.4722` hướng tới `~0.75+`) và `pass^4` (từ `0.3333`), đồng thời giảm rõ rệt `cost_per_solved_task_usd` (từ `$0.0160`) và `latency_per_solved_task_sec` (từ `25.89 s`).
- **Priority #2 — `Tool Schema / Arg Error` (9/95 failures = 9.47%, leverage 0.7, priority_score 0.0663):**
  - *Nguyên nhân thực tế:* Cả 9 ca đều do agent gọi write tool thiếu tham số bắt buộc và không tự sửa sau khi tool báo lỗi: thiếu `address` ở `modify_pending_order_address` (`retail_004`×3, `retail_044`×2), thiếu `reason` ở `cancel_pending_order` (`retail_015`, `retail_045`), và thiếu `payment_method_id` ở `exchange_delivered_order_items` (`retail_005`) / `return_delivered_order_items` (`retail_036`).
  - *Biện pháp sửa cụ thể trong N21:* Bổ sung JSON Schema chặt chẽ (khai báo đầy đủ `required` fields + ví dụ cấu trúc `address` object trong mô tả tool) và thêm bước validate tham số + phản hồi lỗi có hướng dẫn sửa ngay trong harness để agent tự retry thành công trong cùng hội thoại.
  - *Metric kỳ vọng cải thiện:* Đưa tỷ lệ `Tool Schema / Arg Error` về gần `0%`, cộng thêm ~`+4–5 pp` vào `pass^1` và cải thiện độ ổn định `pass^4` trên các nhóm task `modify_address`, `cancel`, `exchange`.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
