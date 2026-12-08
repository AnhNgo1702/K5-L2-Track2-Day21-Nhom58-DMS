# Kết quả kiểm thử

Tài liệu gồm kết quả lịch sử đi kèm repo và kết quả kiểm lại bài Nhóm 58. Các lượt lịch sử không phải bằng chứng nhóm đã thực hiện lại trên máy hiện tại. Giữ nguyên tên lệnh, mã luật và mã trạng thái để đối chiếu đầu ra.

## Kiểm lại bài Nhóm 58 ngày 08/12/2026

Môi trường hiện tại: Windows PowerShell, Python 3.13.7 tại `C:\Python313\python.exe`. Đã tạo `.venv` và cài đủ `requirements.txt` trong lượt này. Không ghi lên CVAT, không sửa nhãn trong ZIP, không commit/push hoặc đổi tag.

| Phần kiểm | Kết quả thực tế |
|---|---|
| Cấu trúc bài nộp | Đủ 6 ZIP before, 6 ZIP after, 2 ZIP overlap và các file bắt buộc trong `submission/`. |
| Nội dung ZIP | Không thấy ảnh/video hoặc giá trị thông tin tài khoản trong các phần owner/assignee của 14 ZIP. |
| Đối chiếu đầu vào | Cả 6 giá trị SHA-256 XML đầu vào của normalized khớp XML trong ZIP after. |
| Chuẩn hóa lại bản nộp | Từ `submission/exports/after` và `submission/manifest`: 1.440 frame state, 4 event, 15 đoạn unknown, 600 điểm, 12 face box, 0 vấn đề chuẩn hóa; không thiếu coverage. Đầu ra kiểm riêng tại `work/audit_20261208/after`. |
| Kiểm nhãn lại | 11 flag: 2 EVENT_DURATION, 4 OUTSIDE_REASON, 5 VISIBILITY_MIN; 0 error, 0 blocker. Khớp số lượng báo cáo after đã nộp. Đầu ra tại `reports/audit_20261208/after`. |
| Đồng thuận tái lập | Chuẩn hóa overlap và chạy compare từ ZIP bản nộp: state lệch 35/480 frame (7,2917%), event F1 = 1,0; 150 điểm, 2 điểm quá dung sai, NME = 0,0041144. Các phần states/events/landmarks khớp hoàn toàn agreement.json đã nộp. |
| Cấu trúc phiếu QC | 54 dòng, không trùng clip–mục, đủ bằng chứng/người ghi/thời điểm; kết quả chỉ dùng pass/fail/n/a. Các dòng sửa trong lượt kiểm ghi đúng Trí Anh kiểm hồ sơ với trợ lý, không ghi thành đã kiểm ảnh. |
| Preflight offline | 24 kiểm tra, 0 FAIL, 5 WARN: thiếu ffmpeg/ffprobe trên PATH và thiếu 3 file prepared.json. Có media trong gói chưa chứng minh prepare thành công. |
| Kiểm thử lần đầu | `python -m pytest -q` trong `.venv`: 77 đạt, 7 bỏ qua, 1 lỗi đọc HTML UTF-8 bằng mã hóa mặc định cp1252 tại `test_report_html_escapes`. |
| Kiểm thử với UTF-8 | `.venv\Scripts\python.exe -X utf8 -m pytest -q`: **78 đạt, 7 bỏ qua**, không sửa mã hoặc test. |
| Diễn tập offline | `.venv\Scripts\python.exe -m dms_lab demo rehearse --mode offline`: **PASS**. Chỉ kiểm fixture tổng hợp, không chứng minh vòng xuất/nhập CVAT thật hoặc chất lượng bài nhóm. |
| Diễn tập live | Không chạy: lượt này chưa có chỉ thị `--apply` cho thao tác ghi lên CVAT. |
| QC bài nhóm | Trước kiểm hồ sơ từng là Release dù còn 8 dòng c2r unresolved. Đã đặt `review_complete: false` và chạy lại QC bằng CLI: **after = Hold**, lý do review/coverage chưa hoàn tất (coverage dữ liệu đã đủ; phần còn thiếu là review). Giữ số lỗi đã xác nhận, không đoán số lỗi ở phần chưa review. |
| Phiếu QC | C2r A6 đổi thành fail vì thiếu lý do visibility; những mục chỉ dựa vào không có flag đổi thành n/a có ghi rõ chưa đủ bằng chứng. Cần người review hoàn tất trước khi Release. |
| Review độc lập | Log hiện có 27 fixed, 3 false_positive, 8 unresolved; tất cả đứng tên Dương. Chưa đủ bằng chứng reviewer độc lập kiểm c1 hoặc các quyết định c3. Không tự gán tên reviewer khác. |
| Git local | Tại lúc bắt đầu kiểm, HEAD và tag day21-submission cùng ở `4143069d0a0c3c406bd598ca868346eb865327bd`. Các chỉnh sửa của lượt này chưa commit nên chưa nằm trong tag. |
| GitHub/LMS | `git ls-remote` lỗi schannel SEC_E_NO_CREDENTIALS. Chưa xác minh tên repo cuối, trạng thái public, tag remote hoặc việc nộp LMS. |

