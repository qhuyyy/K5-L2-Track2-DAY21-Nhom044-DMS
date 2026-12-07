# Báo cáo Day 21 · DMS — gói `day21-g01`

Nhóm 044, driver `drv-g01`, guideline `dms-lab-v1.1`. Thành viên ghi bằng mã M1–M5 (xem `README.md`).

## 1. Dữ liệu và phạm vi

| Clip | Nội dung | Modality | Người gán |
|---|---|---|---|
| g01-c1 + c1r | video 480 frame (fatigue) + 3 ảnh tổng hợp + 1 ảnh LaPa (pose) | synthetic_rgb / rgb | M1; M4 gán độc lập c1 (`-r2`) |
| g01-c2 + c2r | video 480 frame (distraction) + 3 ảnh + 1 ảnh LaPa (occlusion, kính râm) | simulated_gray / rgb | M2 |
| g01-c3 + c3r | video 480 frame (occlusion) + 3 ảnh + 1 ảnh LaPa (expression) | synthetic_rgb / rgb | M3 |

Mẫu kiểm: 1440 frame state, 600 điểm landmark (12 face × 50 điểm), 5 event (lượt 1) / 4 event (sau sửa).
Mẫu số giữ riêng theo tầng, không cộng dồn.

## 2. Ca khó và cách xử lý

| Ca | Vị trí | Cách gán theo guideline |
|---|---|---|
| Nhắm mắt chạm cuối clip | c1 468–479 (12 frame) | `eyes_closed_event=true` + `review_reason=partial_event`; event `partial_end=1`, trạng thái pending. `check` gắn `EVENT_DURATION` (< 16 frame) → **false_positive**: event bị cắt ở biên, không phải event ngắn. |
| Hai mắt khác nhau | c1 140–147 | một mắt closed, một mắt open → `eye=unknown` + `asymmetric` (8 frame). |
| Ngáp 29 frame | c1 | `mouth=yawn` 29 frame < 30 → không tạo `yawn_event`. |
| Nhìn điện thoại 29 frame | c2 267–295 | `gaze=phone` 29 frame < 30 → `phone_event=false`. |
| Nhắm mắt 15 frame / ngáp 30 frame | c3 | 15 < 16 → không event; ngáp 282–311 đúng 30 frame → `yawn_event` true từ 282, false từ 312 (end+1). |
| Tay che mặt | c3 164–177 và các đoạn che khác | `eye`/`mouth=occluded`, `gaze=unknown`, event `unknown` trong đoạn che, `review_reason=occlusion` (107 frame) hoặc `blur` (9 frame); không đoán trạng thái dưới vùng che. |
| Mặt quay nghiêng | c1r | lông mày + mắt phải `occluded`, `visibility_reason=pose`. |
| Kính râm | c2r | mắt + lông mày `occluded`, `visibility_reason=sunglasses`; điểm chấm theo vị trí ước lượng. |

## 3. Số liệu trước / sau

`check` (`qc/before`, `qc/after`): lượt 1 có 15 flag (6 error, 9 review, 0 blocker); sau sửa còn 8 flag review, 0 error.
Cả 15 flag lượt 1 đều được review trong `qc/review_log.csv`: **7 fixed** (lỗi thật, đã sửa trên CVAT) và **8 false_positive**.

| Tầng | Lỗi đã xác nhận — before | After |
|---|---|---|
| A_state_frames | 11 / 1440 = 0,8 % (c2 frame 20–30 `phone_event=true` khi `gaze=road`) | 0 / 1440 |
| A_landmark_points | 205 / 600 = 34,2 %, **systemic** | 0 / 600 |
| B_events | 1 / 5 = 20 % (event `phone` thừa ở c2 20–30, 11 frame) | 0 / 4 |
| **Quyết định (`qc/qc_summary.json`)** | **Rework (batch)** | **Release** |

Cách đếm tầng landmark lượt 1:
- c1r: 5 điểm `longmaytrai` (0–4) gán `occluded` với `reason=none` trong khi mắt cùng phía `visible` → M1 sửa thành `visible`.
- c2 (3 ảnh) và c2r: face box và 7 cụm không cùng group, `face_uid` trống, nên cả 50 điểm của mỗi face không gắn được với
  tài xế. Nhóm tính 4 × 50 = 200 điểm lỗi.
