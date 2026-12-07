# LAB 21 · Báo cáo (1 trang)

Nhóm: [điền tên thành viên] · Máy: [điền: Colab T4 / GPU / Mac / CPU] · Adapter: [điền: live do nhóm train / recorded của GV]
Đường: [điền: LogiX / tự do: dữ liệu của nhóm, benchmark của nhóm, hay cả hai] · Model: [điền: Qwen3-0.6B hoặc model nhóm chọn]
Repo: [điền tên repo theo SUBMISSION.md] · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: adapter `n21-lora`: https://drive.google.com/file/d/1Zd5pA6_dlqUcefrtVPsz4hBkUwGaGqys/view?usp=sharing · GGUF: [điền link] · Công cụ AI đã dùng: [điền, hoặc "không"]

## 1 · Mask audit
[viết 2–3 câu: phần nào được tính loss, phần nào bị loại, vì sao]

## 2 · Train
Config: LoRA r=16, α=32, target all-linear (attention + MLP), lr 2e-4, 1 epoch, effective batch 8, fp16 trên Colab Tesla T4 (adapter live, nhóm tự train) · rows: 1040 · thời gian: 11.9 phút (714 giây, 130 step).
Dữ liệu: 1058 trajectory → 782 sau lọc theo verdict → 727 sau khử trùng → 1040 dòng (mỗi quyết định một dòng), tách theo `task_id`, task dev không vào train (script `assert`). 34.400 / 1.118.648 token mang loss (3.1%). Tham số train: 10.092.544 / 606.142.464 (1.67%). Smoke run 32 dòng chạy hết không lỗi trong 0.6 phút. Số liệu lấy từ `train_meta.json` trong adapter ở link trên và log trong `notebooks/Lab21_colab.ipynb`. Nhóm train hai lần vì phiên Colab bị reset làm mất adapter lần đầu; adapter dùng cho §3–§4 là lần thứ hai (cùng config, cùng seed 21, cùng 1040 dòng).
Loss giảm từ 0.645 (step 5) xuống khoảng 0.001–0.004 ở cuối (0.0036 tại step 130, train_loss trung bình 0.058), có vài lần nhảy lên khoảng 0.015 (step 40, 60, 80–90). Loss xuống gần 0 vì phần mang loss chỉ là một khối `<tool_call>` ngắn, có format cố định, nên model học thuộc nhanh. Loss chỉ đo model chép lại quyết định trong trajectory train giỏi đến đâu, không cho biết model có gọi đúng tool, đúng tham số trên task dev chưa thấy hay không. Vì vậy nhóm không dùng loss để kết luận; §3 mới trả lời câu đó.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
