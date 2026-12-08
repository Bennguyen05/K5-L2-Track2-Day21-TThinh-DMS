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

## Giới hạn về dữ liệu `before` (cần đọc khi chấm)

Nhóm không có đủ export trước khi sửa cho cả 3 clip. Tình trạng từng phần:

- **c3 (C):** `exports/before` là export thật, lấy trước khi sửa nhãn. Lượt này có 6 cờ mức error (4 `BAD_GROUP`, 2 `EVENT_STATE_CONFLICT`).
- **c1 (A):** hai ZIP lượt đầu đã bị xóa trên máy A sau khi kiểm tra. Hai file `day21-g03-state-g03-c1.zip` và `day21-g03-landmark-g03-c1.zip` trong `exports/before` **không phải export gốc của lượt đầu**. Nhóm kiểm thấy ZIP landmark trùng từng byte với bản cuối, ZIP state chỉ khác `yawn_event` ở đoạn ngáp 126–154 (29 frame). Chạy `check` trên chúng chỉ cho 1 cờ error và 1 cờ review, không khớp ghi nhận cục bộ của A về lượt đầu (4 cờ error, 1 cờ review, gồm hai cờ thiếu thông tin tài xế). Cách tạo hai file này do A xác nhận. Con số lượt đầu của c1 trong báo cáo này chỉ dựa trên ghi nhận cục bộ của A, không tái lập được từ ZIP.
- **c2 và bản gán độc lập c1 (B):** export trước khi sửa đã bị xóa, nên không có lượt `before` cho c2 và `-r2`. Chỉ có bản sau cùng. Đồng thuận c1 (`qc/agreement.json`) tính trên bản sau cùng của cả hai người.

Hệ quả: số liệu trước/sau của nhóm chỉ đầy đủ cho c3. Với c1 chỉ dùng được như tham khảo, với c2 không có lượt trước. Tỉ lệ lỗi trước/sau không đại diện cho toàn nhóm và không nên diễn giải như mức cải thiện của quy trình review.

## Kết quả toàn nhóm (do C tổng hợp)

### Trước và sau khi sửa

| Lượt | Phạm vi | Cờ error | Cờ review |
|---|---|---:|---:|
| Trước khi sửa (`reports/before`) | c1 (bản dựng lại) và c3, không có c2 | 7 | 1 |
| Sau khi sửa (`reports/after`) | cả 3 clip, 12 ảnh | 0 | 3 |

Lượt trước có 7 cờ error: 4 `BAD_GROUP` (cả 4 ảnh landmark của c3 chưa gộp group), 2 `EVENT_STATE_CONFLICT` (c3: ngáp frame 55–84 và nhắm mắt cuối clip 472–479 để `false`) và 1 `EVENT_DURATION` (c1: ngáp 126–154 chỉ 29 frame nhưng để `true`). Cả 7 đã sửa trên CVAT. Lượt sau còn 3 cờ review đều đã có quyết định trong `qc/review_log.csv`: hai đoạn nhắm mắt chạm biên clip (c1 frame 466–479, c3 frame 472–479, ghi `pending` theo guideline 4.2) và ảnh `g03-c3_f00178.png` có mắt trái bị tay che nên `mattrai` đang `occluded` kèm `hand`. Cả ba được xếp `false_positive` vì nhãn đúng guideline.

Một lỗi thật khác do review phát hiện: ảnh `g03-c3_f00319.png` có khẩu trang che kín miệng nhưng điểm P30 (`moingoai`) và P42 (`moitrong`) còn `visible`. C đặt hai điểm này về `outside` kèm `visibility_reason=mask` và export lại. Hai cờ này chỉ có ở một lượt export trung gian, không còn trong `reports/before` hay `reports/after` cuối, nên `review_log.csv` giữ chúng như bằng chứng sửa lỗi.

### Ca khó của c3

