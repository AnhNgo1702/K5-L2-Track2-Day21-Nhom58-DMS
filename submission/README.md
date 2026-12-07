# Day 21 — DMS Annotation & Quality Lab (Nhóm 58, gói `day21-g03`)

- **Repo nộp bài:** `AnhNgo1702/K5-L2-Track2-Day21-Nhom58-DMS`, tag `day21-submission`
- **Gói dữ liệu:** `day21-g03` (`driver_id=drv-g03`; clip `g03-c1`, `g03-c2`, `g03-c3`; ảnh LaPa `g03-c1r`, `g03-c2r`, `g03-c3r`)
- **Phiên bản:** `dms_lab 1.1.0`, guideline `dms-lab-v1.1`, Python 3.12
  - CVAT Community của từng thành viên:
    - Ngô Trí Anh: `CVAT chưa gửi`
    - Nguyễn Thái Dương: `CVAT 2.74.1 (Docker, localhost:8080)`
    - Dũng Nguyễn: `CVAT chưa gửi`
    - Nguyễn Quốc Vương: `CVAT chưa gửi`
    - Vũ Văn Thắng: `CVAT 2.75.0 (Docker Compose trên Linux)`

## Nội dung thư mục

| Đường dẫn | Nội dung |
| --- | --- |
| `manifest/` | `clips.csv`, `frame_map.csv` của gói nhóm |
| `exports/before/`, `exports/after/` | 6 ZIP annotations-only mỗi bản (3 state + 3 landmark), đã làm sạch email/tên tài khoản |
| `exports/overlap/` | 2 ZIP `-r2` gán độc lập c1 (Thắng) |
| `normalized/` | output `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` của `check` |
| `qc/review_log.csv` | mọi flag before/after kèm `status`, `decision`, `evidence_ref` |
| `qc/agreement.json` | đồng thuận c1 – c1-r2 |
| `qc/qc_input_*.yaml`, `qc/qc_summary.json`, `qc/qc_form.csv` | tỉ lệ lỗi theo tầng, quyết định Release/Hold/Rework, phiếu QC |
| `report.md` | báo cáo |

## Lệnh `python -m dms_lab` chạy lại kết quả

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
python -m dms_lab qc --form-template qc/qc_form.csv
```

`review_log.csv`, hai file `qc_input_*.yaml` và cột kết quả của `qc_form.csv` được điền từ so sánh `reports/before`
với `reports/after` (flag mất ở after = `fixed`, còn ở after = `confirmed`, flag `EVENT_DURATION` mức review do sự kiện
chạm cuối clip = `false_positive`), cộng các quyết định đã xem tay trên CVAT cho clip c1.

## Bảng đóng góp thành viên

| Thành viên | Vai | Đóng góp |
| --- | --- | --- |
| Ngô Trí Anh | Trưởng nhóm | Fork repo nhóm, phân phối gói đề `g03` cho nhóm, mời thành viên vào repo. |
| Nguyễn Thái Dương | Annotator A (`g03-c1`), gom bài | Gán video `g03-c1` (480 frame, 2 event) và 4 ảnh landmark (3 tổng hợp + LaPa mặt nghiêng); tự kiểm, sửa 3 lỗi video (event 18–33, event 466–479, `asymmetric` 188–193) và lỗi group/face box ở 4 ảnh; phân xử 4 đoạn lệch c1 – c1-r2; sửa các lỗi còn lại của c2/c3 trên bản export after; gom 14 ZIP, chạy `normalize`/`check`/`compare`/`qc`, lập review_log, phiếu QC, `report.md`, README. |
| Dũng Nguyễn | Annotator B (`g03-c2`) | Gán video `g03-c2` (480 frame, event phone 99–128) và 4 ảnh landmark (LaPa bị che); sửa group ở 3 ảnh tổng hợp. |
| Nguyễn Quốc Vương | Annotator C (`g03-c3`) | Gán video `g03-c3` và 4 ảnh landmark (LaPa biểu cảm mạnh). |
| Vũ Văn Thắng | Annotator độc lập (`g03-c1-r2`), README nháp | Cài CVAT 2.75.0, gán độc lập `g03-c1` (480 frame) + 3 ảnh landmark (150 điểm), làm sạch và tự kiểm 2 ZIP `-r2`, soạn khung README. |
