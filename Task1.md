# TASK 1 — WEB FUNDAMENTALS

Để hoàn thành task này thì mình sẽ dùng OWASP Juice Shop 

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/01b5dd57-562b-42eb-87ab-9e6c505c4324" />

## A.Hướng dẫn

1,Trước tiên ta sẽ bắt các request tải trang bằng cách tải lại trang khi đang mở phần Network của DevTools,ta sẽ có kết quả sau

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/4b047ffd-c2b2-405d-8e84-68c8646d3878" />

Nhìn vào ảnh ta có thể thấy một lần tải trang tạo ra được nhiều request khác nhau,trong đó có các request có type document,css,script,png và jpeg lần lượt là các reqest tải HTML,CSS,JS và ảnh 

2,Tiếp theo ta sử dụng thao tác tìm kiếm để so sánh request trước và sau request(VD ta gõ chữ Apple)

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/43ee6cb0-5c05-4a4c-955f-da958c7e72fb" />

Ta thấy ở dòng gần cuối có request `search?q=`,nhấn vào đó

<img width="366" height="544" alt="image" src="https://github.com/user-attachments/assets/627b8fae-2c53-4ad7-9a74-591b55570f6c" />

Ở phần header ta có thể thấy Request URL và Request Method lần lượt là địa chỉ đích để nhà mạng gửi request tới và chỉ mục đích của request cho biết muốn làm gì ở request đó

Ở phần body ta có thể tìm được body,tuy nhiên do method là GET nên body thường để trống do dữ liệu ở URL,body chính là phần nội dung mà ta đã gửi đi từ trình duyệt đến request,sau đó sẽ trả về respone chính là phần dữ liệu server gửi về cho trình duyệt sau khi xử lý xong request

<img width="367" height="554" alt="image" src="https://github.com/user-attachments/assets/27016d41-e788-4012-9bec-ed0fd883607a" />

<img width="367" height="554" alt="image" src="https://github.com/user-attachments/assets/33033826-f726-4c5e-a95d-31213bb20ba4" />

3,Tiếp theo ta sẽ mở Terminal để tra cứu DNS của một trang web bằng nslookup,trang web ta chọn sẽ là docln.com 

<img width="366" height="169" alt="image" src="https://github.com/user-attachments/assets/a6db0613-655e-41c9-b448-0bb2c2bb3ada" />

Khi chạy nslookup docln.com, công cụ trả về Name: docln.com,DNS server phản hồi: 127.0.2.2#53 và Address: 184.94.213.212

Ta thấy lệnh này chỉ đưa ra duy nhất một địa chỉ IPv4 duy nhất vì vậy nên docln đang trỏ tới địa chỉ IPv4 184.94.213.212

4,Ta nhìn vào phần netword và lấy HTTP request của `search?q=`.Khi ta gõ một từ khóa trong câu tìm kiems thì đường dẫn sẽ thay đổi và `search?q=` thành `search?q=tukhoa`

Trường họp không có từ khóa thì sẽ khởi tạo giá trị mặc định của trang chủ

Sau khi nhập từ khóa vào trong ô tìm kiếm thì web sẽ tiếp nhận chuỗi từ khóa và thêm nó vào đằng sau query string của URL và gọi API bằng phương thức GET

Tiếp theo là phân giải tên miền qua DNS và sau đó mã hóa gói tin qua giao thức HTTPS rồi sau đó truyền qua Internet,được reverse proxy tiếp nhận và gửi cho backend tương ứng,backend sẽ yiếp nhận request tại endpoint `/rest/products/search` và trích xuất giá trị của tham số q từ URL rồi chuyển câu lệnh truy vấn với giá trị q qua cho database,database sau khi nhận sẽ lục tìm trong kho dữ liệu trả về bản ghi khớp cho backend cuối cùng backend đóng gói lại thành file json rồi gửi về cho trình duyệt.Đây cũng có một thao tác có thể bị các hacker lợi dụng để thwucj hiện SQLi.

