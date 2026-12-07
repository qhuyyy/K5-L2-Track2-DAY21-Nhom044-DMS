# Kế hoạch nhóm Day 21 · DMS (gói g01)

File này là kịch bản làm bài của nhóm: ai làm gì, chạy lệnh nào, và **điều kiện** phải đạt trước khi sang bước
tiếp theo. Tài liệu gốc vẫn là [STUDENT_LAB.md](STUDENT_LAB.md) (guideline mục 4, quy trình mục 5),
[CHECKPOINTS.md](CHECKPOINTS.md) và [SUBMISSION.md](SUBMISSION.md). Chỗ nào khác nhau thì theo tài liệu gốc.
Giải thích guideline và ví dụ đầu ra của từng bước: [GUIDE_EXAMPLES.md](GUIDE_EXAMPLES.md).

> Repo này **public**. Trong repo chỉ dùng mã thành viên **M1–M5**, không ghi tên thật hay MSSV. Bảng mã ↔ tên
> được gửi trong nhóm chat.

## 1. Thông tin chung

| Mục | Giá trị |
|---|---|
| Gói đề | `day21-g01-package.zip`, giải nén ở gốc repo (tạo `data/`, không commit) |
| Tên task trên CVAT | `day21-g01-state-g01-cN`, `day21-g01-landmark-g01-cN` (N = 1, 2, 3); bản độc lập thêm đuôi `-r2` |
| `driver_id` (track video) | `drv-g01` |
| `face_uid` (box face trên ảnh) | `<clip_id>-drv`: `g01-c1-drv`, `g01-c2-drv`, `g01-c3-drv`; ảnh thật `g01-c1r-drv`, `g01-c2r-drv`, `g01-c3r-drv` |
| Dữ liệu | 3 clip tổng hợp 16 s, 30 fps (480 frame); 12 ảnh landmark (9 tổng hợp + 3 ảnh thật LaPa) |
| Kịch bản clip | c1 mệt mỏi · c2 mất tập trung (camera xám) · c3 bị che |
| Ảnh thật | c1r mặt quay nghiêng · c2r bị che · c3r biểu cảm mạnh. Chỉ gán mặt có tâm gần toạ độ ghi trong `data/README_day21-g01.md` |
| Phiên bản | CVAT local (ghi đúng bản của máy bạn), dms_lab 1.1.0, guideline dms-lab-v1.1 |
| Hạn nộp | **23:59 ngày làm lab, giờ Việt Nam**: link fork public có tag `day21-submission` trên LMS |

## 2. Phân vai

| Mã | Vai | Gán nhãn | Việc thêm |
|---|---|---|---|
| M1 | Annotator A | `--clips c1`: video c1 + 3 ảnh tổng hợp c1 + ảnh thật c1r | Sửa flag của c1 |
| M2 | Annotator B | `--clips c2`: video c2 + 3 ảnh tổng hợp c2 + ảnh thật c2r | Sửa flag của c2; viết `submission/report.md` |
| M3 | Annotator C | `--clips c3`: video c3 + 3 ảnh tổng hợp c3 + ảnh thật c3r | Sửa flag của c3; viết `submission/README.md`; gắn tag nộp bài |
| M4 | Annotator độc lập | `--clips c1 --replica 2`: video c1 + 3 ảnh tổng hợp c1 (không có ảnh thật) | Bonus (tuỳ chọn) |
| M5 | Reviewer / Data engineer / QC | Không gán | Gom ZIP, `normalize`, `check`, review log, đo đồng thuận, phân xử c1, phiếu QC, gom `submission/` |

Nguyên tắc cho cả nhóm:

- Mỗi người gán trên **CVAT ở máy mình**. Giữa các máy chỉ gửi **ZIP annotations-only** qua kênh riêng của nhóm;
  không gửi ảnh, video, `.env` hay token.
- **M1 và M4 không xem bài của nhau** (không xem màn hình, không gửi ZIP cho nhau) cho đến khi cả hai đã export.
- Lệnh ghi lên CVAT (`create-tasks`) luôn chạy **dry-run trước**, đọc danh sách task, rồi mới thêm `--apply`.
- Không commit `.env`, `data/`, ảnh, video, gói đề. Chỉ thư mục `submission/` (và file kế hoạch này) được commit.
- Gặp chỗ guideline không rõ: hỏi M5 trước khi đoán, M5 ghi lại cách xử lý để cả nhóm làm giống nhau.

## 3. Dòng thời gian

