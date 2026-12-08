# Day 21 — DMS Annotation & Quality Lab (Nhóm 58, gói `day21-g03`)

- **Repo nộp bài:** `AnhNgo1702/K5-L2-Track2-Day21-Nhom58-DMS`, tag `day21-submission`
- **Gói dữ liệu:** `day21-g03` (`driver_id=drv-g03`; clip `g03-c1`, `g03-c2`, `g03-c3`; ảnh LaPa `g03-c1r`, `g03-c2r`, `g03-c3r`)
- **Phiên bản:** `dms_lab 1.1.0`, guideline `dms-lab-v1.1`. Máy Trí Anh kiểm lại ngày 08/12/2026 dùng Python 3.13.7; phiên bản Python 3.12 ghi ở bản trước chưa có bằng chứng môi trường kèm theo
  - CVAT Community của từng thành viên:
    - Ngô Trí Anh: chưa xác nhận có dùng CVAT; phần gom và kiểm offline không cần CVAT
    - Nguyễn Thái Dương: `CVAT 2.74.1 (Docker, localhost:8080)`
    - Dũng Nguyễn: `CVAT 2.74.1`, mã học viên `2A202603345`
    - Nguyễn Quốc Vương: `CVAT 2.81.1`, mã học viên `2A202604052`
    - Vũ Văn Thắng: `CVAT 2.75.0 (Docker Compose trên Linux)`, mã học viên `2A202603239`

## Nội dung thư mục

| Đường dẫn                                                      | Nội dung                                                                                       |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `manifest/`                                                      | `clips.csv`, `frame_map.csv` của gói nhóm                                                |
| `exports/before/`, `exports/after/`                            | 6 ZIP annotations-only mỗi bản (3 state + 3 landmark), đã làm sạch email/tên tài khoản |
| `exports/overlap/`                                               | 2 ZIP `-r2` gán độc lập c1 (Thắng)                                                       |
| `normalized/`                                                    | output `normalize` từ `exports/after/`                                                     |
| `qc/before/`, `qc/after/`                                      | `issues.csv`, `summary.json`, `report.html` của `check`                                |
| `qc/review_log.csv`                                              | mọi flag before/after kèm `status`, `decision`, `evidence_ref`                          |
| `qc/agreement.json`                                              | đồng thuận c1 – c1-r2                                                                       |
| `qc/qc_input_*.yaml`, `qc/qc_summary.json`, `qc/qc_form.csv` | tỉ lệ lỗi theo tầng, quyết định Release/Hold/Rework, phiếu QC                           |
| `report.md`                                                      | báo cáo                                                                                       |

## Lệnh `python -m dms_lab` chạy lại kết quả

