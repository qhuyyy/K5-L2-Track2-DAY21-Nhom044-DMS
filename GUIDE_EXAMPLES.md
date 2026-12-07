# Guideline và công việc từng người, giải thích bằng ví dụ

Đọc kèm [TEAM_PLAN.md](TEAM_PLAN.md) (ai làm gì, khi nào) và [STUDENT_LAB.md](STUDENT_LAB.md) mục 4 (guideline gốc).
Mọi ví dụ đầu ra dưới đây lấy từ **fixture `fixtures/public`** (clip `fx01`, 120 frame) và **demo offline**
(`examples/demo_offline/`). Đó là dữ liệu tổng hợp để minh hoạ định dạng, **không phải kết quả của nhóm**. Khi làm bài
thật, clip là `g01-c1`…`g01-c3`, mỗi clip 480 frame, `driver_id` là `drv-g01`.

---

## Phần A. Guideline qua ví dụ

### A1. Một clip được chấm như thế nào

Clip 16 s × 30 fps = **480 frame** (frame 0 → 479). Sau khi export, `normalize` biến nhãn thành **một dòng cho mỗi
frame** trong `states.csv`. Đây là dòng thật của frame 0 trong fixture:

```csv
clip_id,driver_id,task_frame,source_frame,pts_ms,end_pts_ms,visible_track,obs,explicit,eye_left,eye_right,eye,mouth,head,gaze,review_reason,can_review,yawn_event,eyes_closed_event,phone_event
fx01,drv-x,0,0,0.000,33.333,1,observed,1,open,open,open,closed,front,road,none,false,false,false,false
```

Đọc dòng này: tài xế đang thấy được (`visible_track=1`), hai mắt mở, miệng ngậm, đầu nhìn thẳng, mắt nhìn đường,
không có sự kiện nào. `explicit=1` nghĩa là frame này là **keyframe** (người gán đặt giá trị ở đây); `explicit=0` là
giá trị CVAT tự kéo từ keyframe trước.

Gold của giảng viên cũng có dạng 480 dòng như vậy. Điểm "state đúng" là số frame khớp gold.

### A2. Keyframe: gán ít, đúng chỗ

Bạn **không** gán từng frame. Bạn chỉ đặt giá trị ở frame nơi có thay đổi; CVAT giữ giá trị đó cho tới keyframe sau.

Ví dụ: tài xế mở mắt từ đầu, nhắm mắt từ frame 30 đến 49, mở lại từ 50.

```text
frame:      0 ............ 29 | 30 ........... 49 | 50 ............ 119
eye_left:   open                | closed             | open
eye_right:  open                | closed             | open
eye:        open                | closed             | open
eyes_closed_event: false        | true               | false
                                ^ keyframe 30        ^ keyframe 50
```

Trên CVAT chỉ cần 3 keyframe: frame 0 (giá trị ban đầu), frame 30 (đổi sang closed + event true), frame 50 (đổi lại
open + event false). Kết quả `states.csv` frame 29–31 (dòng thật từ fixture):

```csv
fx01,drv-x,29,29,...,observed,0,open,open,open,closed,front,road,none,false,false,false,false
fx01,drv-x,30,30,...,observed,1,closed,closed,closed,closed,front,road,none,false,false,true,false
fx01,drv-x,31,31,...,observed,0,closed,closed,closed,closed,front,road,none,false,false,true,false
```

Hệ quả quan trọng: **đặt sai một keyframe là sai cả đoạn phía sau**, cho tới keyframe kế tiếp. Ví dụ quên đặt
keyframe ở frame 50 thì mắt bị tính "closed" tới hết clip.

### A3. Sự kiện (event): đếm frame cho đúng

Event được sinh từ cột `*_event` theo đoạn liên tục `true`. Kết quả ghi vào `events.csv`. Dòng thật từ fixture với
đoạn nhắm mắt 30–49:

```csv
clip_id,driver_id,event,start,end,start_pts_ms,end_pts_ms,duration_s,n_frames,partial_start,partial_end,status,...
fx01,drv-x,eyes_closed,30,49,1000.000,1666.667,0.666667,20,0,0,confirmed,...
```

