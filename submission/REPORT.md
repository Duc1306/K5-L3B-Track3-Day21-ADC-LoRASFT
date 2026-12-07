# LAB 21 · Báo cáo (1 trang)

Nhóm: ADC (Trịnh Minh Đức 2A202604078, Võ Trần Công 2A202604026) · Máy: Colab Tesla T4 (train), Kaggle T4 (so sánh §3, export §4) · Adapter: live do nhóm train (`n21-lora`)
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-ADC-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: adapter `n21-lora`: https://drive.google.com/file/d/1Zd5pA6_dlqUcefrtVPsz4hBkUwGaGqys/view?usp=sharing · GGUF: Q4_K_M (396.7 MB): https://drive.google.com/file/d/1PaTyVkIbeOHnKSblqARa3ib8l3tREBbG/view?usp=sharing, Q8_0 (639.4 MB): https://drive.google.com/file/d/1D195RWXwbRbDM4KyDVk4jtLyc6cnRWAy/view?usp=sharing · Công cụ AI đã dùng: Claude (Claude Code) để đọc code, chia việc, gỡ lỗi OOM và soạn nháp văn bản; số liệu lấy từ `results/` và log train, nhóm đã đọc lại phần nhận xét

## 1 · Mask audit
Ở mode `decision`, chỉ quyết định cuối của mỗi dòng mang loss: 37 / 1194 token (3.1%), gồm một khối `<tool_call>` và `<|im_end|>` (row A-0002, bước 3/4). System prompt, câu người dùng, các lượt gọi tool trước đó và mọi `<tool_response>` bị loại khỏi loss nhưng vẫn là context. Tool result bị loại vì đó là dữ liệu database trả về, không phải thứ model sinh ra; train lên nó là dạy model tự bịa observation. Với `--mode everything` thì 100% token mang loss, kể cả tool result. Prompt lúc inference là prefix của text lúc train (chi tiết và nhận xét: `submission/mask_audit.md`).

## 2 · Train
Config: LoRA r=16, α=32, target all-linear (attention + MLP), lr 2e-4, 1 epoch, effective batch 8, fp16 trên Colab Tesla T4 (adapter live, nhóm tự train) · rows: 1040 · thời gian: 11.9 phút (714 giây, 130 step).
Dữ liệu: 1058 trajectory → 782 sau lọc theo verdict → 727 sau khử trùng → 1040 dòng (mỗi quyết định một dòng), tách theo `task_id`, task dev không vào train (script `assert`). 34.400 / 1.118.648 token mang loss (3.1%). Tham số train: 10.092.544 / 606.142.464 (1.67%). Smoke run 32 dòng chạy hết không lỗi trong 0.6 phút. Số liệu lấy từ `train_meta.json` trong adapter ở link trên và log trong `notebooks/Lab21_colab.ipynb`. Nhóm train hai lần vì phiên Colab bị reset làm mất adapter lần đầu; adapter dùng cho §3–§4 là lần thứ hai (cùng config, cùng seed 21, cùng 1040 dòng).
Loss giảm từ 0.645 (step 5) xuống khoảng 0.001–0.004 ở cuối (0.0036 tại step 130, train_loss trung bình 0.058), có vài lần nhảy lên khoảng 0.015 (step 40, 60, 80–90). Loss xuống gần 0 vì phần mang loss chỉ là một khối `<tool_call>` ngắn, có format cố định, nên model học thuộc nhanh. Loss chỉ đo model chép lại quyết định trong trajectory train giỏi đến đâu, không cho biết model có gọi đúng tool, đúng tham số trên task dev chưa thấy hay không. Vì vậy nhóm không dùng loss để kết luận; §3 mới trả lời câu hỏi đó, bằng pass^k trên cùng dev task IDs.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)
60 task dev của contract `tool`, base và adapted dùng cùng danh sách `task_ids`, k = 3, temperature 0.7, backend HF, mọi run nhãn `live`. Base chạy hai prompt: zero (pass^k 0.07) và few (0.27); few tốt hơn nên được chọn làm baseline. Không chạy `--many` vì giới hạn thời gian GPU.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.98 | 3434 |
| regression: contract còn lại (`sql`) | base → adapted | 0.17 → 0.30 | |

Kết luận: Trên contract `tool`, adapter thắng prompt mạnh nhất của base. Adapter chạy zero-shot với prompt ngắn hơn (1056 so với 1920 token mỗi lần gọi) và đúng cả 3 lần ở 59/60 task, trong khi base few-shot chỉ đúng cả 3 lần ở 16/60 task. Mỗi task giải được tốn ít token hơn khoảng 3.9 lần (13283 → 3434). Lỗi duy nhất còn lại của adapter là task A-0346, 2 lần không tạo ticket. Contract `sql` không được train và cũng không bị regression: pass^k tăng 0.17 → 0.30 (10 → 18 task đúng cả 3 lần), +0.13. Nhóm cho rằng phần tăng chủ yếu đến từ format (0.68 → 0.98, model trả đúng một khối ```sql``` thường xuyên hơn), không phải từ SQL đúng hơn: 36/60 task vẫn sai cả 3 lần ở cả base lẫn adapted. Cái giá phải trả: khoảng 12 phút train trên T4, thêm một adapter phải quản lý, và adapter chỉ chuyên một contract.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.83 |

Chạy lại trên 30 task dev đầu của §3 (`same_task_ids: true`), k = 3, qua llama.cpp server. HF đạt 1.00 ở đây vì task lỗi A-0346 nằm ngoài 30 task này. f16 và Q8_0 không mất gì. Q4_K_M nhỏ hơn 3 lần so với f16 nhưng rớt xuống 0.83 (25/30 task đúng cả 3 lần, pass^1 0.91): 4 lần sai loại xe (truck thay vì van) và 4 lần không đổi trạng thái xe. Nhóm chọn Q8_0 làm bản dùng. Chat template nằm trong GGUF (`template_in_gguf: true`) và lúc chạy có gửi template kwargs.

## 5 · Điều chúng tôi chưa chắc
- Mẫu nhỏ: 60 task dev, k = 3, một seed train (21), một lần chạy. Một task ứng với ~0.017 pass^k, nên chênh 0.27 → 0.98 là chắc chắn, còn +0.13 ở `sql` và các mức chênh nhỏ có thể dao động khi đổi seed.
- Base chưa được thử many-shot, nên chưa chắc few là prompt mạnh nhất có thể của base.
- Export chỉ đo trên 30/60 task, và chạy bằng llama.cpp server thay vì HF. Mức rớt của Q4_K_M có thể lẫn cả khác biệt sampling giữa hai backend.
- Train trên Colab T4, còn so sánh và export chạy trên Kaggle T4. Thời gian (`wall_s`) vì thế không so sánh được giữa các bước.
- Dev task được sinh từ cùng một world LogiX và cùng các mẫu câu như dữ liệu train. Split theo `task_id` không có overlap, nhưng 0.98 chưa cho biết adapter làm tốt thế nào với yêu cầu thật, diễn đạt khác hẳn.
- Bonus `--no-template-kwargs` chưa chạy nên không có số trong báo cáo.
