# TASK 2 — XÂY WEBSITE BÁN HÀNG

## A. Phạm vi sản phẩm

Đã xây dựng một trang sản phẩm cơ bản đáp ứng được với yêu cầu:

## B. Yêu cầu báo cáo

### B1. Tổng quan hệ thống

1,Website này của tôi phục vụ Guest(Người chưa đăng nhập),User(Người dùng đã đăng nhập) và Admin(Quản trị viên).Website này đã có toàn bộ các chức năng mà ở phần A đã yêu cầu,còn về các chức năng chưa có thì so với một website bán hàng tôi còn thiếu Quên mật khẩu,Cổng thanh toán thật,Đánh giá sản phẩm.

Frontend sử dụng HTML,CSS và JS,còn backend thì sử dụng Node.js,cơ sở dữ liệu thì sử dụng SQLite tích hợp sẵn note:sqlite

Cách triển khai:Chạy trực tiếp trên máy chủ bằng `npm start` (node server.js) lắng nghe cổng 3000 để kết nối tới `http://localhost:3000/`.Làm vậy giúp cho chương trình trở nên gọn nhẹ mà không cần phải phụ thuộc vào các thư viện và SQL ngoài nhưng vẫn đảm bảo nghiệp vụ cần thiết.

2,Mô hình các thành phần mà tôi vẽ:

<img width="2214" height="416" alt="image" src="https://github.com/user-attachments/assets/0517fcef-ecef-4758-8967-548e63fdb650" />

Kết nối giữa các thành phần:

Trình duyệt ↔ Ứng dụng web: kết nối qua mạng bằng giao thức HTTP ở cổng 3000 (tải file HTML/CSS/JS/SVG tĩnh và gọi API JSON kèm cookie phiên minishop_sid).

Ứng dụng web ↔ Database: kết nối trực tiếp trong cùng tiến trình Node.js thông qua DatabaseSync đọc/ghi thẳng lên tệp cục bộ data/shop.db (không đi qua cổng mạng TCP).

3,
| Đường dẫn | Mục đích | Ai được sử dụng |
| --- | --- | --- |
| `/` | Trang cửa hàng: xem sản phẩm đang bán, chi tiết sản phẩm, mở giỏ hàng | Tất cả (Guest, User, Admin) |
| `/?q=...&category=...` | Tìm kiếm theo từ khóa và lọc sản phẩm theo danh mục (đồng bộ URL) | Tất cả (Guest, User, Admin) |
| `/login` | Trang đăng nhập (hỗ trợ `?redirect=...`, tự chuyển hướng sau khi đăng nhập) | Khách chưa đăng nhập |
| `/register` | Trang đăng ký tài khoản mới (tự chuyển hướng sau khi đăng ký) | Khách chưa đăng nhập |
| `/orders` | Xem danh sách đơn hàng đã đặt của bản thân (chưa đăng nhập tự chuyển về `/login`) | User, Admin |
| `/admin` | Bảng điều khiển quản trị: quản lý sản phẩm & quản lý tất cả đơn hàng | Chỉ Admin |