`n_frames = end − start + 1 = 49 − 30 + 1 = 20` ≥ 16 nên `status=confirmed`.

Ngưỡng: `eyes_closed` **≥ 16 frame**, `yawn` **≥ 30 frame**, `phone` **≥ 30 frame**.

| Tình huống trên video | State | Event đặt trên CVAT | Kết quả |
|---|---|---|---|
| Chớp mắt frame 100–103 (4 frame) | `eye=closed` ở 100–103 | `eyes_closed_event=false` (không bật) | Đúng: chớp mắt không phải event |
| Nhắm mắt 30–44 (15 frame) | `closed` 30–44 | Nếu đặt `true` ở 30, `false` ở 45 → **sai** | `EVENT_DURATION`: 15 < 16. Phải để `false` |
| Nhắm mắt 30–49 (20 frame) | `closed` 30–49 | `true` ở **30**, `false` ở **50** | `confirmed`, n = 20 |
| Nhắm mắt 30–49 nhưng event `true` 30, `false` 45 | `closed` 30–49 | Event dừng sớm 5 frame | `EVENT_DURATION` 30–44 + `EVENT_STATE_CONFLICT` 45–49 (lỗi C1 trong fixture) |
| Ngáp: miệng há to frame 200–260 (61 frame) | `mouth=yawn` 200–260 | `yawn_event=true` ở 200, `false` ở 261 | `confirmed` |
| Nói chuyện: miệng mở–đóng liên tục | `mouth=talk` | `yawn_event=false` | Không phải ngáp |
| Nhìn điện thoại rõ ràng 300–340 (41 frame) | `gaze=phone` | `phone_event=true` ở 300, `false` ở 341 | `confirmed` |
| Cúi nhìn đùi, không thấy điện thoại | `gaze=other` | `phone_event=false` | `phone` chỉ khi **thấy rõ** |
| Đeo khẩu trang kín frame 95–119, không biết có ngáp không | `mouth=occluded`, `review_reason=occlusion` | `yawn_event=unknown` | Đúng (fixture ghi vào `unknown.csv`) |
| Nhắm mắt từ 470 tới hết clip (479), 10 frame | `closed` 470–479 | `true` ở 470 + `review_reason=partial_event` | `pending`, không tính là positive |

Quy tắc phụ:
- **Không nối event qua đoạn `unknown` hoặc `outside`.** Nhắm 30–40, mặt ra ngoài 41–45, nhắm tiếp 46–60 là hai đoạn
  riêng, mỗi đoạn tự xét ngưỡng.
- Event khác loại được chồng nhau (vừa ngáp vừa nhắm mắt). Cùng loại thì không.

### A4. `eye` tổng hợp từ hai mắt

`eye_left`/`eye_right` là trái/phải **theo ảnh** (mắt nằm bên trái màn hình là `eye_left`). Mức mở: mí che < 20 % là
`open`, 20 % đến < 80 % là `half`, ≥ 80 % là `closed`.

| `eye_left` | `eye_right` | `eye` đúng | `review_reason` |
|---|---|---|---|
| open | open | open | none |
| closed | closed | closed | none |
| half | open | half | none |
| half | half | half | none |
| closed | open | **unknown** | **asymmetric** |
| closed | half | **unknown** | **asymmetric** |
| occluded (tay che) | open | occluded | occlusion |
| unknown (mờ) | closed | unknown | blur |

Lỗi C2 trong fixture: frame 10–12 có `eye_left=closed`, `eye_right=open` nhưng `eye=closed` → flag
`EYE_AGGREGATE_MISMATCH`. Sửa thành `eye=unknown` + `review_reason=asymmetric` + bật `can_review`.

### A5. Mặt ra khỏi khung: `outside`

Khi tài xế quay đi hẳn hoặc ra khỏi khung, bấm **Outside** trên track (không xoá track, không vẽ box mới). Fixture có
mặt ra ngoài frame 80–89. Kết quả:

