# LAB 21 · Nhóm

Tên nhóm: ADC · Lớp: L3B · Repo: K5-L3B-Track3-Day21-ADC-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Trịnh Minh Đức (trưởng nhóm) | 2A202604078 | CP1 mask audit · CP2 train LoRA (live) · bonus train cả hai contract | [có / chưa] |
| 2 | Võ Trần Công | 2A202604026 | CP3 so sánh base vs adapted · CP4 export GGUF · bonus q_proj,v_proj + no-template-kwargs | [có / chưa] |

Phân công chi tiết: xem [PHAN_CONG.md](PHAN_CONG.md).

# Cá nhân

Mỗi thành viên có một mục, đặt tên theo mẫu `## HoVaTen-MSSV` (không dấu).

## TrinhMinhDuc-2A202604078

- Checkpoint đã làm: CP1, CP2
- Đã làm gì: Chạy mask audit (mode decision và everything), đọc mask và viết nhận xét vì sao tool result không mang loss. Train adapter LoRA live trên Colab T4 (r=16, α=32, all-linear, lr 2e-4, 1 epoch), upload adapter và ghi config, số dòng, thời gian train vào REPORT §1–§2. Làm bonus train cả hai contract (`--contracts tool sql`) và giải thích lúc đó đo regression bằng gì.
- Đóng góp: 50%

## VoTranCong-2A202604026

- Checkpoint đã làm: CP3, CP4
- Đã làm gì: Chạy so sánh base (zero, few, many) với adapted trên cùng dev task IDs, k = 3, đo regression trên contract SQL, viết REPORT §3. Export GGUF (f16 → Q8_0, Q4_K_M), chạy lại dev slice và so với điểm trước export, viết REPORT §4–§5. Làm bonus `--target q_proj,v_proj` và `--no-template-kwargs`.
- Đóng góp: 50%