Lúc đầu Python hệ thống thiếu pytest/yaml nên các lệnh không chạy được. Kết quả trong bảng sau khi cài `.venv` thay thế giới hạn môi trường ban đầu; cảnh báo FFmpeg vẫn còn. Có thể tái lập bằng:

```powershell
.\.venv\Scripts\python.exe -X utf8 -m dms_lab preflight --cvat off
.\.venv\Scripts\python.exe -X utf8 -m pytest -q
.\.venv\Scripts\python.exe -X utf8 -m dms_lab demo rehearse --mode offline
.\.venv\Scripts\python.exe -X utf8 -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/audit_20261208/after
.\.venv\Scripts\python.exe -X utf8 -m dms_lab check --input work/audit_20261208/after --out reports/audit_20261208/after
.\.venv\Scripts\python.exe -X utf8 -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out submission/qc/qc_summary.json
```

Cần hoàn tất: xác nhận 8 mục c2r; review độc lập và bằng chứng phiếu QC; phiên bản CVAT còn thiếu; FFmpeg và prepare nếu tái lập media trên máy này; xác nhận cách đếm lỗi before; sau đó đồng bộ tài liệu, chạy lại QC, commit/push, cập nhật tag và nộp LMS. Không đưa ảnh LaPa hoặc tọa độ landmark lên dịch vụ ngoài.

## Kết quả lịch sử đi kèm repo

Môi trường ghi ở bản gốc ngày 30/11/2026: macOS 26 (Darwin 25.5, Apple Silicon), CVAT Community 2.75.1 (Docker, localhost:8080), không GPU. Những mục Windows bên dưới là các lượt riêng.

### Kiểm lại xác thực và rubric ngày 06/12/2026

| Phần kiểm | Kết quả |
|---|---|
| Setup trên bản clone sạch | Windows PowerShell, Python 3.11.9, CVAT Community v2.75.0. Chuẩn bị g03 rồi chạy preflight bằng PAT trong `.env`: 29 kiểm tra, 0 FAIL, 0 WARN. Token cũ và tài khoản local cũng xác thực thành công. |
| Bài nộp từ CVAT local | Tạo 8 task, nhập nhãn mô phỏng qua API, xuất 6 ZIP before, 6 ZIP after, 2 ZIP overlap. Chạy normalize/check/compare/QC, gom bài bằng PowerShell và push vào Git local. Coach clone tag day21-submission, chấm 96/96 tự động, 0 cờ. |
| Rubric và bài lỗi | Bảng đóng góp tiếng Việt đạt 2/2; lặp tên vai nhận 0/2; ghi guideline thiếu phiên bản nhận 0/2 phiên bản. Thiếu qc_summary.json nhận 94/96 và review. ZIP hỏng nhận error, không có điểm. |
| Kiểm thử tự động | Student: 84 đạt, 1 live bỏ qua. Coach: 31 đạt, 1 symlink Windows bỏ qua. Diễn tập offline đạt. |