- Cùng một lỗi lặp lại trên mọi ảnh của một annotator nên đánh dấu `systemic`.
- Đây là cách đếm chặt. Nếu chỉ tính lỗi vị trí/visibility (5 điểm, 0,8 %), lượt 1 vẫn là Rework (batch) vì B_events = 20 % > 10 %.

Sau sửa:
- M2 xoá event phone sai, Group lại 4 face, điền `face_uid=g01-c2-drv` cho 3 ảnh c2.
- M1 sửa `longmaytrai` ở c1r.
- `check` lượt sau không còn error. 8 flag review còn lại đều đã kết luận false_positive.

## 4. Độc lập và phân xử

M4 gán độc lập clip c1 (task `-r2`, video + 3 ảnh tổng hợp). M1 và M4 không xem bài của nhau trước khi cả hai export.
`compare --ref after --pred overlap --intersect` (`qc/agreement.json`):

- state: 480 frame, `frame_error_rate = 0.0`; mọi trường agreement 1.0; Cohen's kappa 1.0 với eye và mouth (head, gaze
  chỉ có một lớp `front`/`road` nên kappa không xác định);
- event: TP=2, FP=0, FN=0, F1 = 1.0 trên 2 event confirmed. Event partial 468–479 (pending) không tính vào F1, nhưng
  cả hai người gán trùng khớp;
- landmark: 0 lỗi trên 150 điểm, NME = 0,0039.

Không có bất đồng nên không phải phân xử theo từng frame. Với flag của c1 (event chạm cuối clip), reviewer M5 kết luận
false_positive dựa trên guideline (`partial_event`) và việc hai người gán độc lập cho cùng kết quả.

**Vì sao đồng thuận tuyệt đối.** M1 và M4 từng làm các task gán nhãn tương tự trước buổi lab. Hai người áp dụng cùng một
cách hiểu guideline: ngưỡng 16/30 frame, true ở start và false ở end+1, `unknown` + `asymmetric`, `partial_event` ở biên clip.
Clip c1 lại là video tổng hợp, ranh giới trạng thái rõ, không có che khuất. Vì vậy kết quả trùng khớp là hợp lý.

Tuy vậy, đây là **mức đồng thuận giữa hai người gán, không phải độ chính xác** so với gold. Khi hai người cùng hiểu sai một
quy tắc, `compare` không phát hiện được.

## 5. Hạn chế

- Overlap chỉ có ở c1 (480 frame, 2 event, 150 điểm). Clip có che khuất (c3), ảnh xám mô phỏng (c2) và ảnh LaPa không có
  người gán thứ hai, nên chưa đo được đồng thuận ở các ca khó nhất.
- Số event nhỏ (4–5): mỗi event lệch làm tỉ lệ thay đổi 20–25 điểm phần trăm. Tỉ lệ tầng B không ổn định thống kê.
- Dữ liệu chủ yếu là video tổng hợp (synthetic_rgb, simulated_gray): ranh giới trạng thái rõ hơn dữ liệu thật. Kết quả
  không đại diện cho xe thật hoặc camera IR. Quyết định Release chỉ áp dụng cho mẫu đã kiểm, không phải tuyên bố sản phẩm.
- Ảnh LaPa có kính râm/quay nghiêng: điểm `occluded` là vị trí ước lượng, sai số vị trí không đo được khi không có gold.
- Cách đếm lỗi group theo 50 điểm/face là lựa chọn của nhóm, chặt hơn so với chỉ đếm điểm sai vị trí.
- `face_uid` của c2r vẫn trống sau sửa. `check` không gắn flag, role đã là `driver`, nhưng nên điền `g01-c2r-drv` cho đồng nhất.
- Export lượt 1 của M1 và M3 ban đầu ở mức job (không có tên task), bị `normalize` chặn với `BAD_FRAME_MAP`. Hai người
  export lại ở mức task; nhãn c3 trùng khớp 100 % với bản job, nên dùng làm lượt 1 không làm sai số liệu.
