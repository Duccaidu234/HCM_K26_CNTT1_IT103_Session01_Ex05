# HCM_K26_CNTT1_IT103_Session01_Ex05

## 1. Sơ đồ User Flow (FigJam)

### Quy ước 4 ký hiệu chuẩn

* **Oval**: Điểm bắt đầu / kết thúc luồng người dùng.

* **Hình chữ nhật**: Màn hình, thao tác người dùng hoặc bước xử lý của hệ thống.

* **Hình thoi**: Điểm kiểm tra điều kiện và rẽ nhánh logic.

* **Mũi tên**: Luồng điều hướng và nhãn điều kiện rẽ nhánh.

### Cấu trúc luồng xử lý hoàn chỉnh

1. **\[Oval\] Bắt đầu** $\rightarrow$ **\[Hình chữ nhật\] Xem chi tiết đơn hàng & Bấm "Đổi địa chỉ"**

2. **\[Hình thoi\] Tài xế đã lấy hàng chưa?**

   * **Nhánh `Rồi`**: **\[Hình chữ nhật\] Khóa nút đổi địa chỉ & gợi ý liên hệ tài xế / tổng đài** $\rightarrow$ **\[Oval\] Kết thúc**

   * **Nhánh `Chưa`** *(Đơn đang ở trạng thái: Chờ quán xác nhận hoặc Quán đang chuẩn bị)*: **\[Hình chữ nhật\] Màn hình Nhập địa chỉ mới (có nút Hủy / Quay lại)**

3. **Từ \[Hình chữ nhật\] Màn hình Nhập địa chỉ mới**:

   * **Nhánh `Hủy / Quay lại` (Heuristic #3)**: **\[Hình chữ nhật\] Giữ nguyên địa chỉ cũ** $\rightarrow$ **\[Oval\] Kết thúc**

   * **Nhánh `Xác nhận địa chỉ`**: **\[Hình thoi\] Khoảng cách từ quán** $\le 5$ **km?**

4. **Từ \[Hình thoi\] Khoảng cách từ quán** $\le 5$ **km?**:

   * **Nhánh `Có`**: **\[Hình chữ nhật\] Cập nhật địa chỉ mới** $\rightarrow$ **\[Hình chữ nhật\] Hiển thị "Cập nhật thành công"** $\rightarrow$ **\[Oval\] Kết thúc**

   * **Nhánh `Không`**: **\[Hình chữ nhật\] Hiển thị thông báo lỗi (khoảng cách 7,2 km > 5 km & gợi ý chọn lại)** $\rightarrow$ **Mũi tên quay lại \[Hình chữ nhật\] Màn hình Nhập địa chỉ mới**

## 2. Khung Ghi chú

### Bước 1: 3 điểm hạn chế của sơ đồ cũ

1. **Không kiểm tra trạng thái đơn hàng**: Cho phép người dùng bấm đổi địa chỉ bất kể tài xế đã nhận đồ và đang đi giao hay chưa, dễ gây sai lệch vận hành.

2. **Thiếu nút quay lại / lối thoát (Heuristic #3)**: Ở màn hình nhập địa chỉ mới, người dùng không có nút Hủy/Quay lại để giữ nguyên địa chỉ cũ nếu đổi ý.

3. **Nhánh báo lỗi bị cụt (Heuristic #9)**: Khi địa chỉ vượt quá 5 km, hệ thống chỉ hiển thị thông báo cụt ngủn và dừng hẳn, không giải thích giới hạn khoảng cách và không có lối quay lại nhập lại.

### Bước 2: Nguyên tắc thiết kế lại trên FigJam

* **Heuristic #5 (Phòng ngừa lỗi từ sớm)**: Thêm hình thoi kiểm tra trạng thái lấy hàng của tài xế trước khi cho đổi địa chỉ và kiểm tra bán kính giao hàng $\le 5$ km tính từ quán.

* **Heuristic #3 (Lối thoát khẩn cấp / Nút quay lại)**: Bổ sung nhánh **Hủy / Quay lại** ở màn hình nhập địa chỉ để giữ nguyên địa chỉ cũ, đồng thời nối mũi tên quay lại ô nhập địa chỉ từ bước thông báo lỗi.

* **Chuẩn hóa ký hiệu**: Sử dụng đúng 4 ký hiệu chuẩn (Oval, Hình chữ nhật, Hình thoi, Mũi tên) và gắn nhãn rõ ràng trên tất cả mũi tên rẽ nhánh.

### Bước 3: Thông báo lỗi khi địa chỉ mới cách 7,2 km (Heuristic #9)

* **Nội dung thông báo**: `Cách 7,2 km, vượt bán kính 5 km. Hãy chọn địa chỉ gần hơn.`

* **Số ký tự đã đếm**: **58 ký tự** (đã bao gồm khoảng trắng và dấu câu; đạt yêu cầu $\le 80$ ký tự).

## 3. Thông tin nộp bài

* **Tên file / khung FigJam**: `[Tên Lớp]_IT103_Session01_Ex05`

* **Link FigJam (quyền xem công khai)**: `[Dán 01 link FigJam tại đây]`