Mốc tính từ lúc bắt đầu thực hành (sau buổi demo).

| Mốc | M1, M2, M3 | M4 | M5 | Điều kiện sang mốc sau |
|---|---|---|---|---|
| Trước 0:00 | Setup (mục 4) | Setup | Setup | Ai cũng `0 FAIL`; M1–M4 có `[PASS] CVAT auth` |
| 0:00–0:15 | Tạo task, làm E1–E4 | Tạo task `-r2`, làm E1–E4 | Luyện `check` trên `fixtures/public` | Mỗi người gán thấy đúng 2 task của mình trên CVAT |
| 0:15–1:15 | Gán clip + 4 ảnh | Gán c1 + 3 ảnh, độc lập | Trả lời câu hỏi guideline, chuẩn bị `qc/` | Đã Save trên CVAT |
| 1:15–1:35 | Export lần 1, tự kiểm, gửi 2 ZIP | Export `-r2`, gửi 2 ZIP | Gom 6 ZIP, `normalize` + `check` | `reports/before/` đủ 3 clip, 12 ảnh, không có NOTE "not in these exports" |
| 1:35–2:15 | Sửa flag được giao, export lần 2 vào thư mục mới | (Bonus) | Review flag, ghi `review_log.csv`, gom 6 ZIP mới | `reports/after/` có; review log ≥ 3 dòng đủ quyết định và bằng chứng |
| 2:15–2:35 | M1 sửa c1 theo phân xử (nếu có) | — | `compare --intersect`, phân xử, phiếu QC, `qc` | `qc/agreement.json`, `qc_form.csv`, `qc_summary.json` có |
| 2:35–3:00 | M2 viết report, M3 viết README + gắn tag | Ghi phần bonus (nếu làm) | Gom `submission/`, commit, push | Tag `day21-submission` trên fork trỏ đúng commit cuối |

Luồng ZIP giữa các máy:

```text
M1, M2, M3 ── 6 ZIP lần 1 (exports/before) ──▶ M5: normalize + check → reports/before → review_log
     ▲                                                  │ gửi flag theo clip_id + frame / tên ảnh
     └──────────────── sửa trên CVAT ◀──────────────────┘
M1, M2, M3 ── 6 ZIP lần 2 (exports/after) ───▶ M5: normalize + check → reports/after
M4 ────────── 2 ZIP -r2 (exports/overlap) ───▶ M5: compare --intersect → qc/agreement.json → phân xử → qc
```

## 4. Setup chung (cả 5 người, trước buổi thực hành)

**Xong khi:** `preflight` báo `0 FAIL`; M1–M4 thấy thêm `[PASS] CVAT auth`.

1. Cài Git, Python ≥ 3.10, Docker Desktop (Windows dùng WSL 2), FFmpeg. Kiểm tra `git --version`,
   `docker compose version`, `ffmpeg -version`, `ffprobe -version`.
2. Clone fork của nhóm và cấu hình Git bằng email `noreply` trong GitHub **Settings → Emails**:

   ```sh
   git clone https://github.com/<TAI_KHOAN>/<TEN_REPO>.git
   cd <TEN_REPO>
   git config user.name "TEN_HIEN_THI"
   git config user.email "EMAIL_NOREPLY_GITHUB"
   ```

3. Tạo môi trường Python và `.env` (PowerShell, ở gốc repo):

   ```powershell
   py -3.12 -m venv .venv
   $env:Path = "$((Resolve-Path '.venv\Scripts').Path);$env:Path"
   $env:PYTHONUTF8 = '1'
   python -m pip install -r requirements.txt
   if (-not (Test-Path -LiteralPath '.env')) { Copy-Item -LiteralPath '.env.example' -Destination '.env' }
   ```

   Mỗi lần mở cửa sổ PowerShell mới, chạy lại hai dòng `$env:`. `PYTHONUTF8=1` tránh lỗi đọc file tiếng Việt trên
   Windows. macOS/Linux: `python3 -m venv .venv && source .venv/bin/activate`.
4. Đặt `day21-g01-package.zip` ở gốc repo rồi giải nén một lần:
   `Expand-Archive -LiteralPath 'day21-g01-package.zip' -DestinationPath '.'`. Kiểm tra có `data/manifests/clips.csv`.
5. **M1–M4:** chạy CVAT, mở `http://localhost:8080`, đăng nhập, vào **Settings → Security** tạo Personal Access Token
   có quyền ghi, dán vào dòng `CVAT_TOKEN=` trong `.env`. Không gửi token cho ai.
