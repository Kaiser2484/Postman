# Báo cáo Thực hành Kiểm thử API với Postman

## 1. Mục tiêu bài thực hành
Bài báo cáo trình bày quá trình tìm hiểu và ứng dụng công cụ Postman trong việc kiểm thử API. Các kỹ năng thực hành bao gồm: khởi tạo request, phân tích cấu trúc HTTP, xác minh luồng dữ liệu trả về và ứng dụng JavaScript để thiết lập kịch bản kiểm thử tự động (Automation Test).

## 2. Môi trường và API thực hành
* **Công cụ sử dụng:** Postman Desktop App.
* **API thực hành:** `https://jsonplaceholder.typicode.com/users` (REST API giả lập dữ liệu người dùng).

## 3. Các bước thực hiện và Hình ảnh minh họa

### 3.1. Khởi tạo và Cấu hình Request
Đã thiết lập một request sử dụng phương thức `GET` trỏ tới đường dẫn API để lấy danh sách người dùng. Request được lưu gọn gàng vào trong một Collection để tiện quản lý.

<img width="712" height="47" alt="Lab6 1" src="https://github.com/user-attachments/assets/4187b13e-09ad-4123-a643-66793ae4f99e" />

### 3.2. Phân tích Kết quả Phản hồi (Response)
Hệ thống máy chủ đã xử lý thành công yêu cầu và trả về mã trạng thái (Status Code) là `200 OK`. Dữ liệu trả về ở phần Body hiển thị đúng cấu trúc JSON gồm danh sách thông tin người dùng.

<img width="713" height="662" alt="Lab6 2" src="https://github.com/user-attachments/assets/99d0b4e2-58ef-4b4a-a485-0ec648dcb69f" />

### 3.3. Xây dựng Kịch bản Kiểm thử tự động (Test Script)
Để tối ưu hóa quá trình kiểm thử, em đã sử dụng thẻ `Tests` và viết một đoạn mã JavaScript đơn giản. Kịch bản này yêu cầu Postman tự động xác minh xem Status Code trả về có đúng là `200` hay không. Kết quả tab `Test Results` hiển thị `PASS`.

<img width="714" height="316" alt="Lab6 3" src="https://github.com/user-attachments/assets/c05641b9-dfc9-448c-8973-c03bedb68fb7" />

### 3.4. Chạy toàn bộ luồng kiểm thử (Collection Runner)
Tính năng Run Collection được sử dụng để thực thi toàn bộ các kịch bản có trong thư mục. Báo cáo tổng hợp cho thấy mọi kịch bản đều vượt qua thành công.

<img width="785" height="391" alt="Lab6 4" src="https://github.com/user-attachments/assets/474b3bcf-d458-47b1-af70-ec42f1e1304e" />

## 4. Kết luận
Qua quá trình thực hành, em đã nắm vững cách sử dụng Postman để giao tiếp với máy chủ thông qua giao thức HTTP. Việc tích hợp các đoạn mã kiểm tra (asserts) trực tiếp vào API mang lại nền tảng vững chắc cho việc học Automation Testing sau này.