```csv
fx01,drv-x,79,79,...,1,observed,0,open,open,open,closed,front,road,none,false,false,false,false
fx01,drv-x,80,80,...,0,outside,1,unknown,unknown,unknown,unknown,unknown,unknown,none,false,unknown,unknown,unknown
...
fx01,drv-x,90,90,...,1,observed,1,open,open,open,closed,front,road,none,false,false,false,false
```

và `unknown.csv` ghi `fx01,drv-x,track,80,89,outside`. Ở frame 90 phải đặt lại đầy đủ giá trị (keyframe mới).

### A6. `unknown` luôn cần lý do

| Ghi | Checker nói gì |
|---|---|
| `gaze=unknown`, `review_reason=occlusion` (đang có vật che) | Không flag (ca C3: hợp lệ) |
| `gaze=unknown`, `review_reason=none` | `UNKNOWN_NO_REASON` (ca C4): reviewer xem lại, thường là quên lý do |

`review_reason` khác `none` thì bật `can_review`.

### A7. Landmark: 50 điểm trên một ảnh

Mỗi ảnh có **8 object cùng một group**: 1 box `face` + 7 skeleton. Thứ tự đặt điểm cố định:

```text
         0  1  2  3  4          5  6  7  8  9          lông mày: trái ngoài→trong, phải trong→ngoài
          longmaytrai              longmayphai
                        10
       15 16 17         11        23 24 25
    14          18      12     22          26       mắt: 14 góc ngoài trái, 18 góc trong trái,
       21 20 19         13        29 28 27              22 góc trong phải, 26 góc ngoài phải
        mattrai       songmui      matphai
                 31  32  33  34  35
             30     43  44  45      36             môi ngoài 30–41, môi trong 42–49
                 42              46
                    49  48  47
                 41  40  39  38  37
```

Ba trạng thái điểm, ví dụ ảnh tài xế đeo khẩu trang (ảnh `fx01_f00070.png` trong fixture):

| Cụm | Trạng thái | Lý do | Toạ độ trong `landmarks.csv` |
|---|---|---|---|
| Lông mày, mắt | `visible` | none | có x, y |
| Sống mũi (điểm 12, 13 dưới khẩu trang) | `occluded` | mask | có x, y **ước lượng** (vẫn suy ra được vị trí) |
| Môi ngoài, môi trong | `outside` | mask | **rỗng** (mất hoàn toàn căn cứ) |

Dòng thật:

```csv
clip_id,source_frame,face_uid,role,group_id,skeleton,point_id,x,y,visibility,visibility_reason,...
fx01,20,f1,driver,1,longmaytrai,0,246.5,211.9,visible,none,...
fx01,70,f1,driver,1,songmui,12,320.5,268.23,occluded,mask,...
fx01,70,f1,driver,1,moingoai,30,,,outside,mask,...
```

Các lỗi hay gặp:

| Làm sai | Flag |
|---|---|
| Xoá điểm 27 vì không thấy | `MISSING_POINT_ID` (ca C6). Phải giữ điểm, đặt `outside` + lý do |
| Điểm visible có toạ độ lỗi / (0,0) | `INVALID_COORD` (ca C5) |
| Cả cụm môi trong `outside` mà `visibility_reason=none` | `OUTSIDE_REASON` + `VISIBILITY_MIN` (ca C7) |
| Quên Group face box với các skeleton | `BAD_GROUP` |
| Không có box face `role=driver` | `MISSING_DRIVER` |
| Điểm visible nằm ngoài ảnh | `OUT_OF_FRAME_VISIBLE` |

Không phải lỗi: **mắt nhắm** (mi trên 15–17 trùng mi dưới 19–21) và **môi khép** (42–49 trùng nhau).

Dung sai chấm: `visible` ±5 px, `occluded` ±20 px; `outside` chỉ chấm trạng thái.

### A8. Ảnh thật LaPa

