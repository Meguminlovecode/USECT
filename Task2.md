# TASK 2 — XÂY WEBSITE BÁN HÀNG

## A. Phạm vi sản phẩm

Đã xây dựng một trang sản phẩm cơ bản đáp ứng được với yêu cầu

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

2,Nếu mà source bị lộ thì người đọc không thể có mật khẩu DB vì tôi dùng sqlite không dùng pass DB và hệ thống của tôi không dùng những thứ này,nhưng trong trường hợp nó có thì cũng sẽ không lộ vì tôi có thể tạo 1 file .env để chứa những thông tin quan trọng đó và viết file .env vào file .gitignore để khi push lên github sẽ không push cả .env

3,Nếu máy khác trong LAN chỉ vào web bằng trình duyệt,không cần cấu hình DB gì trên máy đó, chỉ mở http://<IP-máy-chủ>:3000.

Nếu secret bị đẩy lên Git thì xóa đi là vẫn chưa đủ vì Git vẫn lưu lại lịch sử commit cũ,thay vì xóa đi thì hãy bỏ secret cũ đi để thay bằng 1 secret mới

### HTTP — theo dõi một request thật

1,Đây là request sau khi đăng nhập của web:

<img width="1920" height="919" alt="image" src="https://github.com/user-attachments/assets/8ec18d43-9536-4f0d-98cd-8464031c9481" />

Ta có:

Request URL http://localhost:3000/api/auth/login

Request method POST

Ba header thực tế: host   localhost:3000

                  content-type   application/json

                  user-agent   Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/156.0.0.0 Safari/537.36

Body: <img width="356" height="521" alt="image" src="https://github.com/user-attachments/assets/17243ba8-3f4f-4cf2-ac4c-57b6f78249f1" />
                  

Respone: <img width="356" height="521" alt="image" src="https://github.com/user-attachments/assets/f8c18920-31da-46b9-9bf3-24dd4229d99f" />

2,Dữ liệu cho thao tác đăng nhập là email và mật khẩu nằm trong 2 ô input trên trình duyệt 

Danh sách tài khoản thật nằm trong bảng users của file database data/shop.db

public/app.js (trình duyệt) gom email/mật khẩu gửi POST /api/auth/login lên server

server.js nhận request rồi chuyển vào src/routes/auth.js

src/routes/auth.js đọc JSON qua readJsonBody(), tìm user trong data/shop.db, dùng verifyPassword() (băm scrypt) kiểm tra mật khẩu. Đúng thì tạo 1 token ngẫu nhiên lưu vào bảng sessions

Status: 200 OK (nếu đúng) hoặc 401 Unauthorized (nếu sai)

Header: Set-Cookie: minishop_sid=...; HttpOnly (để trình duyệt tự gắn vé này cho các lần bấm sau) + Cache-Control: no-store

Body: JSON { "user": {...}, "redirectTo": "/" }. Nhận được cái này, public/app.js hiện tên người dùng lên góc phải, đồng bộ giỏ hàng và chuyển URL

3,Đăng nhập đúng thì trả về kq 200 OK,sai mật khẩu thì là 401 Unauthorized,chưa đăng nhập mà mở tài nguyên riêng thì trả về 401 Unauthorized,cuối cùng là gọi đường dẫn không tồn tại là 404 Not Found

Mã HTTP (200,401,404) là tín hiệu kĩ thuật được quốc tế công nhận trong khi thông báo nghiệp vụ được ta viết trong code để cho người dùng hiểu nó vì sao lỗi

Thông báo không làm lộ thông tin mà chỉ cho bieets lỗi

4,Khi đăng nhập sang thì trình duyệt chuyển trang bằng Javascript,dấu hiệu nhận biết chính là status của request login là 200 OK trong khi status của request login khi chuyển trang bằng server redirect thi luôn là 3xx 

### B4. Chạy ứng dụng trên local hoặc trong LAN

1,Địa chỉ HTTP truy cập http://localhost:3000

Trình duyệt: mở trên máy chủ (localhost) 
Ứng dụng web (server.js): chạy trên máy chủ, lắng nghe tại địa chỉ 0.0.0.0, cổng 3000

Database (data/shop.db): nằm ngay trên ổ đĩa của máy chủ (trong thư mục dự án), không có port mạng riêng

Đường đi: Trình duyệt đến (HTTP cổng 3000) đến Ứng dụng Node.js (0.0.0.0:3000)(đọc/ghi file trực tiếp) đến SQLite (data/shop.db)

2,localhost (tương ứng 127.0.0.1) là địa chỉ trỏ về chính bản thân,chỉ dùng nội bộ trong một máy,gói tin không đi ra ngoài mạng
  
IP trong LAN là số nhà của máy đó trong mạng nội bộ, giúp các máy khác tìm thấy và gửi dữ liệu tới được

Nếu mở http://localhost:3000 trên máy B,trình duyệt trên máy B đang tìm ứng dụng trên chính máy B,nó không thể mở được web đang chạy trên máy A, vì localhost của máy B chỉ trỏ vào máy B (sẽ báo lỗi không kết nối được, trừ khi máy B cũng tự chạy một web khác ở cổng 3000). Muốn vào máy A, máy B phải gõ http://<IP-LAN-máy-A>:3000.

3,Server lắng nghe ở 0.0.0.0:3000 (cổng 3000, nhận cả kết nối local lẫn LAN) và ip LAN hiện tại của máy bạn.

Máy khác không vào đc thì ta kiểm tra đầu tiên là xem có chung mạng không,vì đây là kết nối mạng LAN nên cần chung một mạng,nếu ổn rồi thì xem đúng địa chỉ chưa,còn nếu tiếp tục ko vào được thì xem port hoặc xem có bị chặn không.

4,Vì dùng SQLite dạng file (data/shop.db), DB không mở port mạng và không cho kết nối từ máy khác.Chỉ duy nhất ứng dụng web Node.js trên máy chủ thông qua src/db.js để trực tiếp đọc/ghi file DB này. Trình duyệt không bao giờ kết nối thẳng vào DB mà luôn phải đi qua API của server

