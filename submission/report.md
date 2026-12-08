# Báo cáo Day 21 · Nhóm g03

Phần dưới đây ghi kết quả đã kiểm chứng của A trên video `g03-c1` và 4 ảnh landmark đi kèm. Kết quả phân xử bản gán độc lập và quyết định QC toàn nhóm đang chờ B và C.

## Ca khó và cách xử lý

- **Mắt nhắm ở frame 71–85.** Đoạn có 15 frame ở 30 fps. Hai mắt hé tại frame 70 và bản xuất ghi mắt hé lại tại frame 86. Bản cuối giữ `eye=closed` trong đoạn nhắm và đặt `eyes_closed_event=false` vì sự kiện yêu cầu tối thiểu 16 frame.
- **Ngáp ở frame 126–154.** Bản cuối giữ `mouth=yawn` và đặt `yawn_event=false` trên cả 29 frame. Ngưỡng sự kiện là 30 frame.
- **Mắt bất đối xứng ở frame 188–193.** Đánh dấu `can_review=true` với lý do `asymmetric`. B có thể đối chiếu đoạn này với bản gán độc lập khi phân xử.
- **Mắt nhắm ở frame 466–479.** Đoạn 14 frame chạm cuối clip, được giữ `eyes_closed_event=true` cùng `review_reason=partial_event`. Công cụ ghi `pending` và còn một cờ review về thời lượng.
- Bản cuối có `driver_id=drv-g03` trên track video và `role=driver` trên box mặt ảnh LaPa `g03-c1r`. Hai cờ thiếu thông tin tài xế đã hết sau khi xuất lại.

## Kết quả kiểm tra của A

| Chỉ số | Lượt trước khi sửa | Lượt cuối |
|---|---:|---:|
| Frame state chuẩn hóa | 480 | 480 |
| Điểm landmark chuẩn hóa | 200 | 200 |
| Mặt trong task landmark | 4 | 4 |
| Blocker | 0 | 0 |
| Cờ mức error | 4 | 0 |
| Cờ mức review | 1 | 1 |

Số liệu lượt đầu lấy từ báo cáo kiểm tra cục bộ còn lưu. Hai ZIP lượt đầu trên máy A đã bị xóa sau khi kiểm tra. C cần xác nhận bản sao đã nhận trước khi sửa. Nếu không tìm lại được, ghi rõ ảnh hưởng tới khả năng tái lập kết quả lượt đầu.

## Phân xử, quyết định QC và giới hạn

B cần xác nhận các bất đồng giữa bản A và bản c1 độc lập và ghi quyết định kèm frame hoặc tên ảnh. C bổ sung `agreement.json`, số lỗi đã xác nhận và mẫu số riêng cho frame state, điểm landmark và event, rồi ghi quyết định Release / Hold / Rework của nhóm theo kết quả QC.

Kiểm tra trên máy A chỉ bao phủ c1 và 4 ảnh tương ứng. Số cờ tự động phản ánh các trường hợp cần xem theo luật. Độ chính xác vị trí landmark, mức đồng thuận và tỉ lệ lỗi toàn nhóm cần kết quả review và đối chiếu bổ sung.