- Chỉ gán mặt có tâm gần toạ độ trong `data/README_day21-g01.md`: c1r (336, 348), c2r (262, 302), c3r (343, 394).
- `face_uid` có chữ `r`: `g01-c1r-drv`.
- Chỉ chấm vị trí, sai số cho phép 8 % khoảng cách điểm 14–26. Điểm `outside` bị tính **sai vị trí**, nên với mặt quay
  nghiêng, điểm bên má khuất ưu tiên `occluded` có ước lượng.
- Không tra nhãn gốc LaPa.

---

## Phần B. Từng người làm gì và đầu ra trông thế nào

### B1. M1, M2, M3 (Annotator A, B, C)

**Đầu vào:** gói g01, CVAT trên máy mình.

**Trên CVAT sau khi `create-tasks --clips cN --apply`:**

```text
Project day21-g01-state
  └─ Task day21-g01-state-g01-cN        (1 video, 480 frame)
Project day21-g01-landmark
  └─ Task day21-g01-landmark-g01-cN     (4 ảnh: g01-cN_f000xx.png ×3 + g01-cNr_lapa_....jpg)
```

**Việc cụ thể:**

| Task | Việc | Thời gian ước tính |
|---|---|---|
| state | 1 track rectangle; đặt keyframe khi mắt/miệng/đầu/hướng nhìn đổi; đặt event `true`/`false` theo bảng A3 | ~35 phút |
| landmark | 4 ảnh × (1 box face + 7 skeleton, 50 điểm, group) | ~25 phút |

**Tự kiểm sau khi export** (`export → normalize → check` trên máy mình). Kết quả màn hình tương tự:

```text
normalize: states=480 events=2 unknown=1 landmarks=200 faces=4 issues=0 -> work/before
NOTE: g01-c2, g01-c3 not in these exports          ← bình thường khi chỉ có phần của mình
check: 3 flags (blocker 0, error 2, review 1) -> reports/before
```

Kiểm nhanh con số: `states=480` (đủ frame), `landmarks=200` (4 ảnh × 50 điểm), `faces=4`. Thiếu là đã quên ảnh hoặc
xoá điểm.

**Đầu ra gửi M5 (mỗi lượt):** 2 file, không đổi tên:

```text
day21-g01-state-g01-cN.zip       (chứa annotations.xml, không có video)
day21-g01-landmark-g01-cN.zip    (chứa annotations.xml, không có ảnh)
```

**Lượt sửa:** M5 gửi danh sách lỗi dạng:

```text
EVENT_DURATION  g01-c1  frame 150–164  eyes_closed  → confirmed: đoạn nhắm thật kéo tới 170, sửa false ở 171
```

Bạn mở task, nhảy tới frame, sửa, Save, export vào `exports/after`, gửi lại 2 ZIP.

### B2. M4 (Annotator độc lập)

Giống B1 nhưng:
- Task tên `...-state-g01-c1-r2` và `...-landmark-g01-c1-r2`; task landmark chỉ có **3 ảnh tổng hợp** (không có ảnh thật).
- Tự kiểm: `landmarks=150` (3 × 50), `states=480`.
- Đầu ra: `day21-g01-state-g01-c1-r2.zip`, `day21-g01-landmark-g01-c1-r2.zip`, gửi một lần.
- Không xem bài M1 trước khi gửi. Bản của bạn dùng để đo **mức đồng thuận** giữa hai người, chứ không phải để chấm ai đúng.

### B3. M5 (Reviewer / Data engineer / QC)

#### Bước 1: gộp 6 ZIP, chạy check

```text
python qc/intake_zips.py --round before
[OK] day21-g01-state-g01-c1.zip -> exports\before\day21-g01-state-g01-c1.zip
     - annotations.xml: redacted 1 owner/assignee block(s)
...
before: 6/6 expected ZIPs -> READY

normalize: states=1440 events=… landmarks=600 faces=12 issues=0 -> work/before
check: N flags (blocker 0, error …, review …) -> reports/before
```

Con số cần thấy: `states=1440` (3 × 480), `landmarks=600` (12 × 50), `faces=12`, và **không còn NOTE "not in these
exports"**.

#### Bước 2: review, ghi `qc/review_log.csv`

Mỗi dòng trong `issues.csv` là một flag. Dòng thật từ fixture lỗi **trước khi review**:

