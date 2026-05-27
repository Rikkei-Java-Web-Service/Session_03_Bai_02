# Bài tập 2: HTTP Request / Response và các thành phần

## Yêu cầu và Giải đáp

### 1. Liệt kê các thành phần có trong HTTP Request trên (method, URL, headers, body). Giải thích ý nghĩa từng header.
*   **Method (Phương thức)**: `POST`
*   **URL (Đường dẫn)**: `/api/sanpham`
*   **HTTP Version**: `HTTP/1.1`
*   **Headers (Tiêu đề)**:
    *   `Host: example.com`: Chỉ định tên miền (domain name) của máy chủ (server) đang được yêu cầu.
    *   `Content-Type: application/json`: Định nghĩa kiểu phương tiện (media type) của dữ liệu được gửi trong Body của request. Ở đây là định dạng JSON.
    *   `Authorization: Bearer abc123`: Chứa thông tin xác thực (token) để server xác minh quyền truy cập của client. Trong trường hợp này là sử dụng chuẩn Bearer Token.
    *   `Content-Length: 48`: Cho biết kích thước của phần Body được gửi kèm trong request, tính bằng byte (ở đây là 48 bytes).
*   **Body (Nội dung)**: `{"ten":"Laptop","gia":15000000,"tonkho":10}`

### 2. Liệt kê các thành phần có trong HTTP Response. Mã trạng thái 201 Created thuộc nhóm nào (1xx, 2xx, ...)? Nêu ý nghĩa.
*   **HTTP Version**: `HTTP/1.1`
*   **Status Code & Message (Mã trạng thái và Thông điệp)**: `201 Created`
*   **Headers (Tiêu đề)**:
    *   `Date: Mon, 10 Apr 2025 07:30:00 GMT`: Ngày giờ máy chủ tạo ra response.
    *   `Content-Type: application/json`: Kiểu phương tiện của dữ liệu được trả về trong Body (định dạng JSON).
    *   `Location: /api/sanpham/101`: Cung cấp đường dẫn (URI) tới tài nguyên vừa mới được tạo thành công trên server.
*   **Body (Nội dung)**: `{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}`

*   **Về mã trạng thái 201 Created**: 
    *   Thuộc nhóm: **2xx (Success - Thành công)**.
    *   Ý nghĩa: Yêu cầu đã được thực hiện thành công và dẫn đến kết quả là một tài nguyên mới (resource) đã được tạo ra (ở đây là sản phẩm mới với ID 101).

### 3. Nếu client gửi request GET /api/sanpham/999 nhưng sản phẩm không tồn tại, mã trạng thái HTTP nào sẽ được trả về? Giải thích.
*   Mã trạng thái được trả về là: **404 Not Found**.
*   **Giải thích**: Mã lỗi nhóm 4xx chỉ ra lỗi từ phía Client. Cụ thể, mã `404 Not Found` báo cho client biết rằng server có thể giao tiếp, nhưng không thể tìm thấy tài nguyên mà client yêu cầu (tức là không tìm thấy sản phẩm nào có ID là 999 trong cơ sở dữ liệu).

### 4. Khi server gặp lỗi xử lý không xác định, mã trạng thái nào thuộc nhóm 5xx sẽ được dùng?
*   Mã trạng thái được dùng là: **500 Internal Server Error**.
*   **Giải thích**: Mã lỗi nhóm 5xx cho biết máy chủ nhận thức được rằng nó đã gặp lỗi hoặc không thể thực hiện yêu cầu. `500 Internal Server Error` là một thông báo lỗi chung, được trả về khi máy chủ gặp phải một tình trạng không mong muốn ngăn cản nó hoàn thành yêu cầu (ví dụ: lỗi code chưa bắt (unhandled exception), cấu hình sai, không kết nối được database, v.v...).