- **Mắt trái bị tay che, frame 174–192:** `eye_left=occluded`, `eye=occluded`, `review_reason=occlusion`, `eyes_closed_event=unknown`. Ảnh landmark tương ứng `f00178`: cụm `mattrai` giữ `occluded` kèm `hand`, vì hình mắt suy ra được từ gọng kính tròn.
- **Kính râm, frame 228–254:** cả hai mắt `unknown` với `review_reason=occlusion`, `eyes_closed_event=unknown`. Ảnh `f00233`: tròng đen kín nên các điểm mắt đặt `outside` kèm `visibility_reason=sunglasses`, không đoán vị trí.
- **Khẩu trang, frame 296–329 và 360–394:** `mouth=occluded` ở đoạn đầu và `mouth=unknown` ở đoạn sau, cả hai kèm `review_reason=occlusion` và `yawn_event=unknown`. Ảnh `f00319`: toàn bộ điểm môi `outside` kèm `mask`.
- **Nhắm mắt 15 frame, frame 125–139:** `eye=closed` nhưng 15 frame chưa tới ngưỡng 16 nên `eyes_closed_event=false`.
- **Ngáp frame 55–84:** đúng 30 frame, đạt ngưỡng, `yawn_event=true`.
- **Ảnh LaPa `g03-c3r` (há miệng, biểu cảm mạnh):** chỉ gán mặt được chỉ định, `face_uid=g03-c3r-drv`, vị trí điểm không được tự đánh giá.

### Đồng thuận c1 và phân xử

`compare --intersect` giữa bản của A và bản độc lập của B (`qc/agreement.json`): event TP=1, FP=0, FN=0 (F1=1,0); 480 frame state có tỉ lệ sai khác 0%; landmark 150 điểm có 0 điểm lệch, NME ≈ 0,0068. Hai bản không có bất đồng cần phân xử. Mức đồng thuận cao này có thể do clip tổng hợp có trạng thái rõ. B cần xác nhận đã gán bản độc lập mà không xem nhãn của A.

### Quyết định QC

Mẫu số tính riêng theo từng tầng, không cộng với nhau. Lỗi event chỉ đếm ở tầng event, không đếm lại ở tầng frame state.

| Tầng | Trước: lỗi / mẫu | Sau: lỗi / mẫu |
|---|---:|---:|
| Frame state | 0 / 960 | 0 / 1440 |
| Điểm landmark | 200 / 400 (50%) | 0 / 600 (0%) |
| Event | 3 / 5 (60%) | 0 / 5 (0%) |

Lỗi landmark lượt trước tính cả 4 ảnh c3 × 50 điểm vì 7 skeleton chưa vào group. Lỗi event lượt trước gồm ngáp c1 29 frame bị đặt `true`, ngáp c3 và nhắm mắt c3 cuối clip bị bỏ sót.

- **Lượt trước: Rework (batch)**, vì tầng landmark và tầng event vượt 10%.
- **Lượt sau: Release**, vì mọi tầng ≤ 5%, không có lỗi nghiêm trọng chưa phân xử và đã review xong.

Quyết định này chỉ áp dụng cho mẫu đã kiểm, không phải kết luận về sản phẩm. `reference_ok=true` dựa vào việc không có bất đồng ở c1 và cần B xác nhận.

### Giới hạn bổ sung

- Tầng frame state bằng 0 lỗi nghĩa là chưa có lỗi đã xác nhận. `check` không đo độ chính xác (`accuracy: not_evaluated`), và nhóm không đối chiếu với gold nên không biết tỉ lệ nhãn đúng thật.
- Vị trí điểm landmark chỉ được so giữa hai người gán ở c1. Các ảnh còn lại chưa có đối chiếu độc lập.
- Cách đặt trạng thái khi bị che chưa nhất quán trong c3: mắt sau kính râm dùng `unknown` còn mắt bị tay che dùng `occluded`; miệng dưới khẩu trang dùng cả `occluded` lẫn `unknown`. Guideline chưa nêu rõ khi nào dùng giá trị nào, nên nhóm cần thống nhất hoặc hỏi giảng viên, và đáp án của giảng viên có thể khác.
- Mục B3 (biên sự kiện trong 3 frame) và B4 (event bị bỏ sót hoặc thừa) trong `qc/qc_form.csv` chưa được người xem lại từng clip, nên để trống. Số liệu `before` của nhóm chỉ đầy đủ cho c3 (xem mục giới hạn dữ liệu `before` ở trên).
