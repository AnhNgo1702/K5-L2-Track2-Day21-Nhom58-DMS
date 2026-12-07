# Day 21 — DMS Annotation & Quality Lab (Nhóm `day21-g03`)

- **Tên repo nộp bài:** `K5-L2-Track2-Day21-Nhom58-DMS`
- **Mã gói dữ liệu:** `day21-g03` (`driver_id=drv-g03`, các clip `g03-c1`, `g03-c2`, `g03-c3` và 3 ảnh LaPa `g03-c1r`, `g03-c2r`, `g03-c3r`)
- **Phiên bản công cụ & đặc tả:**
  - `dms_lab 1.1.0`
  - `guideline dms-lab-v1.1`
  - CVAT Community:
    - Vũ Văn Thắng: `CVAT 2.75.0` (Docker Compose trên Linux, `http://localhost:8080`)
    - Ngô Trí Anh: `CVAT [CẦN ĐIỀN]`
    - Nguyễn Thái Dương: `CVAT [CẦN ĐIỀN]`
    - Dũng Nguyễn: `CVAT [CẦN ĐIỀN]`
    - Nguyễn Quốc Vương: `CVAT [CẦN ĐIỀN]`

## Lệnh `python -m dms_lab` chạy lại kết quả

### 1. Chuẩn bị gói dữ liệu & kiểm tra môi trường (mỗi máy)
```bash
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
```

### 2. Tạo task & export trên CVAT từng thành viên
```bash
# Annotator A (Nguyễn Thái Dương - c1), B (Dũng Nguyễn - c2), C (Nguyễn Quốc Vương - c3)
python -m dms_lab create-tasks --clips c1           # dry-run (tương tự c2, c3)
python -m dms_lab create-tasks --clips c1 --apply   # tạo day21-g03-state-g03-c1 + day21-g03-landmark-g03-c1
python -m dms_lab export --out exports/before       # sau khi sửa thay bằng exports/after

# Annotator độc lập (Vũ Văn Thắng - c1 bản r2, chỉ 3 ảnh tổng hợp)
python -m dms_lab create-tasks --clips c1 --replica 2
python -m dms_lab create-tasks --clips c1 --replica 2 --apply
python -m dms_lab export --replica 2 --out exports/overlap
```
*(Làm sạch thông tin tài khoản/email trong `<owner>` và `<assignee>` của `annotations.xml` trong các ZIP trước khi chia sẻ và chuẩn hóa.)*

### 3. Tổng hợp nhóm, kiểm tra QC & đo đồng thuận (máy nhóm trưởng Ngô Trí Anh)
```bash
# Kiểm thử trước trên fixture công khai (tùy chọn)
python -m dms_lab normalize --input fixtures/public/corrupt --manifest fixtures/public/manifest --out work/fx_corrupt
python -m dms_lab check --input work/fx_corrupt --out reports/fx_corrupt

# Lượt before (6 ZIP sạch từ A, B, C) và overlap (2 ZIP sạch -r2 từ Thắng)
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/before --pred work/overlap --intersect --out work/agreement_draft.json

# Lượt after (6 ZIP sạch sau sửa) & đo đồng thuận chính thức
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# Sinh phiếu QC & tính quyết định Release / Hold / Rework theo từng tầng
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

### 4. Lệnh đã chạy tự kiểm riêng cho phần độc lập `g03-c1-r2` (Vũ Văn Thắng)
```bash
python -m dms_lab normalize --input exports/overlap_clean --out work/overlap
python -m dms_lab check --input work/overlap --out reports/overlap
```
Kết quả lượt kiểm phần `g03-c1-r2`: `480` state frames, `2` events (`eyes_closed` `18..33` `confirmed`, `466..479` `pending`), `150` landmark points (`3` ảnh × `50` điểm), `0 blocker`, `0 error`, `1 review` (`EVENT_DURATION` cho đoạn `466..479` chạm biên clip).

## Bảng đóng góp thành viên

> *(Lưu ý: Dòng của Vũ Văn Thắng đã chốt theo phần việc đã thực hiện; phần phiên bản CVAT và dòng đóng góp chi tiết của 4 thành viên còn lại sẽ được cập nhật khi gom bài trước 19:15.)*

| Thành viên | Vai | Đóng góp |
|---|---|---|
| Ngô Trí Anh | Trưởng nhóm, Data Engineer / QC | Fork repo nhóm, gom ZIP của cả nhóm, chạy `normalize`/`check`/`compare`/`qc`, điền `qc_input_*.yaml` và `qc/qc_form.csv`, gom `submission/`, push và gắn tag `day21-submission`. *(Cần xác nhận lại trước 19:15)* |
| Nguyễn Thái Dương | Annotator A (`g03-c1`) | Gán nhãn video `g03-c1` và 4 ảnh landmark (`c1` + LaPa quay nghiêng), xuất ZIP before/after, sửa lỗi theo review, tổng hợp mục Ca khó cho `report.md`. *(Cần xác nhận lại trước 19:15)* |
| Dũng Nguyễn | Annotator B (`g03-c2`) | Gán nhãn video `g03-c2` và 4 ảnh landmark (`c2` + LaPa bị che), xuất ZIP before/after, sửa lỗi theo review, viết `submission/report.md`. *(Cần xác nhận lại trước 19:15)* |
| Nguyễn Quốc Vương | Annotator C (`g03-c3`) & Reviewer chính | Gán nhãn video `g03-c3` và 4 ảnh landmark (`c3` + LaPa biểu cảm mạnh), xuất ZIP before/after, review flag `c1`/`c2`, phân xử bất đồng `c1`, gộp `qc/review_log.csv`. *(Cần xác nhận lại trước 19:15)* |
| Vũ Văn Thắng | Annotator độc lập (`g03-c1-r2`), Review `c3`, README | Cài CVAT `2.75.0`, tạo 2 task `-r2`, gán độc lập `g03-c1` (480 frame, 22 keyframe) + 3 ảnh landmark (150 điểm), xuất & làm sạch PII 2 ZIP `-r2`, tự kiểm `normalize`/`check`, tổng hợp ca khó `g03-c1`, lập khung review `c3` và soạn `submission/README.md`. *(Phần review flag `c3` chờ `issues.csv` từ nhóm)* |