| Method | Đường dẫn | Mục đích | Ai được sử dụng |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Kiểm tra trạng thái hoạt động của server | Tất cả |
| `GET` | `/api/auth/me` | Lấy thông tin người dùng đang đăng nhập từ cookie phiên | Tất cả |
| `POST` | `/api/auth/register` | Đăng ký tài khoản mới (luôn gán `role = 'user'`) & cấp cookie phiên | Tất cả |
| `POST` | `/api/auth/login` | Xác thực email/mật khẩu, tạo session trong DB & cấp cookie phiên | Tất cả |
| `POST` | `/api/auth/logout` | Xóa session khỏi DB & xóa cookie phiên | Tất cả |
| `GET` | `/api/products` | Lấy danh sách sản phẩm đang hiển thị (`is_hidden = 0`), hỗ trợ `?q=` và `?category=` | Tất cả |
| `GET` | `/api/products/:id` | Xem chi tiết một sản phẩm đang hiển thị | Tất cả |
| `GET` | `/api/cart` | Lấy giỏ hàng trong DB kèm giá/tổng tiền tính theo giá hiện hành | User, Admin (đã đăng nhập) |
| `POST` | `/api/cart/items` | Thêm sản phẩm vào giỏ hàng (kiểm tra tồn kho và trạng thái ẩn) | User, Admin (đã đăng nhập) |
| `POST` | `/api/cart/sync` | Đồng bộ giỏ hàng tạm (`localStorage`) lên DB sau khi đăng nhập | User, Admin (đã đăng nhập) |
| `PATCH` | `/api/cart/items/:productId` | Cập nhật số lượng sản phẩm trong giỏ (bằng `0` sẽ xóa) | User, Admin (đã đăng nhập) |
| `DELETE` | `/api/cart/items/:productId` | Xóa một sản phẩm khỏi giỏ hàng | User, Admin (đã đăng nhập) |
| `DELETE` | `/api/cart` | Xóa toàn bộ giỏ hàng hiện tại | User, Admin (đã đăng nhập) |
| `POST` | `/api/orders` | Tạo đơn hàng giả lập: tính lại giá & tổng tiền tại server, trừ tồn kho trong transaction | User, Admin (đã đăng nhập) |
| `GET` | `/api/orders/mine` | Lấy danh sách đơn hàng của chính người dùng đang đăng nhập | User, Admin (đã đăng nhập) |
| `GET` | `/api/orders/:id` | Xem chi tiết một đơn hàng cụ thể | Chủ đơn hàng hoặc Admin |
| `GET` | `/api/admin/products` | Xem tất cả sản phẩm trong kho (gồm cả sản phẩm đang ẩn) | Chỉ Admin |
| `POST` | `/api/admin/products` | Thêm sản phẩm mới | Chỉ Admin |
| `PUT` | `/api/admin/products/:id` | Cập nhật thông tin sản phẩm (tên, giá, tồn kho, mô tả, ẩn/hiện) | Chỉ Admin |
| `PATCH` | `/api/admin/products/:id/visibility` | Bật/tắt ẩn sản phẩm nhanh | Chỉ Admin |
| `DELETE` | `/api/admin/products/:id` | Xóa sản phẩm khỏi bảng `products` | Chỉ Admin |
| `GET` | `/api/admin/orders` | Xem toàn bộ đơn hàng của mọi người dùng (hỗ trợ `?status=`) | Chỉ Admin |
| `PATCH` | `/api/admin/orders/:id` | Cập nhật trạng thái đơn hàng (hủy đơn sẽ tự hoàn lại tồn kho) | Chỉ Admin |

4,File data/shop.db có 6 bảng:

users: tài khoản người dùng (tên, email, mật khẩu đã băm, quyền user/admin).

sessions: lưu token phiên đăng nhập của từng user_id (nhờ vậy tắt mở lại server không bị đăng xuất).

products: danh sách sản phẩm (tên, giá, tồn kho, trạng thái ẩn/hiện).

cart_items: giỏ hàng của từng user_id gắn với product_id.

orders: thông tin đơn hàng (người đặt user_id, địa chỉ nhận, tổng tiền, trạng thái).

order_items: từng món trong đơn hàng (order_id), lưu cứng tên và giá lúc mua để sau này Admin có sửa giá hay xóa sản phẩm thì đơn cũ vẫn không bị sai.

Dữ liệu riêng của từng người: tài khoản, phiên đăng nhập, giỏ hàng và đơn hàng của người nào thì chỉ người đó xem được (riêng Admin được xem mọi đơn để xử lý). Bảng products là dữ liệu chung cho cả shop.

### B2. Cấu hình và thông tin nhạy cảm

1,Kết nối DB & API bên ngoài: Web dùng file SQLite cục bộ nên không có username/password DB hay API key dịch vụ ngoài. Chỉ có biến DB_PATH để chỉnh đường dẫn tới file data/shop.db 

Mạng của server: dùng PORT và HOST để chọn cổng và cho phép truy cập LAN

Phiên đăng nhập: Dùng cookie SESSION_COOKIE_NAME; mỗi lần đăng nhập sẽ tự tạo ngẫu nhiên 1 chuỗi token lưu vào bảng sessions 

Mật khẩu người dùng: Trong DB được băm 1 chiều bằng scrypt lưu ở users.password_hash. Riêng 2 tài khoản mẫu phục vụ demo đang được tạo sẵn trong code khởi tạo (src/db.js) và có nút điền nhanh trên trang đăng nhập (public/app.js).
