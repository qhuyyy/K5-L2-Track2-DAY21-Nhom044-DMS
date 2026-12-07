# Day 21 · DMS — bài nộp nhóm 044 (gói `day21-g01`)

Phiên bản: **CVAT 2.75.1** (docker local), **dms_lab 1.1.0**, **guideline dms-lab-v1.1**, Python 3.12.
Báo cáo ca khó, số liệu và hạn chế: [`report.md`](report.md).

## Kết quả

| Lượt | Flag `check` | State | Landmark | Event | Quyết định |
|---|---|---|---|---|---|
| before | 15 (6 error, 9 review, 0 blocker) | 11/1440 | 205/600 (systemic) | 1/5 | Rework (batch) |
| after | 8 (0 error, 8 review) | 0/1440 | 0/600 | 0/4 | Release |

Đồng thuận M1–M4 trên c1 (`qc/agreement.json`): frame_error_rate 0.0, event F1 1.0, landmark 0/150 lỗi, NME 0.0039.

## Cấu trúc

| Thư mục / tệp | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` của gói nhóm |
| `exports/before/`, `exports/after/` | 6 ZIP annotations-only mỗi lượt (3 state + 3 landmark), `<owner>`/`<assignee>` đã bỏ tên/email |
| `exports/overlap/` | 2 ZIP `-r2` của c1 (gán độc lập) |
| `normalized/` | đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` |
| `qc/review_log.csv` | 15 flag đã review: 7 fixed, 8 false_positive, kèm decision và evidence_ref |
| `qc/agreement.json`, `qc/qc_form.csv`, `qc/qc_summary.json` | đồng thuận, phiếu QC (54 dòng), quyết định trước/sau |

## Lệnh chạy lại

Chạy từ gốc repo, sau khi đặt các ZIP vào `exports/before`, `exports/after`, `exports/overlap`.
Trên Windows đặt `$env:PYTHONUTF8='1'` trước khi chạy.

```bash
python -m dms_lab preflight --cvat off

# Mỗi annotator trên máy mình (CVAT local): tạo task rồi export annotations-only ở mức task
python -m dms_lab create-tasks --clips c1 --apply                # M1 (M2: c2, M3: c3)
python -m dms_lab create-tasks --clips c1 --replica 2 --apply    # M4, task -r2
python -m dms_lab export --out exports/before                    # lượt 1; sau khi sửa: --out exports/after
python -m dms_lab export --replica 2 --out exports/overlap       # M4

# Data engineer (M5)
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

Số lỗi đã xác nhận đưa vào `qc_input_*.yaml`:
- before: `A_state_frames` 1440/11, `A_landmark_points` 600/205 (systemic), `B_events` 5/1;
- after: tất cả 0, mẫu số 1440 / 600 / 4.

## Đóng góp

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| M1 | Annotator A | Gán c1 (video + 3 ảnh) và ảnh thật c1r; sửa `longmaytrai` c1r (occluded → visible); export lại ở mức task. |
| M2 | Annotator B | Gán c2 và c2r; xoá event `phone` sai (20–30), Group face box + 7 cụm, điền `face_uid`; viết `report.md`. |
| M3 | Annotator C | Gán c3 và c3r (ca che khuất, ngáp đúng ngưỡng 30 frame); export lại ở mức task; viết `README.md`, gắn tag nộp bài. |
| M4 | Annotator độc lập | Gán độc lập c1 (task `-r2`), export overlap để đo đồng thuận. |
| M5 | Reviewer / Data engineer / QC | Kiểm và làm sạch ZIP, `normalize`/`check` hai lượt, review 15 flag, `compare`, phân xử, tính số liệu QC, phiếu QC, gom `submission/`. |
