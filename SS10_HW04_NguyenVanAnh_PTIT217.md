1. Prompt thiết kế cho Antigravity
   Bạn là một Senior Solution Architect và System Analyst có hơn 10 năm kinh nghiệm trong thiết kế kiến trúc hệ thống, xây dựng tài liệu SRS theo chuẩn IEEE 830 và tối ưu hiệu năng cho các hệ thống Spring Boot sử dụng MySQL, JWT Authentication.

## Vai trò (Role)

Đóng vai một Senior System Analyst chịu trách nhiệm xây dựng phần Non-Functional Requirements (NFR) cho dự án Guai-api (Shop AI).

## Mục tiêu (Objective)

Phân tích kiến trúc hiện tại của hệ thống đã được Antigravity index và xây dựng tài liệu Non-Functional Requirements với các tiêu chuẩn kỹ thuật có thể sử dụng trực tiếp trong tài liệu SRS.

## Ngữ cảnh (Context)

Tên hệ thống:
Guai-api (Shop AI)

Công nghệ sử dụng:

- Java Spring Boot
- MySQL
- JWT Authentication
- RBAC
- RESTful API

Hệ thống phục vụ:

- Khách hàng
- Nhân viên
- Quản trị viên

Yêu cầu:
Hệ thống phải chịu được lưu lượng truy cập lớn trong các chương trình khuyến mãi, Flash Sale và các sự kiện có nhiều người dùng đồng thời.

## Ràng buộc (Constraints)

Hãy đặc tả đầy đủ các yêu cầu phi chức năng cho các nhóm sau:

### 1. Response Time

Đưa ra chỉ tiêu kỹ thuật cho các API tra cứu sản phẩm như:

- GET /products
- GET /products/{id}
- GET /categories

Bao gồm:

- Thời gian phản hồi trung bình
- Thời gian phản hồi tối đa
- Mục tiêu SLA
- Điều kiện đo kiểm

### 2. Database Performance

Phân tích MySQL và đề xuất:

- Các cột cần Index
- Composite Index nếu cần
- Tránh Full Table Scan
- Tối ưu JOIN
- Tối ưu ORDER BY
- Chiến lược phân trang (Pagination)
- Khuyến nghị sử dụng EXPLAIN để kiểm tra kế hoạch thực thi

### 3. JWT Security & Performance

Đặc tả:

- Thời gian cấp JWT
- Thời gian xác thực JWT
- Độ trễ tối đa
- Thuật toán ký
- Thời gian hết hạn Access Token
- Refresh Token
- Cơ chế thu hồi Token (Token Revocation)
- Xử lý Token Expired
- HTTPS bắt buộc
- Authorization Header
- Không lưu JWT trong URL
- Ghi Security Log khi xác thực thất bại

## Định dạng đầu ra

Xuất kết quả dưới dạng Markdown Table.

Các cột bao gồm:

| NFR ID | Category | Requirement | Technical Specification | Acceptance Criteria |
2. Tài liệu NFR do AI sinh ra
# Non-Functional Requirements (NFR)

| NFR ID | Category | Requirement | Technical Specification | Acceptance Criteria |
|--------|----------|-------------|-------------------------|--------------------|
| NFR-001 | Response Time | Thời gian phản hồi API danh sách sản phẩm | Thời gian phản hồi trung bình ≤ 300 ms | 95% request hoàn thành trong ≤ 300 ms |
| NFR-002 | Response Time | Thời gian phản hồi API chi tiết sản phẩm | Thời gian phản hồi tối đa ≤ 500 ms | 99% request hoàn thành trong ≤ 500 ms |
| NFR-003 | Response Time | API tra cứu danh mục sản phẩm | Response Time ≤ 200 ms | Đạt SLA ≥ 99.9% |
| NFR-004 | Response Time | Khả năng xử lý đồng thời | Hỗ trợ tối thiểu 1.000 request đồng thời | Không vượt quá Response Time đã quy định |
| NFR-005 | Database Performance | Tạo Index cho Product ID | Index trên cột `product_id` | Truy vấn theo ID không thực hiện Full Table Scan |
| NFR-006 | Database Performance | Tối ưu tìm kiếm theo tên sản phẩm | Index trên cột `product_name` | Thời gian tìm kiếm ≤ 300 ms |
| NFR-007 | Database Performance | Composite Index | Composite Index (`category_id`, `status`) | Tăng tốc truy vấn lọc theo danh mục và trạng thái |
| NFR-008 | Database Performance | Tối ưu phân trang | Sử dụng `LIMIT` và `OFFSET` hoặc Keyset Pagination | Không tải toàn bộ dữ liệu vào bộ nhớ |
| NFR-009 | Database Performance | Kiểm tra kế hoạch thực thi | Sử dụng lệnh `EXPLAIN` trước khi triển khai truy vấn | Không xuất hiện Full Table Scan trong các truy vấn chính |
| NFR-010 | Database Performance | Tối ưu JOIN | Chỉ JOIN các bảng cần thiết và có Index phù hợp | Thời gian JOIN đáp ứng SLA hệ thống |
| NFR-011 | JWT Security | Thời gian cấp JWT | JWT được tạo trong ≤ 100 ms | 99% yêu cầu đăng nhập đạt thời gian quy định |
| NFR-012 | JWT Security | Thời gian xác thực JWT | JWT được xác thực trong ≤ 50 ms | 99% request xác thực thành công trong thời gian yêu cầu |
| NFR-013 | JWT Security | Thuật toán ký | Sử dụng HS256 hoặc RS256 | Token không bị giả mạo |
| NFR-014 | JWT Security | Access Token | Thời gian hết hạn từ 15–30 phút | Token tự động hết hiệu lực sau thời gian quy định |
| NFR-015 | JWT Security | Refresh Token | Thời gian hết hạn từ 7–30 ngày | Có thể cấp Access Token mới khi Refresh Token còn hiệu lực |
| NFR-016 | JWT Security | Token Revocation | Hỗ trợ thu hồi Token khi đăng xuất hoặc khóa tài khoản | Token bị thu hồi không thể sử dụng lại |
| NFR-017 | JWT Security | Token Expired | API trả về HTTP 401 Unauthorized khi Token hết hạn | Người dùng phải đăng nhập lại hoặc làm mới Token |
| NFR-018 | JWT Security | Truyền Token | JWT chỉ được gửi qua HTTP Header (`Authorization: Bearer <token>`) | Không truyền Token qua URL |
| NFR-019 | JWT Security | Bảo mật truyền tải | Toàn bộ API bắt buộc sử dụng HTTPS/TLS 1.2 trở lên | Không chấp nhận kết nối HTTP |
| NFR-020 | JWT Security | Security Logging | Ghi log mọi lần xác thực thất bại, Token không hợp lệ hoặc hết hạn | Nhật ký đầy đủ p