Lượt QA dùng nhãn mô phỏng và Git local; chưa kiểm gán tay hoặc nộp LMS.

### CVAT local trên Windows ngày 06/12/2026

| Phần kiểm | Kết quả |
|---|---|
| CVAT Community v2.75.0 | Docker Compose trên localhost; hai tài khoản QA thường đều preflight on đạt 29 kiểm tra, 0 FAIL, 0 WARN; mỗi gói đủ 8 task. |
| Tạo task lại | Chạy đồng thời gặp HTTP 429 và timeout kiểm frame; thử lại tuần tự dùng đúng task ID cũ. |
| Xuất và kiểm nhãn | Nhập nhãn mô phỏng qua API, mỗi bài xuất 6 ZIP before, 6 after, 2 overlap; làm sạch metadata rồi normalize/check/compare/QC. |
| Nộp và chấm | Gom bằng PowerShell, push Git local thử và clone đúng tag; cả hai bài 96/96 tự động, không cờ. |
| Lô có bài lỗi | Hợp lệ 96/96; thiếu báo cáo QC 91/96 và review; ZIP hỏng error, không điểm. Lô trả mã 1 và giữ kết quả từng bài. |

Nhãn mô phỏng, nhưng tạo task/xử lý video/xuất nhãn trên CVAT thật; repo nhận bài là Git local.

### Kiểm lại trên Windows ngày 06/12/2026

| Phần kiểm | Kết quả |
|---|---|
| PowerShell, Python 3.11.9 | Hai clone sạch cài requirements, tạo .env, giải nén g03/g01 và prepare. Mỗi gói preflight offline 0 FAIL, 0 WARN; on thiếu đăng nhập trả mã 1. |
| Student và diễn tập | Pytest 81 đạt, 1 live bỏ qua; diễn tập offline đạt. |
| Bài g03/g01 | Mỗi bài 14 ZIP mô phỏng; normalize/check/compare/QC và gom bài PowerShell; Coach clone tag của mỗi Git local mô phỏng: 96/96, không cờ. |
| Coach | 28 đạt, 1 symlink bỏ qua do quyền Windows. Lô: hợp lệ 96/96; sai QC 91/96 và review; ZIP hỏng error. Trả mã 1, giữ kết quả từng bài. |

Chưa chạy giao diện CVAT thật hoặc nộp LMS trong lượt này.

### Kiểm thử đơn vị và fixture

| Môi trường | Lệnh | Kết quả |
|---|---|---|
| Python 3.12.13, conda | `python -m pytest -q` | 74 đạt, 1 live bỏ qua; v1.2 thêm 18 test acquire và 6 test real_media. |
| Python 3.13.5, clone và venv sạch | `python -m pytest -q` | 50 đạt, 1 bỏ qua; numpy 2.5.5, OpenCV 5.1.0.95, PyYAML 6.0.4, defusedxml 0.7.1, requests 2.34.2, pytest 9.2.0. |
| Python 3.12, CVAT thật | `DMS_LIVE=1 python -m pytest -q tests/test_demo_offline.py` | 4 đạt. |

Phạm vi: T01–T05, T09–T17, T20, T21, T24, T25 (ghi offline và vòng xuất/nhập qua rehearse), T26; bảng tổng hợp mắt, nhìn xuống không phải điện thoại, bỏ sót event, unknown thiếu lý do, partial, chống XSS, ID ổn định, giao diện mở rộng và fixture public. T06–T08, T18, T19, T22, T23 là bonus kiểm ở repo Coach.

### Các cổng demo giảng viên