6. Kiểm tra:

   ```sh
   python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
   python -m dms_lab preflight --config config/lab.yaml --cvat on     # M5 dùng --cvat off
   ```

Nếu container CVAT đang chạy mà `localhost:8080` không mở: chạy `docker ps -a`, nếu `traefik` đã dừng thì
`docker start traefik cvat_vector`.

## 5. Hướng dẫn từng vai

### 5.1 M1, M2, M3 — Annotator A / B / C

Thay `cN` bằng clip của bạn: M1 = `c1`, M2 = `c2`, M3 = `c3`.

**Bước 1 · Tạo task**
- *Điều kiện:* đã xong mục 4.

```sh
python -m dms_lab create-tasks --clips cN            # dry-run: đọc danh sách, phải có đúng 2 task
python -m dms_lab create-tasks --clips cN --apply    # tạo day21-g01-state-g01-cN + day21-g01-landmark-g01-cN
```

- *Xong khi:* CVAT có 2 task trên; `data/manifests/tasks.json` có ID task. Gặp HTTP 429 hoặc timeout: đợi CVAT xử lý
  video xong rồi chạy lại.

**Bước 2 · Tự luyện E1–E4** (`STUDENT_LAB.md` mục 5.1, khoảng 15 phút)
- Vẽ một cụm skeleton đúng thứ tự ID, gộp face box + 7 cụm vào một group, đặt một điểm `outside` và một điểm
  `occluded` kèm `visibility_reason`, tạo keyframe và đặt event `true`/`false` đúng `end+1`.
- Nếu cố ý gieo lỗi để thử (E6), xoá lỗi đó trước khi gán thật.

**Bước 3 · Gán video (task `state`)**
- *Điều kiện:* đã đọc guideline mục 4.1–4.2.
- Một rectangle **track** duy nhất quanh mặt tài xế từ frame đầu tới frame cuối; `role=driver`, `driver_id=drv-g01`.
- Đặt `eye_left`, `eye_right`, `eye`, `mouth`, `head`, `gaze` trên keyframe. Trái/phải **theo ảnh**.
  `eye` tổng hợp theo bảng mục 4.1 (một mắt closed + một mắt open/half → `unknown` + `review_reason=asymmetric`).
- Mặc định `unknown` không có nghĩa là false. Có trường `unknown`/`occluded` → điền `review_reason` và bật `can_review`.
- Mặt ra khỏi khung → đặt track `outside`.
- Event: `eyes_closed` ≥ 16 frame, `yawn` ≥ 30 frame, `phone` ≥ 30 frame liên tục. Đặt `true` ở frame bắt đầu,
  `false` ở frame end+1. Ngắn hơn ngưỡng → state vẫn ghi, event = `false`. Không quan sát được → event = `unknown`.
  Chạm biên clip mà ngắn hơn ngưỡng → vẫn `true` + `review_reason=partial_event`.

**Bước 4 · Gán 4 ảnh (task `landmark`)**
- *Điều kiện:* đã đọc guideline mục 4.3–4.4.
- Mỗi ảnh: một box `face` (`role=driver`, `face_uid` theo mục 1) + 7 skeleton, **tất cả cùng một group**.
- Đủ 50 điểm, đúng ID. Không xoá điểm, không đặt (0,0): điểm không thấy → `outside` + `visibility_reason`;
  bị che nhưng ước lượng được → `occluded` ở vị trí ước lượng.
- Ảnh thật `cNr`: chỉ gán mặt có tâm gần toạ độ trong `data/README_day21-g01.md`. **Không tra nhãn gốc LaPa.**

**Bước 5 · Export lần 1 và tự kiểm**
- *Điều kiện:* đã Save cả hai task.

```sh
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before   # NOTE "not in these exports" là bình thường ở bước này
python -m dms_lab check --input work/before --out reports/before
```

- Mở `reports/before/report.html`, tự sửa lỗi rõ ràng của mình (nếu sửa thì Save, xoá `exports/before` rồi export lại).
- Mở `annotations.xml` trong từng ZIP, **xoá email và tên thật trong `<owner>` / `<assignee>`**; giữ tên task, frame và nhãn.
- *Xong khi:* gửi **2 ZIP** (`day21-g01-state-g01-cN.zip`, `day21-g01-landmark-g01-cN.zip`) cho M5, không đổi tên file.

