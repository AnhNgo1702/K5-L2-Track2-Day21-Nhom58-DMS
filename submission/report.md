# Báo cáo Day 21 — DMS Annotation & Quality Lab (Nhóm 58, gói `day21-g03`)

Số liệu sinh tự động bằng các lệnh `python -m dms_lab` lúc 2026-12-08 02:11 +07 từ `submission/exports/`. Nhãn gốc nằm trên CVAT của từng thành viên; một số thay đổi được Dương sửa trực tiếp trên bản export after khi gom bài như mô tả bên dưới. Ngày 08/12/2026, Trí Anh kiểm lại tính nhất quán hồ sơ; đây không phải xác nhận trực quan toàn bộ nhãn.

## 1. Quy trình

Mỗi người gán clip của mình trên CVAT local (Dương c1, Dũng c2, Vương c3; Thắng gán độc lập c1 bản r2). Lần export đầu tiên được giữ nguyên làm `before`. Sau đó mỗi người tự kiểm bằng `normalize` + `check`, xem từng flag trên CVAT, sửa lỗi thật và export lại vào `after`. ZIP được làm sạch email/tên tài khoản trong `<owner>`/`<assignee>` trước khi gom. Các lỗi còn lại của c2/c3 sau lượt sửa của chủ clip (driver_id, review_reason, event 5 frame, group và face_uid landmark) được Dương sửa trực tiếp trên bản export `after` khi gom bài, mỗi thay đổi ghi trong `review_log.csv`. Đồng thuận đo giữa c1 (Dương) và c1-r2 (Thắng) bằng `compare --intersect`.

## 2. Số liệu trước / sau

| Luật | Mức | Before | After |
| --- | --- | --- | --- |
| `BAD_GROUP` | error | 12 | 0 |
| `EVENT_DURATION` | error | 1 | 0 |
| `EVENT_DURATION` | review | 1 | 2 |
| `EVENT_STATE_CONFLICT` | error | 2 | 0 |
| `MISSING_DRIVER` | error | 1 | 0 |
| `OUTSIDE_REASON` | review | 0 | 4 |
| `UNKNOWN_NO_REASON` | review | 11 | 0 |
| `VISIBILITY_MIN` | review | 0 | 5 |
| **Tổng** | | **28** | **11** |

Tỉ lệ lỗi đã xác nhận theo từng tầng (`qc/qc_summary.json`, không cộng mẫu số):

| Tầng | Mẫu | Lỗi before | Tỉ lệ before | Lỗi after | Tỉ lệ after |
| --- | --- | --- | --- | --- | --- |
| A_state_frames | 1440 | 43 | 3.0 % | 0 | 0.0 % |
| A_landmark_points | 600 | 600 | 100.0 % | 0 | 0.0 % |
| B_events | 9 | 3 | 33.3 % | 0 | 0.0 % |

Quyết định QC: before **Hold**, after **Hold** do review chưa hoàn tất: còn 8 mục c2r chưa phân xử và cần xác nhận review độc lập. Bản QC lúc 02:11 từng ra Release vì đầu vào đặt `review_complete: true`; kiểm hồ sơ đã sửa cờ này thành `false` và chạy lại QC. Các số lỗi after bằng 0 chỉ phản ánh lỗi đã xác nhận còn lại, không kết luận các mục chưa review là đúng. Cách đếm: frame state có flag state đã xác nhận; điểm landmark không nằm trong group có face box hoặc bị thiếu; event = flag event mức error. `MISSING_DRIVER` là lỗi thuộc tính cả track nên tính vào mục nghiêm trọng (A8), không nhân lên 480 frame.

## 3. Đồng thuận c1 (Dương) – c1-r2 (Thắng)