Trong câu truy vấn cơ sở dữ liệu giá trị q được ghép vào điều kiện lọc (như mệnh đề WHERE ... LIKE '%q%' trong SQL) để tìm các sản phẩm có tên hoặc mô tả khớp với từ khóa. Khi q rỗng, điều kiện khớp toàn bộ nên cơ sở dữ liệu trả về tất cả sản phẩm.Đây cũng là lý do trong kiểm thử bảo mật, tham số q đi thẳng vào truy vấn DB thường là điểm kiểm tra lỗi SQL Injection

Trên giao diện hiển thị sau khi backend đóng gói danh sách sản phẩm thành JSON và trả về, trình duyệt dùng kết quả này để vẽ danh sách sản phẩm lên màn hình. Đồng thời, giá trị từ khóa q cũng thường được frontend hiển thị lại ngay trên tiêu đề kết quả để người dùng biết mình đang tìm gì

## B.Các câu hỏi cần trả lời

### B1. URL, DNS và đường đi tới server

1,Ta lấy ví dụ với URL này

<img width="2493" height="241" alt="image" src="https://github.com/user-attachments/assets/971d3445-a225-442b-818b-b1a5a95efe59" />

Trong đó ta có:

  -Scheme:http chính là giao thức truyền tải
  
  -Host:Là tên miền của máy chủ
  
  -Port:Là cổng TCP của máy chủ
  
  -Path:Là đường dẫn tới tệp của máy chủ
  
  -Query string:Các cặp tham số key/value sau dấu ? và trước dấu # cách nhau bằng & trên URL với tác dụng gửi thêm dữ liệu đầu vào cho trang

Khi truy cập trang thì các tác dụng của chúng là:
 
  -Scheme chính là nơi đọc giao thức để xem sử dụng phương thức truyền tải nào
  
  -Host được phân giải DNS để lấy địa chỉ IP của máy chủ
  
  -Port là cổng  được trình duyệt kết nối TCP vào
  
  -Path và quere string gửi HTTP request,vd GET /path/to/myfile.html?key1=value1&key2=value2 HTTP/1.1

2,DNS giúp ta giải quyết vấn đề tên miền dễ nhớ sang địa chỉ IP cái mà máy tính có thể hiểu được

Biết IP adress rồi mà không truy cập vào thì làm sao lấy được nội dung website

3,Khi mà truy cập 1 URL thì trình duyệt sẽ tách URL ra để tìm địa chỉ đích dựa vào việc phân giải tên miền và lấy địea chỉ IP đồng thời là xác định cổng để kết nối.Tiếp theo là trình duyệt mở kết nối TCP tới IP:port đích.Sau khi kết nối sẵn sàng thì trình duyệt sẽ gửi request qua để cho máy chủ xử lý,sau khi xử lý xong thì máy chủ trả về response

DNS tham gia vào bước tách URL ra và lấy tên miền để phân giải thành IP

Nếu mà nhập trực tiếp IP thì chúng ta sẽ không cần phân giải tên miền 

4,Domain(tên miền) là tên dạng chữ cho con người dễ nhớ trỏ lới IP qua DNS

IP là địa chỉ định danh máy chủ trên mạng 

Port là số của cổng phân biệt các tiến trình dịch vụ trên IP

Lý do cho việc sử dụng địa chỉ IP để nhập thay vì nhập domain có thể ko ra trang web là vì địa chỉ IP đó có thể dùng cho nhiều website khác nhau,từ đó dẫn tới việc có thể bị chặn hoặc lạc vào 1 web khác

5,Đầu tiên là lỗi không tìm thấy tên miền xảy ra khi ta phân giải DNS mà không có tên miền tương ứng,trong khi lỗi 404 xảy ra trong giai đoạn xử lý HTTP request trên máy chủ vì đã nhập sai URL hoặc trang đấy không có tài nguyên

