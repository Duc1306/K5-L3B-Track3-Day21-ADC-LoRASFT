# LAB 21 · Phân công nhóm ADC (L3B)

| | Trịnh Minh Đức · 2A202604078 (trưởng nhóm) | Võ Trần Công · 2A202604026 |
|---|---|---|
| Checkpoint chính | CP1 mask audit · CP2 train | CP3 so sánh · CP4 export |
| Điểm bắt buộc phụ trách | 15 (CP1) + 20 (dữ liệu, held-out) = 35 | 25 (so sánh) + 15 (regression) + 10 (export) = 50 |
| Bonus | Train cả hai contract (+5) | `q_proj,v_proj` (+3) · `--no-template-kwargs` (+2) |
| Phần REPORT | Dòng đầu (header), §1, §2 | §3, §4, §5 |
| Thời gian ước tính | ≈ 2 giờ | ≈ 2 giờ |

Công phụ trách nhiều điểm bắt buộc hơn. Đức gánh phần GPU nặng hơn (hai lần train và một lần đánh giá bonus). Tính theo thời gian thì hai người ngang nhau, mỗi người 50%.

## Vì sao không ai phải đợi ai

Các bước trong README nối với nhau như sau:

```
CP1 mask audit        (độc lập)
CP2 train  ──► adapter ──► CP3 compare ──► results/adapted-tool-zero.json ──► CP4 export
```

CP4 đọc điểm "trước export" từ `results/adapted-tool-zero.json` do CP3 tạo ra. Vì vậy **CP3 và CP4 giao cho cùng một người (Công)**.

Để Công không phải đợi Đức train xong, **Công dùng adapter recorded của GV** cho CP3 và CP4, và gắn nhãn `--label recorded`. RULES.md cho phép làm vậy, miễn là ghi nhãn đúng. Đức vẫn train adapter live song song để lấy điểm CP2. Adapter live được đánh giá riêng trong phần việc của Đức (xem việc Đ4).

Mỗi người chạy trên **Colab T4 riêng của mình**, clone repo riêng. Không ai dùng chung GPU hay chung thư mục.

## Chạy trên Colab

Notebook: [notebooks/Lab21_colab.ipynb](notebooks/Lab21_colab.ipynb). Mỗi ô ứng với một checkpoint:

| Ô trong notebook | Checkpoint | Đức chạy | Công chạy |
|---|---|---|---|
| 0 · Clone + cài | — | ✔ | ✔ |
| 0b · Kiểm tra nhanh | — | ✔ | ✔ |
| Bước 1 · Mask audit | CP1 | ✔ (Đ1) | — |
| Bước 2 · Train | CP2 | ✔ (Đ2) | — |
| Bước 3 · So sánh | CP3 | — | ✔ (C2), sửa lệnh |
| Bước 4 · Export GGUF | CP4 | — | ✔ (C3), sửa lệnh |
| Ô bonus (tự thêm) | Bonus | Đ4, Đ5 | C4, C5 |
| Nộp · `verify.py` | — | ✔ | ✔ |

**Chuẩn bị (mỗi người làm trên tài khoản Google của mình):**

1. Vào colab.research.google.com, chọn File → Upload notebook (hoặc mở từ GitHub), chọn `Lab21_colab.ipynb`.
2. Chọn Runtime → Change runtime type → **T4 GPU**.
3. Ở ô 0, sửa `REPO` thành repo của nhóm:
   `https://github.com/Duc1306/K5-L3B-Track3-Day21-ADC-LoRASFT.git`
   Nếu repo để private, Đức phải mời Công làm collaborator, và token GitHub để trong Colab Secrets.

**Công sửa lệnh ở ô Bước 3 và Bước 4** để dùng adapter của GV (tải về `adapters/gv-recorded` trước, việc C1):

```bash
# Bước 3
!python steps/3_compare.py --adapter adapters/gv-recorded --label recorded --many
!cat results/summary.md
# Bước 4
!python steps/4_export.py --adapter adapters/gv-recorded --limit 30
```

**Trước khi đóng Colab** (file trên Colab mất hết khi hết phiên):

- Đức: đẩy `adapters/n21-lora` và `adapters/n21-lora-both` lên Hugging Face hoặc Google Drive. Tải về máy `submission/mask_audit.md`, `results/mask_audit.json` và `results/extra/`.
- Công: đẩy file GGUF lên Hugging Face hoặc Google Drive. Tải về máy toàn bộ `results/` (gồm `results/extra/`).
- Commit và push từ máy mình, theo luật ở mục "Luật để không ghi đè lên nhau". Không dán token vào notebook (RULES.md cấm).

GPU Colab miễn phí bị giới hạn thời gian dùng: luôn chạy `--smoke` hoặc `--limit 20` trước khi chạy bản đầy đủ.

## Trịnh Minh Đức