| Cổng | Lệnh | Kết quả |
|---|---|---|
| Preflight live | `python -m dms_lab demo preflight --mode live` | 35 kiểm tra, 0 FAIL, 0 WARN. |
| D02 cách ly tự động | `demo rehearse --mode live` | PASS; dùng lại task ID, chỉ chạm day21-demo-*. |
| D03 vòng xuất/nhập | `demo rehearse --mode live` | PASS; nhập/xuất CVAT 1.1 cho states/events/landmarks/unknown chuẩn hóa giống nhau. |
| D05 thời gian | `pytest tests/test_temporal.py` | PASS, T09–T15. |
| D06 QC live | `demo rehearse --mode live` | PASS; QC-01 EVENT_DURATION 150–164 có URL job/frame; sửa xong hết cờ, không cờ mới. |
| D06 giao diện thật | `scripts/ui_smoke_qc01.py` | PASS; Chrome không giao diện, Playwright 1.65; mở frame 165, sửa thuộc tính keyframe, Save/export; event 150–240 được xác nhận, cờ đúng kỳ vọng. |
| D07 reset | `demo rehearse --mode live` | PASS; dry-run giữ nguyên, apply hai lần tương đương, từ chối task ngoài phạm vi. |
| D08 offline | `demo rehearse --mode offline` | PASS, kể cả clone sạch Python 3.13. |
| D01 media thật | — | BLOCKED; chỉ có tổng hợp, xem BLOCKERS.md B1. |
| D04 giao diện thủ công 1–5, D02 tài khoản học viên | — | Cần kiểm thủ công, BLOCKERS.md B3/B4. |

Diễn tập live khoảng 52–71 giây. Demo prepare trên clone sạch Python 3.13/OpenCV 5.1 tái tạo snapshot giống từng byte và đúng cờ kỳ vọng.

### Demo media thật ngày 30/11/2026, kế hoạch v1.2

Root riêng `../instructor_private/demo`; không commit media, gold, task ID hoặc preview. Số liệu lịch sử lấy từ reports/real_validation.json tại root riêng.

| Cổng | Lệnh | Kết quả |
|---|---|---|
| Kiểm kê HTTP Range | `demo acquire --source driveact --list-members` | Lập chỉ mục 4 archive, khoảng 13–33 KB mỗi archive; không tải byte media. |
| R01 thu nhận | `demo acquire ... --apply`, hai lần | Drive&Act: nhãn 8,8 MB qua GET và video NIR 52,7 MB qua Range từ ZIP 2,5 GB; truyền 58,7 MB. Lần 2 dùng cache, 0 yêu cầu mới. VinUni approved_local: 2.759 file, 0 byte tải. NITYMED/YawDD/DMD BLOCKED_ACCESS vì cần form/login. 18 test mô phỏng đạt (ngân sách, Range bị bỏ qua, HTML đăng nhập, ZIP không an toàn, duyệt hết hạn, root trong Git). |
| R02 media/frame map | `demo inspect-media`, `demo prepare` | Nguồn 27.319 frame CFR30 theo PTS; clip 480 frame 14720–15199, 16 giây, không lấy mẫu lại. Kiểm pixel 13 frame: mapping luôn gần nhất giữa k−1/k/k+1; 3 ảnh hiệu chuẩn giống nguồn từng byte. |
| R03 mã cài đặt | `verify-real --apply` | CLI help đạt; FFmpeg 9.1, CVAT 2.75.1, pytest 74 đạt. |
| R04 task thật | `demo provision --apply` | Task state real-vid01 480 frame và landmark 11 ảnh; kiểm media từng frame; provision lại dùng ID cũ. |
| D02/D03/D06/D07 | `demo rehearse --mode live` | PASS, 77 giây; EVENT_DURATION 216–240 có URL; nhập/xuất giống nhau. |
| R05 gold/export | `verify-real --apply` | Phần kỹ thuật PASS: export sạch bằng reference, 0 cờ; PENDING_MANUAL duyệt reference do agent soạn và tiền nhãn MediaPipe. |
| R06 lỗi gieo trên bản sao | `verify-real --apply` | PASS; 2 cờ đúng kỳ vọng cùng nguyên nhân, đoạn đối chứng nói điện thoại 0–205 không bị báo. |
| R07 sửa qua giao diện | `scripts/ui_smoke_qc01.py --root ...` | PASS; mở frame 241, phone_event false→true, Save/export; event 216–275, 0 cờ, hash media giữ nguyên. |
| R08 lặp lại/offline | `verify-real --apply` | PASS; reset hai lần có backup tương đương, cờ lặp lại giống nhau; offline chặn mạng ngoài trong tiến trình, 0 lần thử. |
| R09 sẵn sàng giảng dạy | — | PENDING_MANUAL: diễn tập giảng viên 60 phút, kiểm quyền học viên. |