Máy Windows của Trí Anh đã kiểm lại với môi trường riêng. Tạo môi trường bằng Python hiện có (không buộc Python 3.11 khi máy chỉ có 3.13):

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -X utf8 -m pytest -q
.\.venv\Scripts\python.exe -X utf8 -m dms_lab demo rehearse --mode offline
```

Kết quả ngày 08/12/2026: 78 test đạt, 7 bỏ qua; diễn tập offline PASS. Cần `-X utf8` để test đọc HTML tiếng Việt không dùng nhầm cp1252 trên Windows. Preflight offline hiện 0 FAIL, 5 WARN vì thiếu FFmpeg/ffprobe trên PATH và 3 file prepared.json; chưa xác nhận prepare thành công trên máy này. Chi tiết ở `../TEST_RESULTS.md`.

Mỗi thành viên, trên máy mình:

```bash
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab create-tasks --clips c1            # dry-run; c2 (Dũng), c3 (Vương)
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab export --out exports/before        # lần đầu; sau khi sửa: --out exports/after
python -m dms_lab create-tasks --clips c1 --replica 2 --apply   # Thắng: bản độc lập
python -m dms_lab export --replica 2 --out exports/overlap
```

Gom nhóm (từ gốc repo, sau khi chép 6 + 6 + 2 ZIP đã làm sạch vào `exports/`):

```bash
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form_template.csv  # tạo mẫu riêng, không ghi đè phiếu đã điền
```

`review_log.csv` lưu quyết định và bằng chứng của người review. Việc flag biến mất sau sửa chỉ chứng minh checker không còn báo; không tự chứng minh nhãn đúng. Các flag còn lại cần phân xử, không tự đổi thành `confirmed` hoặc `false_positive` theo mức độ.

**Trạng thái chốt:** QC sau kiểm hồ sơ là **Hold** vì phiếu QC còn các mục `n/a` chưa ghi đủ kết quả/bằng chứng cụ thể; c2r và phân công reviewer đã được xác nhận. Không dùng các tỉ lệ 0% hiện có để kết luận các phần chưa review là đúng. Chi tiết việc cần chốt ở mục 5 của `report.md`.

Tên repo ở đầu tài liệu là tên trong remote local tại lúc kiểm. Việc đổi thành `K5-L2-Track2-DAY21-Nhom58-DMS`, trạng thái public, tag trên GitHub và nộp LMS chưa được xác minh. Chỉ cập nhật tên/link sau khi đổi tên thành công. Đã nhận mã học viên của Dũng, Vương và Thắng như trên. Chưa nhận mã của Trí Anh và Dương; mã học viên không mặc nhiên là mã vai do Coach phát.

## Bảng đóng góp thành viên

| Thành viên          | Vai                                                | Đóng góp                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ngô Trí Anh         | Trưởng nhóm                                     | Fork repo nhóm, phân phối gói đề `g03`, mời thành viên; chạy thử pipeline và kiểm before/after; kiểm hồ sơ QC cuối với trợ lý, đối chiếu ZIP với normalized, phát hiện và tiếp nhận xác nhận xử lý 8 mục c2r, đồng bộ quyết định Hold và tài liệu kiểm thử.                                                                                                                                                         |
| Nguyễn Thái Dương | Annotator A (`g03-c1`), gom bài                 | Gán video `g03-c1` (480 frame, 2 event) và 4 ảnh landmark (3 tổng hợp + LaPa mặt nghiêng); tự kiểm, sửa 3 lỗi video (event 18–33, event 466–479, `asymmetric` 188–193) và lỗi group/face box ở 4 ảnh; phân xử 4 đoạn lệch c1 – c1-r2; sửa các lỗi còn lại của c2/c3 trên bản export after; gom 14 ZIP, chạy `normalize`/`check`/`compare`/`qc`, lập review_log, phiếu QC, `report.md`, README. |
| Dũng Nguyễn         | Annotator B (`g03-c2`)                           | Gán video `g03-c2` (480 frame, event phone 99–128) và 4 ảnh landmark (LaPa bị che); sửa group ở 3 ảnh tổng hợp.                                                                                                                                                                                                                                                                                                                     |
| Nguyễn Quốc Vương | Annotator C (`g03-c3`)                           | Gán video `g03-c3` và 4 ảnh landmark (LaPa biểu cảm mạnh).                                                                                                                                                                                                                                                                                                                                                                              |
| Vũ Văn Thắng       | Annotator độc lập (`g03-c1-r2`), README nháp | Cài CVAT 2.75.0, gán độc lập `g03-c1` (480 frame) + 3 ảnh landmark (150 điểm), làm sạch và tự kiểm 2 ZIP `-r2`, soạn khung README.                                                                                                                                                                                                                                                                                            |

## Xác nhận reviewer ngày 08/12/2026

Theo Trí Anh cung cấp sau khi nhóm đã kiểm: Dũng review g03-c1; Vương review g03-c2; Thắng review g03-c3; Dương review g03-c1-r2. Giữ nguyên bản overlap r2. Dũng xác nhận c2r: cả hai mắt bị kính râm che (`sunglasses`), cả hai cụm lông mày không thấy/không có theo mô tả (`other`); cả 4 cụm giữ outside. Đã tạo ZIP after sửa riêng từ bản sao, giữ ZIP nguồn trong thư mục work trên máy; không sửa before hoặc overlap.

Sau cập nhật lý do c2r: after còn 3 flag review (2 EVENT_DURATION, 1 VISIBILITY_MIN ở c3), 0 error/blocker; review log không còn unresolved. Còn các mục n/a trong phiếu cần kết quả cụ thể để chốt review_complete.