| cột | giá trị |
|---|---|
| issue_id | EVENT_DURATION-3ccb9f3413 |
| rule_id / severity | EVENT_DURATION / error |
| clip_id, frame | fx01, 30–44 |
| field | eyes_closed |
| observed | 15 frames = 15/30s |
| expected | eyes_closed needs > 0.5 s (>=16 frames @30fps); shorter => false (or fix boundaries per evidence) |
| evidence_ref | events.csv eyes_closed 30..44 |
| review_url | http://localhost:8080/tasks/7/jobs/70?frame=30 |
| status / reviewer / decision | open / (trống) / (trống) |

**Sau khi review**, bạn điền 4 cột. Ví dụ ba dòng với ba kết luận khác nhau:

| issue_id | rule_id | status | reviewer | decision | evidence_ref |
|---|---|---|---|---|---|
| EVENT_DURATION-3ccb… | EVENT_DURATION | confirmed | M5 | Mắt nhắm thật tới frame 49; event dừng sớm. Kéo `false` sang frame 50 | CVAT c1 frame 30–50: mi che hết từ 30, mở lại ở 50 |
| UNKNOWN_NO_REASON-… | UNKNOWN_NO_REASON | confirmed | M5 | Thiếu lý do; tay che mắt → `review_reason=occlusion` | CVAT c1 frame 5–8: tay che |
| VISIBILITY_MIN-… | VISIBILITY_MIN | false_positive | M5 | Đeo khẩu trang, môi trong outside là đúng guideline; đã có `visibility_reason=mask` | ảnh g01-c3_f00170.png cụm moitrong |

Sau khi chủ clip sửa xong, đổi `confirmed` → `fixed`. Dòng thiếu `decision` hoặc `evidence_ref` không được tính.
Cần ít nhất 3 dòng; nên chọn ≥ 3 luật khác nhau.

#### Bước 3: so before/after

Ví dụ thật từ demo offline (`examples/demo_offline/comparison.md`):

```text
Flags before 4 → after 2 (resolved 2, new 0, remaining 2).

| change    | rule                 | sev    | frames   | decision         |
| resolved  | EVENT_DURATION       | error  | 150..164 | confirmed        |
| resolved  | EVENT_STATE_CONFLICT | error  | 165..240 | confirmed        |
| remaining | EVENT_DURATION       | review | 466..479 | accepted_pending |  ← chạm biên clip, partial_event
| remaining | VISIBILITY_MIN       | review | 455..455 | false_positive   |
```

"Remaining" không có nghĩa là chưa làm: flag đã xem và kết luận `false_positive` vẫn còn trong report after.

#### Bước 4: đồng thuận M1 ↔ M4 (`qc/agreement.json`)

Ví dụ thật (so fixture sạch với fixture lỗi, chỉ để xem định dạng):

```text
events:    TP=1 FP=0 FN=0 F1=1.0
landmarks: expected=100 errors=2
states:    frames=110 frame_error_rate=0.155
```

Trong file JSON, mỗi thuộc tính có `agreement`, `cohen_kappa` và `confusion`:

```json
"eye_left": {
  "n": 110,
  "agreement": 0.973,
  "cohen_kappa": 0.924,
  "confusion": {"closed->closed": 24, "open->closed": 3, "open->open": 83}
}
```

Đọc: hai người khớp 97,3 % frame về mắt trái. Có 3 frame M1 ghi `open` mà M4 ghi `closed`. Đó là chỗ bạn mở CVAT xem
và **phân xử** theo guideline (mí che ≥ 80 % hay không), ghi lại kết luận và lý do. File này đo **đồng thuận**, không
phải độ chính xác.

#### Bước 5: quyết định QC

Hai file input. Ví dụ dạng demo offline (1 clip):

```yaml
# qc/qc_input_before.yaml
layers:
  - {name: A_state_frames, sample_n: 470, confirmed_errors: 0}    # state_frames_visible trong summary.json
  - {name: A_landmark_points, sample_n: 600, confirmed_errors: 0}
  - {name: B_events, sample_n: 4, confirmed_errors: 1, critical_unresolved: 0}
permission_ok: true
reference_ok: true
review_complete: true
```