Tổng thể PENDING_MANUAL, chưa LIVE_READY. Hồi quy demo tổng hợp sau v1.2: prepare giống từng byte, offline/live PASS (56 giây). Coach: 13 test ẩn đạt.

### Demo trình chiếu ngày 01/12/2026, CVAT 2.75.1

Demo bắt đầu ở review_ready, không gán nhãn trực tiếp; thực hành chuyển sang E1–E7 tại STUDENT_LAB.md §5.1.

| Phần kiểm | Kết quả |
|---|---|
| Pytest | 76 đạt, 1 bỏ qua; thêm kiểm checkpoint mặc định/hợp lệ và D04 từ lượt trình chiếu. |
| Demo prepare tổng hợp | Giống demo đã commit từng byte. |
| ui_show_check.py tổng hợp | PASS; 12 link landmark và 11 link state đúng frame, có track; eyes_closed_event frame 165 false ở review_ready, true ở corrected. |
| ui_show_check.py root riêng | PASS; 11 link landmark và 8 link state; phone_event frame 241 false→true; ảnh landmark frame 8 real-vid01_f00288.png không có nhãn do tiền nhãn bỏ sót và được trình bày đúng như vậy. |
| verify-real | R01–R04, R06–R08 PASS; R05/R09 PENDING_MANUAL; D04 PASS thay cho PENDING; D01/D02/D09 PENDING_MANUAL; tổng thể PENDING_MANUAL. |

### Chuẩn bị demo thật cho lớp ngày 06/12/2026, CVAT 2.75.1

| Phần kiểm | Kết quả |
|---|---|
| R05 phê duyệt | Giảng viên xem task 72 tại corrected; ghi state_reference: approved trong reference/review.yaml riêng. |
| Lỗi lệnh lớp trên root riêng | Export/normalize dùng nhầm manifest học viên gây FileNotFoundError. Sửa load_config: config trong DEMO_ROOT mặc định dùng manifests/prepared tại root đó; đã thêm test. |
| Chuỗi lệnh REAL_CLASS_SCRIPT.md §2 live | Before 2 cờ (EVENT_DURATION 216–240, EVENT_STATE_CONFLICT 241–275), after 0; compare 2→0, Rework (batch)→Release. |
| ui_smoke_qc01.py và ui_show_check.py với root riêng | PASS/PASS sau prepare lại. |
| verify-real | R01–R08 PASS; D01, D03–D08, D10 PASS; R09/D09 và D02 PENDING_MANUAL; tổng thể PENDING_MANUAL. |
| Pytest | 77 đạt, 1 bỏ qua. |

### Chuyển bộ sinh media sang repo Coach ngày 06/12/2026

Không cung cấp bộ sinh cho học viên vì có thể suy đáp án từ pixel. synth.py, demo/timelines và build_fixtures.py đã chuyển sang Coach. Repo học viên giữ truth.py dạng cấu trúc dữ liệu, SVG skeleton tĩnh và tests/data/face_truths.json gồm 3 mặt tham chiếu cho test.

