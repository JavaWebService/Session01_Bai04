1. Hệ thống cũ (Legacy Core Banking): Bắt buộc sử dụng SOAP
   Lý do 1 - Chuẩn mực bảo mật tài chính: Giao dịch ngân hàng lõi đòi hỏi tính toàn vẹn (Integrity) và bảo mật thông điệp (Message-level security). SOAP hỗ trợ chuẩn WS-Security đáp ứng được các quy định khắt khe nhất của ngành tài chính toàn cầu.

Lý do 2 - Giao dịch phân tán (Distributed Transactions): Trong ngân hàng, thao tác chuyển tiền đòi hỏi tính ACID (phải trừ tiền bên A và cộng tiền bên B cùng lúc, lỗi 1 bên thì hủy toàn bộ). SOAP cung cấp chuẩn WS-AtomicTransaction giúp quản lý các giao dịch phức tạp liên thông nhiều hệ thống con một cách an toàn, điều mà REST không làm được.

Lý do 3 - Hợp đồng dữ liệu nghiêm ngặt: SOAP sử dụng WSDL và XML Schema để kiểm tra tính hợp lệ của dữ liệu ngay từ cổng vào. Không một dữ liệu sai kiểu nào có thể lọt vào hệ thống Core.

2. Hệ thống mới (Microservices - Mobile/Web): Ưu tiên sử dụng REST
   Lý do 1 - Trải nghiệm người dùng & Hiệu suất: Ứng dụng Mobile/Web yêu cầu phản hồi tức thì (low latency). Việc REST sử dụng định dạng JSON giúp giảm thiểu kích thước gói tin, tiết kiệm băng thông và tăng tốc độ parse dữ liệu trên thiết bị của khách hàng.

Lý do 2 - Khả năng mở rộng (Scalability): Với tính chất Stateless (không lưu trạng thái client trên server), REST cực kỳ hoàn hảo cho kiến trúc Microservices. Khi có lượng truy cập đột biến (chạy campaign, ngày lễ), công ty có thể dễ dàng nhân bản (scale-out) các server REST để gánh tải.

Lý do 3 - Tốc độ ra mắt sản phẩm (Time-to-Market): Đội ngũ phát triển Frontend/Mobile cực kỳ quen thuộc với việc tiêu thụ (consume) RESTful API (JSON). Phát triển bằng REST giúp chu kỳ code - test - deploy diễn ra nhanh chóng, phù hợp với mô hình làm việc Agile/Scrum.

3. Khuyến nghị Tích hợp (Tùy chọn cho tương lai)
   Vì công ty chạy song song hai hệ thống, bạn nên thiết lập một tầng trung gian gọi là API Gateway hoặc ESB (Enterprise Service Bus).

Khi Microservices (REST) cần lấy dữ liệu từ Core (SOAP), chúng sẽ không gọi trực tiếp.

Chúng gọi đến API Gateway bằng REST/JSON. API Gateway sẽ làm nhiệm vụ "phiên dịch" JSON thành thông điệp XML/SOAP chuẩn mực để giao tiếp với hệ thống Legacy, đảm bảo cả 2 thế giới đều hoạt động trong môi trường tối ưu nhất của mình.

Tổng hợp Thuật ngữ cốt lõi (Glossary)
Web Service: Một phần mềm cung cấp phương thức giao tiếp giữa hai thiết bị điện tử trên mạng Internet, không phụ thuộc vào nền tảng hệ điều hành hay ngôn ngữ lập trình.

SOAP (Simple Object Access Protocol): Là một giao thức tiêu chuẩn, quy định các quy tắc khắt khe về việc định dạng và truyền tải thông điệp. Thông điệp SOAP bắt buộc phải viết bằng XML.

REST (Representational State Transfer): Là một phong cách kiến trúc (không phải giao thức). Nó dựa trên các chuẩn web có sẵn (HTTP) và không bị ràng buộc bởi định dạng dữ liệu (có thể dùng XML, HTML, plain text, nhưng JSON là phổ biến nhất).

XML (eXtensible Markup Language): Định dạng dữ liệu sử dụng các thẻ (tags) tương tự HTML, rất chặt chẽ, dễ đọc cho máy nhưng nặng nề.

JSON (JavaScript Object Notation): Định dạng dữ liệu dưới dạng cặp key: value, cực kỳ nhẹ, thân thiện với cả con người và trình duyệt.

Stateless (Phi trạng thái): Nguyên tắc thiết kế mà Server không lưu trữ bất kỳ thông tin nào về phiên làm việc của Client. Mỗi Request gửi lên từ Client phải chứa đầy đủ thông tin để Server có thể hiểu và xử lý.

WSDL (Web Services Description Language): Bản hợp đồng bằng XML mô tả chi tiết các hàm mà một SOAP Web Service cung cấp, các tham số đầu vào/đầu ra và cách để kết nối tới nó.