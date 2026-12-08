# Day 21 · DMS · Nhóm g03

## Phiên bản

Phần A được thực hiện với CVAT 2.81.0, toolkit `dms_lab` 1.1.0, guideline `dms-lab-v1.1` và Python 3.13.0. Preflight xác nhận đăng nhập và hai định dạng export CVAT 1.1. Máy B dùng CVAT 2.74.1, `dms_lab` 1.1.0, guideline `dms-lab-v1.1` và Python 3.12.10. Máy C dùng CVAT 2.84.0 (chạy từ thư mục `cvat` v2.84.0, C cần xác nhận lại bằng `docker ps`), `dms_lab` 1.1.0, guideline `dms-lab-v1.1` và Python 3.13.5.

## Chạy lại

Chạy từ gốc repo. Sau khi cài dependencies và giải nén gói g03, từng thành viên kiểm tra môi trường và tạo task của mình. Dưới đây là các lệnh cho A và B.

```powershell
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# Thành viên A (c1)
python -m dms_lab create-tasks --clips c1
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab export --out exports/before
# Sau khi review, sửa và Save trên CVAT
python -m dms_lab export --out exports/after

# Thành viên B (c2 + bản gán độc lập c1-r2)
python -m dms_lab create-tasks --clips c2 --apply
python -m dms_lab create-tasks --clips c1 --replica 2 --apply
python -m dms_lab export --out exports/before
python -m dms_lab export --replica 2 --out exports/overlap
```

## Các bản ZIP dùng để chấm

- `submission/exports/before/` có 4 ZIP của c1 và c3. ZIP c1 là lượt xuất trung gian sau một số sửa đổi. ZIP c3 là lượt xuất trước khi sửa.
- `submission/exports/after/` có 6 ZIP cuối của c1, c2 và c3.
- `submission/exports/overlap/` chứa bản c1 gán độc lập của B.

Hai bộ ZIP c1 trong bài nộp trùng SHA-256 với các bản làm sạch trên máy A ở `exports/before_clean/` và `exports/after_clean/`. Kiểm tra riêng c1 cho **1 error, 1 review** ở `before` và **0 error, 1 review** ở `after`. Xem [báo cáo](report.md) để đối chiếu số liệu và phạm vi kiểm tra của cả nhóm.

Các lệnh dưới đây chạy lại chuẩn hóa, kiểm tra, đo đồng thuận và quyết định QC từ bộ ZIP đã gom.

```powershell
python -m dms_lab normalize --input submission/exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input submission/exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input submission/exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out qc/qc_summary.json
```

Lệnh `qc` dùng hai YAML số liệu do C lập từ kết quả review. Quy trình chạy lại cần gói dữ liệu tại `data/` để toolkit truy cập manifest và frame map theo cấu hình mặc định.

## Đóng góp

| Thành viên | Đóng góp |
|---|---|
| A | Gán video c1 và 4 ảnh landmark, sửa nhãn sau khi xem cờ QC, kiểm tra lại export và viết báo cáo cùng README. |
| B | Gán video c2 và 4 ảnh landmark (gồm ảnh thật LaPa `g03-c2r`), gán độc lập c1 (`-r2`: video + 3 ảnh tổng hợp), làm sạch thông tin tài khoản trong ZIP, đối chiếu đồng thuận/phân xử c1, rà soát phiếu `qc_form.csv`, bỏ tên thật trong `review_log.csv` và hoàn thiện phần B trong `report.md`. |
| C | Gán video c3 và 4 ảnh landmark (3 ảnh tổng hợp, 1 ảnh LaPa), sửa 6 lỗi mức error sau lượt `check` đầu, gom ZIP của cả nhóm, làm sạch tên tài khoản và email trong ZIP của C, chạy `normalize`, `check` và `compare`, lập `review_log.csv`, `qc_form.csv`, hai tệp số liệu QC và `qc_summary.json`. |

## Lượt gom và QC của C

C gom ZIP của A, B và C vào `exports/before`, `exports/after`, `exports/overlap`, rồi chạy lại từ đúng các ZIP đã làm sạch (ZIP của C đã bỏ tên tài khoản và email trong `<owner>`; bản gốc nằm ngoài Git). `exports/before` có c1 (bản xuất trung gian) và c3, xem mục giới hạn trong `report.md`.

```powershell
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```