**Bước 6 · Sửa lỗi và export lần 2**
- *Điều kiện:* M5 đã gửi danh sách flag của clip bạn (clip_id + frame, hoặc tên ảnh + điểm) kèm quyết định
  `confirmed`.
- Sửa trên CVAT, Save. Chỉ sửa flag được xác nhận; flag `false_positive` giữ nguyên.

```sh
python -m dms_lab export --out exports/after      # thư mục MỚI, không ghi đè exports/before
```

- Làm sạch `<owner>` / `<assignee>` như bước 5.
- *Xong khi:* gửi 2 ZIP mới cho M5. Kể cả clip không có lỗi cũng phải export lại vào `exports/after`.

**Việc thêm**
- **M1:** sau khi M5 phân xử bất đồng c1, nếu kết luận nhãn của M1 sai thì sửa và gửi lại 2 ZIP `exports/after`.
- **M2:** viết `submission/report.md` (mục 5.3).
- **M3:** viết `submission/README.md` và gắn tag nộp bài (mục 5.3).

### 5.2 M4 — Annotator độc lập

**Bước 1 · Tạo task bản `-r2`**
- *Điều kiện:* đã xong mục 4.

```sh
python -m dms_lab create-tasks --clips c1 --replica 2            # dry-run
python -m dms_lab create-tasks --clips c1 --replica 2 --apply    # tạo ...-c1-r2 (video c1 + 3 ảnh tổng hợp)
```

**Bước 2 · Gán độc lập**
- *Điều kiện:* **chưa xem** bất kỳ nhãn nào của M1 cho c1.
- Gán giống hệt guideline như mục 5.1 bước 3–4 (`driver_id=drv-g01`, `face_uid=g01-c1-drv`). Không có ảnh thật.
- Câu hỏi về guideline hỏi M5, không hỏi M1.

**Bước 3 · Export và gửi**
- *Điều kiện:* đã Save hai task `-r2`.

```sh
python -m dms_lab export --replica 2 --out exports/overlap
```

- Làm sạch `<owner>` / `<assignee>`, gửi **2 ZIP** đuôi `-r2` cho M5.
- Sau khi gửi xong mới được xem và thảo luận bài của M1.

**Bonus (tuỳ chọn, tối đa 2 hướng, xem `STUDENT_LAB.md` mục 8)**
- Checker chỉ đọc theo `dms_lab/student_extensions/protocol.py`, rule ID tiền tố `X_`, chạy bằng
  `python -m dms_lab.student_extensions.run --module <module> --input work/after --out reports/x`.
- Cần: tài liệu kỹ thuật đã đọc, test ca hợp lệ + ca lỗi, số liệu precision/recall hoặc thời gian, phân tích FP/FN.
  Đặt vào `submission/bonus/`.

### 5.3 M5 — Reviewer / Data engineer / QC

**Bước 0 · Chuẩn bị (trong lúc nhóm gán)**
- Giải nén gói đề trên máy mình (bắt buộc để `normalize` bản gộp).
- Luyện đọc flag:

```sh
python -m dms_lab normalize --input fixtures/public/corrupt --manifest fixtures/public/manifest --out work/fx_corrupt
python -m dms_lab check --input work/fx_corrupt --out reports/fx_corrupt
python -m dms_lab qc --form-template qc/qc_form.csv
```

- Tạo thư mục `exports/before`, `exports/after`, `exports/overlap`, `qc/`.

**Bước 1 · Gộp và kiểm lần 1**
- *Điều kiện:* đã nhận đủ **6 ZIP** từ M1–M3, tên đúng theo task, đã làm sạch `<owner>`/`<assignee>`.

```sh
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
```

- *Xong khi:* không còn NOTE "not in these exports"; `reports/before/` có `issues.csv`, `summary.json`, `report.html`.
  `check` trả exit 0 (không blocker) hoặc 2 (có blocker, vẫn ghi report). Exit 1 = lỗi chạy, phải xử lý.

**Bước 2 · Review flag**
- *Điều kiện:* có `reports/before/issues.csv`.

```powershell
New-Item -ItemType Directory -Force -Path 'qc' | Out-Null
Copy-Item -LiteralPath 'reports/before/issues.csv' -Destination 'qc/review_log.csv'
```

- Với từng flag: xem bằng chứng trên CVAT (link trong report chỉ đúng với task trên máy M5; clip khác thì nhờ chủ clip
  mở theo `clip_id` + frame hoặc tên ảnh, có thể chia sẻ màn hình).