| Phần kiểm | Kết quả |
|---|---|
| coach.demo_build so với prepare cũ | MP4, 12 ảnh anchor, 4 overlay, snapshot, fixture offline và cờ kỳ vọng giống từng byte; chỉ clips.csv (nguồn/hash MP4) và snapshots/index.json (hash manifest) đổi. |
| coach.build_fixtures | fixtures/public giống từng byte. |
| Nhãn skeleton CVAT | Giữ nguyên hash skeleton_labels. |
| Pytest | 76 đạt, 1 bỏ qua; T25 chuyển sang test ẩn Coach. |
| Prepare/preflight/rehearse offline/live | OK, 0 FAIL, PASS; live 58 giây. |
| Lỗi đã sửa | Rehearse live báo FAIL sau đổi sang trình chiếu vì chưa nhận D04 là trạng thái không chặn; D04 đổi thành external, kiểm bằng ui_show_check.py. |
| Prepare g01 học viên | 3 clip CFR30, 4 anchor mỗi clip (12); từ chối nguồn synth:. |
| Demo thật prepare root riêng và offline | OK/PASS. |

### Giảm khối lượng nhóm ngày 06/12/2026

Mục tiêu ước lượng: khoảng 1 giờ gán mỗi người, 2,5–3 giờ cả nhóm làm song song. Mỗi nhóm từ 36 xuống 12 ảnh (4 mỗi clip, đều là ca khó), chia job landmark theo clip. Ở phiên bản lịch sử này, overlap gồm c1 và 4 ảnh.

| Phần kiểm | Kết quả |
|---|---|
| Pytest và offline | 76 đạt, 1 bỏ qua; offline PASS. |
| Prepare g01 tái sinh | 3 clip CFR30, 4 anchor mỗi clip. |
| Coach kiểm ca khó cùng seed | 6/6 nhóm OK. |
| Coach test ẩn | 20 đạt. |
| Chấm mô phỏng g01 | Bản tốt 96/96 tự động; bản sơ sài 57,93/96. |
| provision g01 dry-run | 6 task; landmark 12 ảnh, bản r2 4 ảnh. |

Thời gian trong STUDENT_LAB.md §3 là ước lượng, không đo trên học viên.

### Bổ sung ảnh LaPa ngày 06/12/2026

Mỗi job có 3 ảnh tổng hợp ca khó và 1 ảnh LaPa thật. WFLW chọn ban đầu đã bị tác giả rút lại. Chấm vị trí ảnh thật theo dung sai 0,08 lần khoảng cách hai mắt; dataset không có visibility từng điểm.

| Phần kiểm | Kết quả |
|---|---|
| Pytest và offline | 76 đạt, 1 bỏ qua; offline PASS. |
| Prepare/preflight g01 tái sinh | 3 clip CFR30, 3 anchor mỗi clip, 3 ảnh thật hiện diện; 0 FAIL. |
| Coach ánh xạ LaPa 106→50, 2.000 mặt test | Mỗi kiểm tra thứ tự đạt 99,05–100%. |
| Coach ca khó cùng seed, test ẩn | 6/6 nhóm OK; 20 test đạt. |
| Chấm mô phỏng g01 | Bản tốt 96/96 tự động (ảnh thật 150/150 điểm), bản sơ sài 59,56/96. |

### Học viên tự tạo task CVAT ngày 06/12/2026

Bản lịch sử từng ghi repo nhóm private; quy định hiện hành đã chuyển sang public, chỉ commit bài nộp và giữ data ngoài Git.

| Phần kiểm | Lệnh/phạm vi | Kết quả |
|---|---|---|
| Test đơn vị | Pytest | 80 đạt, 1 bỏ qua; thêm kế hoạch mỗi thành viên, gộp tasks.json cùng host/thay khi đổi host bằng client giả, mapping ưu tiên tên. |
| Kế hoạch theo thành viên g01 | create-tasks c1, c1 replica 2, all | C1 gồm state + 3 ảnh tổng hợp + c1r; r2 gồm state + 3 ảnh tổng hợp. Từ chối c2 replica 2 và c9. |
| Gộp export nhiều máy | Coach simulate rồi normalize một người/toàn nhóm | Một người có NOTE thiếu c2/c3 và 8 ảnh; gộp đủ không NOTE, 0 vấn đề. |
| Demo | Rehearse offline | PASS, chỉ fixture offline, không phải vòng CVAT thật. |
| Preflight | --cvat off | 15 kiểm tra, 0 FAIL. |