### B2. HTTP và trình duyệt

1,Ta sẽ lấy request từ Juiceshop để chỉ ra

<img width="381" height="123" alt="image" src="https://github.com/user-attachments/assets/a7b82aff-0edd-471b-857a-73bedb6b1832" />

Method:GET có thể yêu cầu máy chủ truy xuất hoặc đọc dữ liệu mà không làm thay đổi dữ liệu tren server

Đường dẫn `/rest/products/search?q=` để cử lý chức năng tìm kiếm đồng thời định hướng đích đến

Body không có do method là GET không mang dữ liệu trong thân

Ba header thực tế ở phần Request headers

<img width="382" height="516" alt="image" src="https://github.com/user-attachments/assets/f8d5aa96-f766-4b87-88bc-0e634032896c" />

Các header không có ':' ở đầu dòng đều là các header thực tế

2,Query string là dữ liệu gắn trực tiếp vào cuối đường dẫn URL sau dấu ?,còn Request body là dữ liệu nằm bên trong phần thân của gói tin HTTP, tách biệt hoàn toàn với URL và header

Method request của query string là GET còn của Request body là POST,PUT và PATCH

Dung lượng của request body rất lớn,có thể chứa được các file và ảnh,không bị lộ thông tin còn query string thì ngược lại

Với độ bảo mật và dung lượng lớn thì request body được dùng cho thao tác đăng nhập khi có thể chuyển thoonmg tin đăng nhập thành file json và dùng method POST để lưu trữ vào database

Còn với thao tác tìm kiếm thì ta sẽ dùng query string bởi vì các từ khóa tìm kiếm không phải là thông tin nhạy cảm thậm chí cần các thông tin đấy lộ ra để chúng ta dễ dàng làm việc với trình duyệtkhi giúp người dùng dễ dàng sao chép và chia sẻ

3,Ta có ba status code phổ biến mà ta đã cố tình tạo ra trên juice shop
  -200 OK:Khi này server đang muốn thông báo là đã nhận được request HTTP,hiểu và xử lý sau đó phản hồi file json trong respone body

  <img width="359" height="542" alt="image" src="https://github.com/user-attachments/assets/c78365b5-514c-42c9-8587-fa34b1b1f49e" />

  -304 Not Modified:Nói chung là nó giống với 200 OK nhưng để tiết kiệm bộ nhớ do tìm kiếm lại thì server không gửi lại phần body mà chỉ gửi lại phần header.Để ép cho trường hợp 200 OK chạy ra từ 304 Modified thì ta phải tickvào Disable case và f5 lại trang

  <img width="359" height="542" alt="image" src="https://github.com/user-attachments/assets/5480aa4f-d0d7-45fe-8b96-ff00bc93ddc8" />

  -404 Not Found:Đây có lẽ là status code quen thuộc nhất vì ai cũng từng gặp,xảy ra khi không có tài nguyên hay dữ liệu khớp với thông tin mà bạn gửi qua

  <img width="1920" height="1048" alt="image" src="https://github.com/user-attachments/assets/1c45be4b-18bb-4450-95df-e2909169b5a0" />

Khi nhận được 200 OK thì ta chưa thể chứng minh là nghiệp vụ thành công vì nó chỉ cho ta biết rằng là server đã nhận được hiểu và xử lý request mà ta gửi tới nhưng nghiệp vụ của ta vẫn lỗi.Lấy ví dụ dễ hiểu là khi đăng nhập sai mật khẩu thì nó sẽ báo lỗi là sai mật khẩu nhưng vẫn cho ra 200 OK do trong xử có điều kiện trả về khi sai mật khẩu là in ra dòng đó và sẽ đưa lại cho mình respone body tương ứng.Vì vậy, để chứng minh một hành động nghiệp vụ thành công, ngoài status code 200, bạn bắt buộc phải kiểm tra nội dung Response Body và xác minh sự thay đổi trạng thái thực tế của hệ thống