`sample_n` lấy từ `units_checked` trong `reports/*/summary.json`; `confirmed_errors` đếm từ review log (dòng
`confirmed`/`fixed` của tầng đó). Kết quả thật của demo (`qc_summary.json`):

```text
before: Rework (batch)  — error rate > 10% in layer(s) ['B_events']   (1/4 = 25 %)
after:  Release         — every layer <= 5%, no unresolved critical/systemic issue, review complete
```

Bảng quyết định: Hold (thiếu quyền/reference/còn lỗi nghiêm trọng chưa phân xử) → Rework toàn lô (có tầng > 10 % hoặc
lỗi hệ thống) → Rework một phần (> 5 % đến 10 %) → Release (mọi tầng ≤ 5 %, review xong).

Lưu ý tầng event có mẫu nhỏ: 1 lỗi trên 9 event đã là 11 %, đủ để Rework.

**Phiếu QC** `qc/qc_form.csv`, mỗi clip một dòng cho từng mục (ảnh thật `cNr` chỉ có A6–A8). Nghĩa các mục
(lấy từ `dms_lab/qc.py`):

| Mục | Kiểm gì | Mục | Kiểm gì |
|---|---|---|---|
| A1 | Giá trị state hợp lệ (đúng enum, mỗi frame một state) | B1 | Event nằm trong clip |
| A2 | Ngưỡng mắt open < 20 % / half 20–80 % / closed ≥ 80 % | B2 | Ngưỡng độ dài event (16 / 30 frame) |
| A3 | Kính / khẩu trang xử lý đúng (không đoán khi bị che) | B3 | Biên event (true ở start, false ở end+1) lệch ≤ 3 frame |
| A4 | Ghi modality trung thực (ảnh xám không gọi là NIR) | B4 | Thiếu / thừa event |
| A5 | `review_reason` + `can_review` đặt đúng chỗ | B5 | Chồng event / đã Save |
| A6 | Landmark: group, 7 cụm, 50 ID, visibility | B6 | Xử lý unknown / partial / outside |
| A7 | Vị trí điểm / hình dạng | B7 | Event khớp export + phiên bản |
| A8 | Đúng tài xế + có quyền dữ liệu | | |

Ví dụ đã điền:

```csv
layer,item_id,clip_id,sample_id,result,issue_id,evidence,reviewer,reviewed_at,version
A,A1,g01-c1,,pass,,check after: 0 SCHEMA_ENUM / MISSING_FIELD,M5,2026-12-07,68483fe04394
B,B2,g01-c1,,fail,EVENT_DURATION-3ccb9f3413,event eyes_closed 15 frame; đã sửa ở after,M5,2026-12-07,68483fe04394
```

### B4. M2 (`submission/report.md`) và M3 (`submission/README.md`)

**report.md (1–2 trang)**, khung gợi ý:

```markdown
# Báo cáo Day 21 — nhóm g01
## 1. Ca khó
- c1 (mệt mỏi): đoạn mắt half/closed sát ngưỡng 80 %, cách nhóm quyết định …
- c2 (mất tập trung): phân biệt gaze phone và other …
- c3 (bị che): khẩu trang/kính → occluded vs outside …
- Ảnh thật: c1r quay nghiêng, điểm má khuất đặt occluded …
## 2. Số liệu trước/sau
| Tầng | n | Lỗi xác nhận trước | Tỉ lệ | Sau | Tỉ lệ |
## 3. Đồng thuận c1 (M1 vs M4) và phân xử
- eye agreement …, kappa …; 3 bất đồng lớn nhất và kết luận
## 4. Quyết định QC: <Release/Hold/Rework> vì …
## 5. Hạn chế
- dữ liệu tổng hợp, 3 clip; checker chỉ báo flag, không đo accuracy; …
```

**README.md**: lệnh đã chạy, phiên bản và bảng đóng góp M1–M5 (mẫu trong TEAM_PLAN.md mục 5.4).