- Điền cột `status` (`confirmed` / `fixed` / `false_positive` / `unresolved`), `decision` (quyết định ngắn),
  `evidence_ref` (job/frame, điểm, lý do), `reviewer` (M5). Dòng thiếu `decision` hoặc `evidence_ref` không được tính.
- **Ghi quyết định trước khi ai sửa nhãn.** Gửi danh sách flag `confirmed` cho chủ clip. Sau khi họ sửa, đổi
  `confirmed` → `fixed`.
- *Xong khi:* ít nhất 3 dòng (nên ≥ 3 luật khác nhau) đủ `status`, `decision`, `evidence_ref`.

**Bước 3 · Kiểm lần 2**
- *Điều kiện:* nhận đủ **6 ZIP mới** từ M1–M3 trong `exports/after/`.

```sh
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
```

- *Xong khi:* flag `confirmed` lần 1 đã biến mất, không sinh flag mới do sửa sai.

**Bước 4 · Đo đồng thuận và phân xử c1**
- *Điều kiện:* có `work/after` và 2 ZIP `-r2` của M4 trong `exports/overlap/`.

```sh
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
```

- Với mỗi điểm bất đồng giữa M1 và M4: xem bằng chứng, quyết định nhãn đúng theo guideline, ghi lý do (dùng cho
  report). Nếu nhãn của M1 sai → M1 sửa, gửi lại ZIP → chạy lại bước 3 và 4.
- *Xong khi:* `qc/agreement.json` chỉ chứa c1 và 3 ảnh chung; bất đồng đã được phân xử.

**Bước 5 · Quyết định QC**
- *Điều kiện:* xong bước 2–4.
- Tính tỉ lệ lỗi **đã xác nhận** theo từng tầng, mẫu số riêng (không cộng mẫu số). `sample_n` lấy từ số đơn vị đã kiểm
  (xem `units_checked` trong `summary.json`): frame state, điểm landmark (12 ảnh × 50 = 600), số event.
  Ghi `qc/qc_input_before.yaml` (số liệu lần 1) và `qc/qc_input_after.yaml` (sau khi sửa):

```yaml
layers:
  - {name: A_state_frames, sample_n: <số frame>, confirmed_errors: <số lỗi>}
  - {name: A_landmark_points, sample_n: 600, confirmed_errors: <số lỗi>}
  - {name: B_events, sample_n: <số event>, confirmed_errors: <số lỗi>, critical_unresolved: 0}
permission_ok: true
reference_ok: true        # đã phân xử bất đồng giữa M1 và M4
review_complete: true
```