State: 35/480 frame lệch ít nhất một thuộc tính (7.3 %). Agreement `eye` 1.000 (κ 1.00), `mouth` 0.940 (κ 0.72), `head`/`gaze` 1.000. Event: F1 1.00 trên đoạn `eyes_closed` 18–33 (cả hai trùng khớp), đoạn 466–479 là pending ở cả hai bản nên bị loại. Landmark: 150 điểm, 2 điểm lệch quá dung sai, NME 0.0041.

| Đoạn | Dương | Thắng | Phân xử |
| --- | --- | --- | --- |
| frame 126–154 | `mouth=other_open` + `ambiguous_action` | `mouth=yawn` (29 frame) | Giữ `other_open` + `ambiguous_action` theo hướng dẫn Lab Coach (không chắc là ngáp hay nói); cả hai bản đều `yawn_event=false` vì 29 < 30 frame |
| frame 155–159 | `other_open` | `closed` | Xem từng frame: miệng há tới 154, từ 155 đã khép thành một đường → `closed`, sửa bản của Dương |
| frame 345–349 / 365–369 | `open` / `half` | `half` / `open` | Xem từng frame: 343–344 còn mở, 345 bắt đầu hé; 364 còn hé, 365 mở lại → đoạn `half` đúng là 345–364, sửa bản của Dương |
| frame 188–193 | `eyes_closed_event=false` | `unknown` | Một mắt nhắm (`eye=unknown`), không có bằng chứng `eye=closed` nhưng mặt quan sát được → giữ `false` |

Sau phân xử, bản c1 trong `exports/after` là bản tham chiếu; `agreement.json` đo bản đã phân xử với bản r2 gốc của Thắng (bản r2 không sửa).

## 4. Ca khó

- **Ngưỡng 16 frame (c1):** nhắm 18–33 = 16 frame → event `true`; nhắm 71–85 = 15 frame → chỉ là state `closed`, event `false`. Frame `half` chuyển tiếp (17, 34, 70, 86–87) không tính vào đoạn nhắm.
- **Chạm cuối clip (c1 466–479, c3 472–479):** ngắn hơn ngưỡng nhưng bị cắt ở biên → `true` + `partial_event` + `can_review`; `check` vẫn để flag `EVENT_DURATION` mức review, ghi `false_positive` trong review_log.
- **Một mắt nhắm (c1 188–193):** trái/phải theo ảnh: `eye_left=closed`, `eye_right=open` → `eye=unknown` + `asymmetric`. Ảnh landmark f00191 nằm trong đoạn này nên `mattrai` đặt mi trên trùng mi dưới, `matphai` mở.
- **Há miệng mơ hồ (c1 126–159):** hình dạng giống ngáp nhưng không chắc; theo Lab Coach gán `other_open` + `ambiguous_action`.
- **Mấp máy nói (c1 285–311):** cả đoạn `talk`, kể cả vài frame miệng gần khép giữa câu.
- **Ảnh LaPa mặt nghiêng (c1r):** chỉ gán mặt có tâm gần (740, 800); mắt và lông mày phía xa vẫn thấy được nên để `visible`.
- **Quay hẳn ra sau (c2 53–63):** chỉ thấy gáy, mặt vẫn trong khung nên không dùng Outside; mọi thuộc tính `unknown`, event `unknown`, kèm `review_reason=other` + `can_review`.
- **Điện thoại vừa đủ ngưỡng (c2 99–128):** `gaze=phone` đúng 30 frame → `phone_event=true`; sau đó 129–154 con ngươi nhìn thẳng (`road`), 155 mới liếc xuống `cluster`.
- **Chớp mắt 5 frame (c2 352–356):** state `closed` nhưng event phải `false`; bản đầu đặt `true` → `check` báo `EVENT_DURATION`.
- **Kính râm và khẩu trang (c3 f00233, f00319):** theo guideline 4.3 và ca CAL-02, mắt sau kính râm và môi dưới khẩu trang là `outside` + `sunglasses`/`mask`, không phải `occluded`; sống mũi 10–11 nằm trên khẩu trang để `visible`, 12–13 `occluded`. Tay che một mắt (f00178) giữ `occluded` + `hand`.
- **Ảnh LaPa bị che (c2r) và biểu cảm mạnh (c3r):** các cụm mắt/lông mày bị tách khỏi group khi vẽ thêm sau, phải gộp lại cùng face box.
- **Group landmark (cả nhóm):** lần đầu cả 12 ảnh chưa gộp face box + 7 cụm vào một group (`BAD_GROUP`), đây là lỗi hệ thống của lần 1.