4,Sau khi nhận respone thì trang sẽ xử lý theo 3 kịch bản.Đầu tiên là tải lại toàn bộ trang,thương gặp ở các web truyền thống khi server trả về 200 OK và trả về toàn bộ trang HTML,dấu hiệu nhận biết chính là trang sẽ mất một khoảng thời gian lâu hơn để xử lý sau đó trang sẽ chớp trắng một cái rồi mwosi hiện frondend.Kịch bản 2 là chuyển hướng sang trang khác,server trả về địa chỉ mới và trình duyệt tự động gửi request GET sang trang đích,thương thấy ở các trang đăng nhaap khi đăng nhập thành công,dấu hiệu nhạn biết thường là URL đã bị thay đổi và method GET cho URL mới này.Kịch bản 3 là tải lại 1 phần,giống như web juice shop thì nó sẽ trả về 304 not modified và tải lại 1 phần frondend (vd khi nhập apple thì trình duyệt chỉ sửa lại phần sản phẩm để hiện các sản phẩm chứa từ khóa apple)dấu hiệu là trang không chớp hay nháy chỉ thay đổi một phần nội dung.

5,Khi trình duyệt tải một trang web, ba thành phần này phối hợp theo đúng thứ tự: HTML-CSS-JS.

HTML quy định trang web có những thành phần gì (tiêu đề, đoạn văn, nút bấm, ô tìm kiếm, bảng biểu, thẻ ảnh). Khi nhận được mã HTML, trình duyệt đọc và dựng thành cây DOM để quản lý toàn bộ các phần tử trên trang.

CSS quy định các phần tử HTML trông như thế nào và nằm ở đâu (màu sắc, phông chữ, kích thước, khoảng cách, chia cột, hiển thị trên màn hình máy tính hay điện thoại). Trình duyệt kết hợp cây CSS với cây DOM để tính toán bố cục và vẽ giao diện hoàn chỉnh lên màn hình.

JavaScript làm cho trang web "sống" và tương tác được (xử lý khi ta bấm nút, gõ vào ô tìm kiếm, kiểm tra dữ liệu form, thay đổi nội dung trực tiếp trên DOM). Với các ứng dụng hiện đại, JavaScript còn gửi các request ngầm (Fetch/XHR) lên máy chủ để lấy dữ liệu JSON rồi tự vẽ danh sách sản phẩm hoặc kết quả lên giao diện.

Khi nhập một URL vào và enter thì thứ đầu tiên hiện lên chính là cái khung và các tệp tĩnh ở trong HTML,khi ta lướt xuống thì nó sẽ tải thêm các ảnh hoặc các biểu tượng từ đó phát sinh ra thêm request,bản thân CSS cũng có thể phát sinh thêm nếu nó chứa các background img hay các phông chữ.Sau khi các tệp JS được tải xong thì nó có thể gọi API để lấy dữ liệu động và lấy thông tin thêm từ backend từ đó sinh ra thêm nhiều request

6,Các giao thức HTTP có bản chất là không lưu trạng thái vì vậy các request mới sẽ bị coi như một người lạ hoàn toàn,để nối các request của một người dùng lại với nhau thì secsion(luuw ở máy chủ) và cookie(lưu ở trình duyệt) phối hợp theo cơ chế cấp thẻ định danh.Session là vùng lưu trữ dữ liệu phiên làm việc nằm trên máy chủ (chứa thông tin như user_id, quyền hạn, giỏ hàng...). Mỗi phiên được gắn một mã định danh ngẫu nhiên, duy nhất gọi là Session ID.Cookie là mẩu dữ liệu nhỏ lưu trên trình duyệt của người dùng, thường dùng để giữ chính cái Session ID đó 