Lượt dry-run ban đầu chưa chạy create-tasks --apply trên CVAT thật. Lượt live sau đó trên CVAT 2.75.1 localhost ngày 06/12: tạo c1/c2/c3 và c1-r2 đủ 8 task, gộp tasks.json, chạy lại dùng ID cũ với media đã kiểm; export/normalize 0 vấn đề và check có link job/frame. Bản gốc ghi đã xóa project test sau lượt này; đây là ghi nhận lịch sử, không phải thao tác được thực hiện trong lượt hiện tại.

### Báo cáo QC tự giải thích ngày 06/12/2026

Report HTML mở đầu bằng “Cách đọc báo cáo này”, giải thích flag là yêu cầu review, mức blocker/error/review, thứ tự xử lý, trạng thái review, nhiều flag cùng nguyên nhân và giới hạn link. Cuối báo cáo có bảng ý nghĩa/cách xem/cách sửa theo luật. Mọi RULES có hướng dẫn và test. Đã tạo từ demo offline và xem bằng Chrome không giao diện; mẫu tại examples/demo_offline/report_*.html. Kết quả lịch sử: 81 test đạt, 1 bỏ qua; offline PASS.

### Bổ sung xác nhận c3 ngày 08/12/2026

- Người dùng xác nhận f00178 là tay che mắt trái theo ảnh, chấp thuận các sửa f00233 và f00319. Đã ghi vào review log, report và phiếu A6 c3; A6 c3 chuyển pass trong phạm vi bằng chứng này. Không tự ghi người review độc lập khi người dùng chưa nêu tên; A7 chưa được xác nhận đầy đủ.
- Không sửa ZIP hoặc nhãn; 8 mục c2r vẫn unresolved và QC tổng thể vẫn Hold.
- Chạy lại `.venv\Scripts\python.exe -X utf8 -m pytest -q`: 78 đạt, 7 bỏ qua.
- Chạy lại diễn tập offline: PASS; chỉ là fixture tổng hợp, không phải kết quả live hoặc quyết định Release của bài nhóm.
- `git diff --check`: không có lỗi khoảng trắng. Chưa commit/push các cập nhật xác nhận c3.

### Cập nhật thông tin thành viên và lý do c2r ngày 08/12/2026

- Đã nhận từ Trí Anh: Dũng CVAT 2.74.1, mã 2A202603345; Vương 2.81.1, mã 2A202604052; Thắng 2.75 (giữ bản 2.75.0 đã ghi), mã 2A202603239. Reviewer: Dũng c1, Vương c2, Thắng c3, Dương c1-r2.
- Dũng xác nhận c2r: mắt bị kính râm che, lông mày không thấy/không có và dùng other; cả 4 cụm outside. Tạo ZIP sửa riêng thêm lý do sunglasses cho mắt, other cho lông mày; giữ bản ZIP nguồn tại work/member_confirmations_20261208/original, không sửa before/overlap hoặc ghi CVAT.
- Chuẩn hóa lại: 1.440 frame, 600 điểm, 12 face box, 0 vấn đề, đủ coverage. Checker còn 3 review (2 EVENT_DURATION, 1 VISIBILITY_MIN), 0 error/blocker; đã đồng bộ normalized và báo cáo after từ bản ZIP sửa.
- Review log đã phân xử 8 mục c2r theo xác nhận, không còn unresolved; phiếu A6 c2r pass. Các mục n/a khác chưa có kết quả/bằng chứng cụ thể nên QC vẫn Hold.
- Chạy lại compare: F1 event 1,0; NME 0,0041144; state lệch 35/480 frame, không đổi kết quả đồng thuận.
- Chạy lại pytest với UTF-8: 78 đạt, 7 bỏ qua; diễn tập offline PASS, chỉ chứng minh pipeline fixture.
- Chưa commit/push hoặc cập nhật tag các chỉnh sửa này. Mã học viên lưu trong README theo thông tin người dùng cung cấp.
