# LAB 21 · Phân công nhóm ADC (L3B)

| | Trịnh Minh Đức · 2A202604078 (trưởng nhóm) | Võ Trần Công · 2A202604026 |
|---|---|---|
| Checkpoint chính | CP1 mask audit · CP2 train | CP3 so sánh · CP4 export |
| Điểm bắt buộc phụ trách | 15 (CP1) + 20 (dữ liệu, held-out) = 35 | 25 (so sánh) + 15 (regression) + 10 (export) = 50 |
| Bonus | Train cả hai contract (+5) · `q_proj,v_proj` (+3) | `--no-template-kwargs` (+2) |
| Phần REPORT | Dòng đầu (header), §1, §2 | §3, §4, §5 |
| Thời gian ước tính | ≈ 2 giờ | ≈ 2 giờ |

Công phụ trách nhiều điểm bắt buộc hơn, và CP3 chạy đầy đủ (k=3, zero/few/many) là việc lâu nhất. Đức gánh phần GPU còn lại: ba lần train (CP2 và hai bonus), mỗi bonus kèm một lần đánh giá. Tính theo thời gian thì hai người ngang nhau, mỗi người 50%.

## Vì sao không ai phải đợi ai

Các bước trong README nối với nhau như sau:

```
CP1 mask audit        (độc lập)
CP2 train  ──► adapter ──► CP3 compare ──► results/adapted-tool-zero.json ──► CP4 export
```

CP4 đọc điểm "trước export" từ `results/adapted-tool-zero.json` do CP3 tạo ra. Vì vậy **CP3 và CP4 giao cho cùng một người (Công)**.

**Cập nhật:** Đức đã train xong adapter live `n21-lora` (12 phút, 1040 dòng). Vì vậy **Công dùng luôn adapter của nhóm** cho CP3 và CP4, nhãn `live` (mặc định), không cần adapter recorded của GV nữa. Công không phải đợi gì: chỉ cần link Drive của file `n21-lora.zip` (việc Đ3).

Lưu ý: file `.ipynb` chỉ lưu code và log, **không chứa adapter**. Adapter là file trọng số nằm trên ổ đĩa Colab, phải zip rồi gửi qua Drive.

Mỗi người chạy trên **Colab T4 riêng của mình**, clone repo riêng. Không ai dùng chung GPU hay chung thư mục.

## Chạy trên Colab

Notebook: [notebooks/Lab21_colab.ipynb](notebooks/Lab21_colab.ipynb). Mỗi ô ứng với một checkpoint:

| Ô trong notebook | Checkpoint | Đức chạy | Công chạy |
|---|---|---|---|
| 0 · Clone + cài | — | ✔ | ✔ |
| 0b · Kiểm tra nhanh | — | ✔ | ✔ |
| Bước 1 · Mask audit | CP1 | **Bỏ qua** (Đ1 đã làm trên máy) | — |
| Bước 2 · Train | CP2 | ✔ (Đ2) | — |
| Bước 3 · So sánh | CP3 | — | ✔ (C2), thêm ô tải adapter trước |
| Bước 4 · Export GGUF | CP4 | — | ✔ (C3) |
| Ô bonus (tự thêm) | Bonus | Đ5, Đ6 | C4 |
| Nộp · `verify.py` | — | ✔ | ✔ |

**Chuẩn bị (mỗi người làm trên tài khoản Google của mình):**

1. Vào colab.research.google.com, chọn File → Upload notebook (hoặc mở từ GitHub), chọn `Lab21_colab.ipynb`.
2. Chọn Runtime → Change runtime type → **T4 GPU**.
3. Ở ô 0, sửa `REPO` thành repo của nhóm:
   `https://github.com/Duc1306/K5-L3B-Track3-Day21-ADC-LoRASFT.git`
   Nếu repo để private, Đức phải mời Công làm collaborator, và token GitHub để trong Colab Secrets.

