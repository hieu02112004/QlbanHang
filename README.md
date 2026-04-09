# Quản Lý Bán Hàng (QlbanHang)

Ứng dụng Flutter quản lý bán hàng đơn giản, cho phép xem danh sách sản phẩm từ API, theo dõi thống kê doanh thu và thông tin cửa hàng.

## 🚀 Tính năng chính

*   **Trang Chào mừng:** Giao diện bắt đầu hiện đại với hiệu ứng Gradient.
*   **Danh sách Sản phẩm:** Hiển thị sản phẩm thực tế lấy từ API `dummyjson.com`.
    *   Xem chi tiết sản phẩm (tên, mô tả) qua Bottom Sheet.
    *   Hỗ trợ làm mới danh sách (Pull to Refresh).
*   **Thống kê Tổng quan:** Theo dõi doanh thu, đơn hàng, số lượng sản phẩm và khách hàng (Dữ liệu mẫu).
*   **Hoạt động Gần đây:** Danh sách các đơn hàng mới nhất.
*   **Thông tin Cửa hàng:** Hiển thị địa chỉ, hotline, email và thông tin chủ sở hữu.
*   **Giao diện:** Sử dụng Material 3, hỗ trợ Drawer menu và Bottom Navigation.

## 🛠 Công nghệ sử dụng

*   **Framework:** Flutter (Dart)
*   **Thư viện chính:**
    *   `http`: Kết nối và lấy dữ liệu từ API.
    *   `intl`: (Nếu có) Định dạng tiền tệ/ngày tháng.
*   **API nguồn:** [DummyJSON](https://dummyjson.com/products)

## 📥 Hướng dẫn cài đặt và chạy ứng dụng

### 1. Yêu cầu hệ thống
*   Đã cài đặt [Flutter SDK](https://docs.flutter.dev/get-started/install).
*   Đã cài đặt Android Studio hoặc VS Code có plugin Flutter/Dart.
*   Thiết bị giả lập (Emulator) hoặc thiết bị thật đã bật gỡ lỗi USB.

### 2. Các bước thực hiện

1.  **Clone dự án:**
    ```bash
    git clone https://github.com/hieu02112004/QlbanHang.git
    cd QlbanHang
    ```

2.  **Cài đặt các gói phụ thuộc (Dependencies):**
    ```bash
    flutter pub get
    ```

3.  **Chạy ứng dụng:**
    ```bash
    flutter run
    ```

## 📖 Cách sử dụng

1.  **Khởi động:** Nhấn nút **"BẮT ĐẦU NGAY"** tại trang Welcome để vào menu chính.
2.  **Xem sản phẩm:** Tại tab "Sản phẩm", bạn có thể lướt xem danh sách. Nhấn vào từng sản phẩm để xem mô tả chi tiết.
3.  **Xem thống kê:** Chuyển sang tab "Thống kê" hoặc chọn từ Menu Drawer để xem báo cáo doanh thu.
4.  **Thông tin cửa hàng:** Mở Menu Drawer (biểu tượng 3 gạch góc trái trên) và chọn "Giới thiệu cửa hàng".

## 👤 Thông tin tác giả

*   **Chủ cửa hàng:** Bùi Minh Hiếu
*   **GitHub:** [hieu02112004](https://github.com/hieu02112004)
*   **Hotline:** 0349.901.104
*   **Email:** support@qlbanhang.vn

---
*Dự án được tạo cho mục đích học tập và quản lý bán hàng cơ bản.*
