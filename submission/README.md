# Day 21 · DMS · Nhóm g03

## Phiên bản

Phần A được thực hiện với CVAT 2.81.0, toolkit `dms_lab` 1.1.0, guideline `dms-lab-v1.1` và Python 3.13.0. Preflight xác nhận đăng nhập và hai định dạng export CVAT 1.1. Phiên bản máy B/C chờ xác nhận.

## Chạy lại

Chạy từ gốc repo. Sau khi cài dependencies và giải nén gói g03, người gán có thể kiểm tra môi trường và tạo task của mình. Dưới đây là các lệnh cho A.

```powershell
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab create-tasks --clips c1
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab export --out exports/before
# Sau khi review, sửa và Save trên CVAT
python -m dms_lab export --out exports/after
```

Khi C đã gom các ZIP chỉ chứa nhãn và làm sạch thông tin tài khoản, có thể chạy lại chuẩn hóa và QC từ thư mục bài nộp. Lượt before cần dùng ZIP xuất trước khi sửa. Đo đồng thuận và quyết định QC toàn nhóm sẽ được bổ sung khi B/C hoàn tất.

```powershell
python -m dms_lab normalize --input submission/exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input submission/exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input submission/exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

Lệnh `qc` dùng hai YAML số liệu do C lập từ kết quả review. Quy trình chạy lại cần gói dữ liệu tại `data/` để toolkit truy cập manifest và frame map theo cấu hình mặc định.

## Đóng góp

| Thành viên | Đóng góp |
|---|---|
| A | Gán video c1 và 4 ảnh landmark, sửa nhãn sau khi xem cờ QC, kiểm tra lại export và viết báo cáo cùng README. |
| B | Phần được giao gồm gán c2, gán độc lập c1 (`-r2`) và phân xử bất đồng. Chờ B xác nhận phần đã làm. |
| C | Phần được giao gồm gán c3, gom ZIP, chuẩn hóa, kiểm tra, đo đồng thuận và tổng hợp QC. Chờ C xác nhận phần đã làm. |