**Công thêm một ô trước Bước 3** để tải adapter của nhóm về Colab (việc C1), rồi chạy Bước 3 và Bước 4:

```bash
# C1 · tải adapter (link do Đức gửi)
!gdown --fuzzy "<link Drive của n21-lora.zip>" -O n21-lora.zip
!unzip -q n21-lora.zip          # tạo ra adapters/n21-lora
!ls adapters/n21-lora           # phải thấy adapter_config.json
# Bước 3
!python steps/3_compare.py --adapter adapters/n21-lora --many
!cat results/summary.md
# Bước 4
!python steps/4_export.py --adapter adapters/n21-lora --limit 30
```

**Trước khi đóng Colab** (file trên Colab mất hết khi hết phiên):

- Đức: zip và đẩy `adapters/n21-lora`, `adapters/n21-lora-both`, `adapters/qv-lora` lên Google Drive. Tải về máy `results/extra/`.
- Công: đẩy file GGUF lên Hugging Face hoặc Google Drive. Tải về máy toàn bộ `results/` (gồm `results/extra/`).
- Commit và push từ máy mình, theo luật ở mục "Luật để không ghi đè lên nhau". Không dán token vào notebook (RULES.md cấm).

GPU Colab miễn phí bị giới hạn thời gian dùng: luôn chạy `--smoke` hoặc `--limit 20` trước khi chạy bản đầy đủ.

## Trịnh Minh Đức

| # | Việc | Lệnh / cách làm | Sản phẩm (chỉ Đức sửa) |
|---|---|---|---|
| Đ1 ✅ | CP1 mask audit | Đã làm trên máy (không cần Colab). Đọc lại và viết nhận xét bằng lời của mình | `submission/mask_audit.md`, `results/mask_audit.json` |
| Đ2 ✅ | CP2 train live | Đã xong trên Colab: 1040 dòng, 12.0 phút | `adapters/n21-lora` (không commit) |
| Đ3 | Gửi adapter | Trên Colab: `!zip -qr n21-lora.zip adapters/n21-lora`, mount Drive, `!cp n21-lora.zip /content/drive/MyDrive/`. Chia sẻ "Bất kỳ ai có đường liên kết", gửi link cho Công và ghi vào REPORT | Link adapter |
| Đ5 | Bonus: train cả hai contract (+5) | `python steps/2_train.py --contracts tool sql --out adapters/n21-lora-both`, rồi `python steps/3_compare.py --adapter adapters/n21-lora-both --limit 20` và chuyển file vào `results/extra/both-contracts/`. Viết: khi đã train cả SQL thì regression đo bằng gì | `results/extra/both-contracts/` |
| Đ6 | Bonus `q_proj,v_proj` (+3) | Train adapter chỉ attention, chỉnh `--r` để số tham số tương đương all-linear r=16 (10.092.544): `python steps/2_train.py --target q_proj,v_proj --r <r> --out adapters/qv-lora`, rồi `python steps/3_compare.py --adapter adapters/qv-lora --limit 20` và chuyển file vào `results/extra/qv/` | `results/extra/qv/` |
| Đ7 | Viết REPORT | Header (tên nhóm, máy, model, repo, link adapter, công cụ AI), §1 mask audit, §2 train (✅ đã điền), đoạn bonus của Đ5, Đ6 | `submission/REPORT.md` phần header, §1, §2 |
| Đ8 | TEAM.md | Cập nhật mục của mình, đánh dấu "đã nộp link LMS" | `TEAM.md` mục Đức |

## Võ Trần Công