```sh
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

- Điền `qc/qc_form.csv`: `result` (`pass` / `fail` / `n/a`), `issue_id` nếu có, `evidence`, `reviewer`, `reviewed_at`.
  Ảnh thật (`cNr`) chỉ có mục A6–A8.
- Quy tắc: **Hold** nếu thiếu quyền/reference/guideline hoặc còn lỗi nghiêm trọng chưa phân xử; **Rework toàn lô** nếu
  có lỗi hệ thống hoặc tầng nào > 10 %; **Rework một phần** nếu > 5 % đến 10 %; **Release** nếu mọi tầng ≤ 5 % và đã
  review xong.
- *Xong khi:* có `qc_summary.json` với quyết định trước/sau; gửi số liệu và quyết định cho M2 viết report.

**Bước 6 · Gom bài nộp**
- *Điều kiện:* xong bước 5.

```powershell
New-Item -ItemType Directory -Force -Path 'submission/manifest','submission/exports','submission/normalized','submission/qc' | Out-Null
Copy-Item -LiteralPath 'data/manifests/clips.csv','data/manifests/frame_map.csv' -Destination 'submission/manifest'
Copy-Item -LiteralPath 'exports/before','exports/after','exports/overlap' -Destination 'submission/exports' -Recurse -Force
Copy-Item -Path 'work/after/*' -Destination 'submission/normalized' -Force
Copy-Item -LiteralPath 'reports/before','reports/after' -Destination 'submission/qc' -Recurse -Force
Copy-Item -LiteralPath 'qc/review_log.csv','qc/agreement.json','qc/qc_form.csv','qc/qc_summary.json' -Destination 'submission/qc'
git add -- submission
git diff --cached --name-only      # chỉ có file nhãn/báo cáo, không có ảnh, video, .env
git commit -m "Day 21 submission: exports, normalized, QC"
git push
```

### 5.4 Báo cáo và nộp bài (M2, M3)

**M2 · `submission/report.md`** (1–2 trang)
- *Điều kiện:* M5 đã gửi số liệu trước/sau và kết quả phân xử.
- Ghi: ca khó (theo từng clip và ảnh thật), số liệu trước/sau theo tầng, cách phân xử bất đồng c1, quyết định QC
  và lý do, hạn chế (dữ liệu tổng hợp, mẫu nhỏ, checker chỉ báo flag không đo accuracy).

**M3 · `submission/README.md`**
- *Điều kiện:* có thể viết song song; cập nhật lệnh theo những gì M5 thực sự đã chạy.
- Ghi: các lệnh `python -m dms_lab` đã dùng để chạy lại kết quả; phiên bản (ví dụ `CVAT 2.xx, dms_lab 1.1.0,
  guideline dms-lab-v1.1`); bảng đóng góp dùng mã M1–M5:

| Thành viên | Đóng góp |
|---|---|
| M1 | Gán c1 + ảnh thật c1r, sửa flag c1 |
| M2 | Gán c2 + ảnh thật c2r, sửa flag c2, viết report.md |
| M3 | Gán c3 + ảnh thật c3r, sửa flag c3, viết README.md, gắn tag |
| M4 | Gán độc lập c1 (-r2), bonus (nếu có) |
| M5 | Gom ZIP, normalize/check, review flag, đo đồng thuận, phân xử c1, quyết định QC, gom submission |

**M3 · Gắn tag** (sau khi M2, M3, M5 đã push xong)

```sh
git pull
git tag day21-submission
git push origin day21-submission
```

- Mở fork trên GitHub, kiểm tra tag trỏ đúng commit cuối. Nộp lại trước hạn: push commit mới rồi
  `git tag -f day21-submission` và `git push --force origin day21-submission`.
- Nhóm trưởng nộp link fork public lên LMS mục Day 21.

## 6. Checklist trước khi gắn tag

- [ ] `submission/exports/before/` và `after/` mỗi thư mục có đúng 6 ZIP (3 state + 3 landmark), tên theo task
- [ ] `submission/exports/overlap/` có 2 ZIP đuôi `-r2`
- [ ] Mọi ZIP không còn email / tên thật trong `<owner>` / `<assignee>`
- [ ] `submission/normalized/` là đầu ra `normalize` chạy từ `exports/after/`
- [ ] `submission/qc/before/` và `qc/after/` có `issues.csv`, `summary.json`, `report.html`
- [ ] `qc/review_log.csv` có ≥ 3 flag đủ `status`, `decision`, `evidence_ref`
- [ ] Có `qc/agreement.json`, `qc/qc_form.csv`, `qc/qc_summary.json`
- [ ] Có `report.md` và `README.md` (lệnh chạy lại, phiên bản, bảng đóng góp ≥ 3 thành viên)
- [ ] Không có ảnh, video, `.env`, gói đề, tên thật hay MSSV trong repo
- [ ] Tag `day21-submission` trên fork trỏ đúng commit cuối

## 7. Lỗi thường gặp

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| `MISSING_POINT_ID` | Xoá điểm không thấy | Thêm lại điểm, đặt `outside` + `visibility_reason` |
| `EVENT_DURATION` | Event ngắn hơn ngưỡng (ví dụ 15 frame cho `eyes_closed`) | Đếm lại inclusive: n = end − start + 1; `false` ở end+1 |
| `EVENT_STATE_CONFLICT` | Event kết thúc sớm hơn đoạn state | Kéo biên event theo bằng chứng state |
| `EYE_AGGREGATE_MISMATCH` | Một mắt closed, mắt kia open nhưng `eye=closed` | `eye=unknown` + `review_reason=asymmetric` |
| `UNKNOWN_NO_REASON` | Có trường `unknown` nhưng `review_reason=none` | Điền lý do phù hợp |
| `OUTSIDE_REASON`, `VISIBILITY_MIN` | Cụm có điểm outside mà không có `visibility_reason` | Điền lý do (mask, sunglasses, hand, …) |
| `BAD_GROUP` | Face box và 7 cụm không cùng group | Chọn tất cả → Group |
| NOTE "not in these exports" khi gộp | Thiếu ZIP của ai đó | Đếm đủ 6 ZIP, đúng tên |
| `localhost:8080` không mở | Container `traefik` đã dừng | `docker start traefik cvat_vector` |
| Lỗi `UnicodeDecodeError` trên Windows | Python đọc file bằng cp1252 | `$env:PYTHONUTF8 = '1'` |