| # | Việc | Lệnh / cách làm | Sản phẩm (chỉ Đức sửa) |
|---|---|---|---|
| Đ1 | CP1 mask audit | `python steps/1_mask_audit.py` rồi `python steps/1_mask_audit.py --mode everything`. Đọc phần xanh/xám, viết 3–5 câu nhận xét vào cuối file, xoá dòng `<!-- auto -->` | `submission/mask_audit.md`, `results/mask_audit.json` |
| Đ2 | CP2 train live | `python steps/2_train.py --smoke` (1–2 phút), rồi `python steps/2_train.py`. Ghi lại số dòng train và thời gian train từ output | `adapters/n21-lora` (không commit) |
| Đ3 | Upload adapter | Đẩy `adapters/n21-lora` lên Hugging Face hoặc Drive, lấy link | Link adapter |
| Đ4 | Đo adapter live (để REPORT §2 có số) | `python steps/3_compare.py --adapter adapters/n21-lora --limit 20`, rồi chuyển các file vừa sinh vào `results/extra/live-adapter/` | `results/extra/live-adapter/` |
| Đ5 | Bonus: train cả hai contract (+5) | `python steps/2_train.py --contracts tool sql --out adapters/n21-lora-both`, rồi `python steps/3_compare.py --adapter adapters/n21-lora-both --limit 20` và chuyển file vào `results/extra/both-contracts/`. Viết: khi đã train cả SQL thì regression đo bằng gì | `results/extra/both-contracts/` |
| Đ6 | Viết REPORT | Header (tên nhóm, máy, model, repo, link adapter, công cụ AI), §1 mask audit, §2 train (config r=16 α=32 all-linear lr 2e-4 1 epoch, số dòng, thời gian, vì sao không chọn adapter theo loss), đoạn bonus của Đ5 | `submission/REPORT.md` phần header, §1, §2 |
| Đ7 | TEAM.md | Cập nhật mục của mình, đánh dấu "đã nộp link LMS" | `TEAM.md` mục Đức |

## Võ Trần Công

| # | Việc | Lệnh / cách làm | Sản phẩm (chỉ Công sửa) |
|---|---|---|---|
| C1 | Lấy adapter recorded | Hỏi GV/TA link adapter tham chiếu, tải về `adapters/gv-recorded` | `adapters/gv-recorded` (không commit) |
| C2 | CP3 so sánh | `python steps/3_compare.py --adapter adapters/gv-recorded --label recorded --many` (máy chậm thì thêm `--limit 20`) | `results/base-*.json`, `results/adapted-*.json`, `results/compare.json`, `results/summary.md` |
| C3 | CP4 export | `python steps/4_export.py --adapter adapters/gv-recorded --limit 30` (chạy **sau C2 trên cùng máy**, vì CP4 đọc `results/adapted-tool-zero.json`) | `results/export.json`, link GGUF |
| C4 | Bonus `--no-template-kwargs` (+2) | Copy `results/export.json` sang `results/extra/no-template/export-default.json` trước. Chạy `python steps/4_export.py --adapter adapters/gv-recorded --limit 30 --no-template-kwargs`, chuyển `export.json` mới vào `results/extra/no-template/`, rồi **trả `results/export.json` gốc về chỗ cũ** | `results/extra/no-template/` |
| C5 | Bonus `q_proj,v_proj` (+3) | Train adapter chỉ attention, chỉnh `--r` để số tham số tương đương all-linear r=16: `python steps/2_train.py --target q_proj,v_proj --r <r> --out adapters/qv-lora`, rồi `python steps/3_compare.py --adapter adapters/qv-lora --limit 20` và chuyển file vào `results/extra/qv/`. **Trước bước này phải backup các file chính của C2**, rồi chép lại sau khi chạy xong | `results/extra/qv/` |
| C6 | Viết REPORT | §3 bảng base vs adapted (số **chép từ `results/compare.json`**), kết luận regression; §4 bảng export; §5 giới hạn của phép đo; đoạn bonus của C4, C5 | `submission/REPORT.md` §3, §4, §5 |
| C7 | TEAM.md | Cập nhật mục của mình, đánh dấu "đã nộp link LMS" | `TEAM.md` mục Công |

## Luật để không ghi đè lên nhau

1. **Mỗi file chỉ một người sửa** (xem cột "Sản phẩm" ở trên). `submission/REPORT.md` chia theo mục: Đức sửa header, §1, §2; Công sửa §3, §4, §5. Git merge được vì hai người sửa những dòng khác nhau.
2. `steps/3_compare.py` luôn ghi đè `results/compare.json`, `results/summary.md`, `results/base-*.json`, `results/adapted-*.json`. **Chỉ Công commit các file này.** Đức chạy compare cho Đ4/Đ5 thì phải chuyển file vào `results/extra/...` trước khi `git add`, và không commit file nào nằm ngay trong `results/`.
3. Bonus để trong `results/extra/<tên>/`. `verify.py` chỉ đọc file ngay trong `results/`, nên kết quả bonus không làm sai phần kiểm tra chính.
4. Trước khi push: `git pull --rebase`, rồi mới `git push`. Không commit `adapters/`, file `.gguf`, `.env`, hay `HF_TOKEN`.

## Mốc thời gian (hai cột chạy song song)

| Mốc | Đức | Công |
|---|---|---|
| 11:00 | Mở Colab (ô 0, 0b), Đ1 mask audit, Đ2 smoke | Mở Colab (ô 0, 0b), C1 lấy adapter GV, bắt đầu C2 compare |
| 11:20 | Đ2 train thật | C2 compare (chạy lâu nhất) |
| 12:05 | Đ3 upload, Đ4 đo adapter live | C3 export |
| 12:45 | Push bản đầu: mask audit + REPORT §1–§2 | Push bản đầu: `results/` + REPORT §3–§4 |
| Chiều | Đ5 bonus, Đ6 hoàn thiện REPORT | C4, C5 bonus, C6 hoàn thiện REPORT |
| Trước 23h59 | Đ7, nộp link LMS | C7, nộp link LMS |

## Kiểm tra cuối (mỗi người tự chạy, không cần đợi người kia)

- Mỗi người: sau lần push cuối, `git pull` rồi chạy `python verify.py`. Dòng `FAIL` thuộc file của ai thì người đó sửa.
- Công kiểm tra: hai số pass^k trong REPORT §3 khớp `results/compare.json`, và nhãn trong `results/*.json` là `recorded`.
- Đức kiểm tra: link adapter và GGUF trong REPORT mở được, tên repo đúng mẫu, repo public hoặc đã mời GV/TA.
- **Mỗi người tự nộp link repo lên LMS.** Ai không nộp thì không có điểm.