## 5. Việc cần hoàn tất trước khi duyệt Release

- **Dũng, Vương review c2:** ảnh `g03-c2r_lapa_11895262983_1.jpg` còn 4 `OUTSIDE_REASON` và 4 `VISIBILITY_MIN` ở lông mày trái/phải, mắt trái/phải. Dũng xác nhận vật che và bên bị che (trái/phải theo ảnh); Vương kiểm bằng chứng. Chưa đủ căn cứ kết luận trạng thái `outside` đúng. Không đoán vật che hoặc tự chuyển nhãn để hết flag. Sau xác nhận, sửa nhãn/lý do, cập nhật 8 dòng review và mục A6/A7 của phiếu QC.
- **Vương, Thắng review c3:** xác nhận bằng chứng ảnh f00178 (tay che mắt trái), f00233 (kính râm), f00319 (khẩu trang và điểm mũi 10–13). Các quyết định hiện do Dương ghi cần được reviewer thực sự xác nhận.
- **Review độc lập:** review log hiện chỉ đứng tên Dương, gồm cả c1 do Dương gán. Vương kiểm lại các quyết định c1 và phân xử c1–r2; Thắng kiểm c3. Ghi đúng người review và bằng chứng thực tế, không thay tên để hợp thức hóa. Không sửa bản r2 độc lập.
- **Phiếu QC:** những dòng dùng “không có flag” làm bằng chứng pass đã đổi thành `n/a` kèm ghi chú chưa kiểm đủ. Cần kiểm trực quan các mục như ngưỡng mắt và vị trí landmark, sau đó cập nhật pass/fail. `n/a` tại đây là chưa kết luận trong lúc Hold, không được hiểu là đã đạt hay mục không áp dụng.
- **Số liệu QC:** mẫu before đang lưu 43 frame state, 600 điểm lỗi và 3 lỗi event. Trước khi chốt, reviewer cần xác nhận cách đếm theo đơn vị, đặc biệt tránh đếm hai lỗi trên cùng một đơn vị clip–loại event. Không suy số lỗi chỉ từ số dòng flag.
- **Tái lập:** sau mọi thay đổi ZIP after, chạy lại normalize, check, compare, QC từ đúng ZIP đã làm sạch; đồng bộ normalized, báo cáo và số liệu bài viết. Giữ nguyên before và overlap.
- **Thông tin thành viên:** bổ sung phiên bản CVAT Dũng/Vương, xác nhận Trí Anh có dùng CVAT hay không và mã thành viên nếu Coach phát. Chỉ thêm đóng góp thực tế.
- **Chốt nộp:** xác nhận repo public, tên/link cuối, commit và tag remote mới nhất; Trí Anh nộp LMS. Kiểm local chưa chứng minh đã push hoặc đã nộp.

## 6. Hạn chế

- Video là media tổng hợp (hoạt hình, RGB/gray giả lập), không đại diện ảnh NIR thật trong cabin.
- `check` chỉ báo flag theo luật, không đo độ chính xác so với gold; gói không có gold.
- Mẫu nhỏ: 3 clip × 480 frame, 12 ảnh landmark, 9 đơn vị event; một lỗi event đã là 11 % của tầng B.
- Đồng thuận chỉ đo trên c1 (một clip, 3 ảnh tổng hợp), là agreement giữa hai người chứ không phải accuracy.
- Ảnh LaPa không có gold cho trạng thái điểm; quyết định visible/occluded dựa trên quan sát của người gán.