Sau khi đăng nhập, máy chủ tạo Session lưu dữ liệu phiên và cấp Session ID về trình duyệt qua response header Set-Cookie (có thể kèm thuộc tính bảo mật/vòng đời như HttpOnly, Secure...), trình duyệt lưu lại dưới dạng Cookie và tự động đính kèm các cặp tên=giá_trị vào request header Cookie ở mọi yêu cầu sau để máy chủ nhận diện người dùng mà không cần đăng nhập lại — vì vậy nếu kẻ tấn công đánh cắp được session_id, chúng có thể giả mạo phiên đăng nhập mà không cần mật khẩu
### B3. Flow và source → sink

1,Với thao tác tìm kiếm,từ khóa người dùng nhập nằm ở phần Query string trên URL của HTTP GET request,VD từ khóa apple thì `search?q=` sẽ thành `search?q=apple`

Web server nhận request và chuyển tới đúng hàm/endpoint xử lý tìm kiếm sau đó đọc và giải mã giá trị của tham số q từ URL.Chuẩn hóa chuỗi, kiểm tra độ dài hoặc lọc ký tự đầu vào.Ghép giá trị q vào câu lệnh truy vấn (ví dụ SQL WHERE name LIKE '%apple%') để tìm các sản phẩm phù hợp.Nhận danh sách bản ghi từ DB, chuyển thành định dạng chuẩn như JSON, gắn status code (ví dụ 200 OK) cùng các response header rồi gửi trả về trình duyệt.

2,Source là nơi dữ liệu không đáng tin cậy do người dùng kiểm soát bắt đầu đi vào ứng dụng và ở flow trên thì source là cái ô input hoặc giá trị q 

Tiếp theo là sink,sink là nơi dữ liệu đó được đem ra sử dụng để thực hiện một hành động,nơi dữ lieeuj có thể được truy vấn hoặc hiển thị

Với sink dùng để truy vấn,tại đây dữ liệu được đưa vào một câu lệnh SQL truy vấn và nếu như backend nối trực tiếp dữ liệu vào thì sẽ có thể gây ra lỗi SQLi nếu ta cố tình muốn xâm nhập

<img width="1920" height="1003" alt="image" src="https://github.com/user-attachments/assets/985df822-01aa-432f-861c-51ea80611b35" />

Với sink dùng để hiển thị,thì dữ liệu sẽ tác động vào file HTML bên trong.Nếu người dùng nhập một đoạn mã HTML/JavaScript vào ô tìm kiếm và giao diện chèn thẳng chuỗi đó vào HTML mà không mã hóa, trình duyệt sẽ hiểu nhầm dữ liệu là mã lệnh và thực thi nó,đây chính là lỗ hổng XSS

<img width="1920" height="1003" alt="image" src="https://github.com/user-attachments/assets/fe52803f-0e27-46ac-8d8b-8ca8075d8be6" />
<img width="1920" height="1003" alt="image" src="https://github.com/user-attachments/assets/2ab6d585-8e11-4936-bf40-b252559dc9d3" />


3,Không thể mặc định là an toàn.DB chỉ là nơi lưu trữ,cơ sở dữ liệu lưu nguyên trạng chuỗi ký tự được gửi vào (kể cả thẻ <script> hay mã HTML độc hại) chứ không biết ngữ cảnh hiển thị sau này của chuỗi đó.Dữ liệu trong DB vẫn có thể xuất phát từ người dùng hoặc bên ngoài. Nếu tin tưởng mù quáng dữ liệu đọc ra từ DB và nhúng thẳng vào HTML, ứng dụng sẽ dính lỗ hổng Stored XSS.Một chuỗi ký tự hoàn toàn bình thường khi lưu trong DB hoặc trả về trong JSON, nhưng khi đặt vào nội dung thẻ HTML, thuộc tính thẻ, hay bên trong khối <script> lại có thể bị trình duyệt hiểu nhầm thành mã thực thi. Vì vậy, dữ liệu luôn phải được mã hóa đầu ra phù hợp ngay tại bước render HTML