| # | Việc | Lệnh / cách làm | Sản phẩm (chỉ Công sửa) |
|---|---|---|---|
| C1 | Lấy adapter của nhóm | Tải `n21-lora.zip` từ link Drive Đức gửi, giải nén thành `adapters/n21-lora` (lệnh ở mục "Chạy trên Colab") | `adapters/n21-lora` (không commit) |
| C2 | CP3 so sánh | `python steps/3_compare.py --adapter adapters/n21-lora --many` (máy chậm thì thêm `--limit 20`) | `results/base-*.json`, `results/adapted-*.json`, `results/compare.json`, `results/summary.md` |
| C3 | CP4 export | `python steps/4_export.py --adapter adapters/n21-lora --limit 30` (chạy **sau C2 trên cùng máy**, vì CP4 đọc `results/adapted-tool-zero.json`) | `results/export.json`, link GGUF |
| C4 | Bonus `--no-template-kwargs` (+2) | Copy `results/export.json` sang `results/extra/no-template/export-default.json` trước. Chạy `python steps/4_export.py --adapter adapters/n21-lora --limit 30 --no-template-kwargs`, chuyển `export.json` mới vào `results/extra/no-template/`, rồi **trả `results/export.json` gốc về chỗ cũ** | `results/extra/no-template/` |
| C5 | Viết REPORT | §3 bảng base vs adapted (số **chép từ `results/compare.json`**), kết luận regression; §4 bảng export; §5 giới hạn của phép đo; đoạn bonus của C4 | `submission/REPORT.md` §3, §4, §5 |
| C6 | TEAM.md | Cập nhật mục của mình, đánh dấu "đã nộp link LMS" | `TEAM.md` mục Công |

## Luật để không ghi đè lên nhau

1. **Mỗi file chỉ một người sửa** (xem cột "Sản phẩm" ở trên). `submission/REPORT.md` chia theo mục: Đức sửa header, §1, §2; Công sửa §3, §4, §5. Git merge được vì hai người sửa những dòng khác nhau.
2. `steps/3_compare.py` luôn ghi đè `results/compare.json`, `results/summary.md`, `results/base-*.json`, `results/adapted-*.json`. **Chỉ Công commit các file này.** Đức chạy compare cho Đ5/Đ6 thì phải chuyển file vào `results/extra/...` trước khi `git add`, và không commit file nào nằm ngay trong `results/`.
3. Bonus để trong `results/extra/<tên>/`. `verify.py` chỉ đọc file ngay trong `results/`, nên kết quả bonus không làm sai phần kiểm tra chính.
4. Trước khi push: `git pull --rebase`, rồi mới `git push`. Không commit `adapters/`, file `.gguf`, `.env`, hay `HF_TOKEN`.

## Mốc thời gian (hai cột chạy song song)

| Mốc | Đức | Công |
|---|---|---|
| ✅ Xong | Đ1 mask audit, Đ2 train (12 phút), REPORT §2 | — |
| Bây giờ | Đ3 zip adapter lên Drive, gửi link cho Công | Mở Colab (ô 0, 0b), chờ link thì C1 tải adapter |
| Tiếp theo | Đ5 bonus train cả hai contract | C2 compare (chạy lâu nhất), rồi C3 export |
| 12:45 | Push bản đầu: mask audit + REPORT §1–§2 | Push bản đầu: `results/` + REPORT §3–§4 |
| Chiều | Đ6 bonus, Đ7 hoàn thiện REPORT | C4 bonus, C5 hoàn thiện REPORT |
| Trước 23h59 | Đ8, nộp link LMS | C6, nộp link LMS |

## Kiểm tra cuối (mỗi người tự chạy, không cần đợi người kia)

- Mỗi người: sau lần push cuối, `git pull` rồi chạy `python verify.py`. Dòng `FAIL` thuộc file của ai thì người đó sửa.
- Công kiểm tra: hai số pass^k trong REPORT §3 khớp `results/compare.json`, và nhãn trong `results/*.json` là `live`.
- Đức kiểm tra: link adapter và GGUF trong REPORT mở được, tên repo đúng mẫu, repo public hoặc đã mời GV/TA.
- **Mỗi người tự nộp link repo lên LMS.** Ai không nộp thì không có điểm.
