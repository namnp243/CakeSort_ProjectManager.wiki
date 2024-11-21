# Vai Trò Của **Product Owner** và Các Khái Niệm **Product Backlog** và **Task**

Để hiểu rõ vai trò của **Product Owner** và **Development Team (đội phát triển)**, cũng như để sử dụng và làm việc hiệu quả với **Scrum** cần làm rõ hai khái niệm: **Product Backlog** và **Task**. **Product Backlog** và **Task** là hai khái niệm khác nhau, mặc dù chúng có sự liên kết chặt chẽ với nhau trong quá trình phát triển sản phẩm

## 1. **Product Backlog**

**Product Backlog** là danh sách các công việc cần thực hiện trong quá trình phát triển sản phẩm. Danh sách này bao gồm:

- Các tính năng cần thiết
- Các yêu cầu mới
- Các cải tiến sản phẩm
- Các công việc kỹ thuật như sửa lỗi hay nợ kỹ thuật

### Quản lý và Cập Nhật **Product Backlog**
- **Product Owner (PO)** là người quản lý và duy trì **Product Backlog**.
- **Product Backlog** không phải là danh sách cố định mà có thể thay đổi và cập nhật liên tục theo yêu cầu của khách hàng, người dùng hoặc phản hồi từ thị trường.
- Các mục trong **Product Backlog** thường là các **User Stories**, **Bug Reports**, **Technical Debt**, hoặc các **hành động cải tiến** cần thiết để nâng cao sản phẩm.

## 2. **Task**

**Task** là các công việc chi tiết và cụ thể mà đội phát triển thực hiện để hoàn thành các mục tiêu trong **Sprint**.

### Quá Trình Tạo **Task**
- **Task** được tạo ra từ các mục trong **Product Backlog**, thường là từ **User Stories**.
- Một **User Story** có thể được phân tách thành nhiều **Tasks**. Ví dụ, một **User Story** yêu cầu "Tính năng Daily Reward" có thể được chia thành các **Task** như:
  - Thiết kế kịch bản chi tiết (Designer)
  - Xây dựng các module UI (Artist)
  - Viết mã, kiểm tra, tích hợp (Unity Developer)

### Cam Kết Hoàn Thành **Task**
- Các **Task** được đội phát triển xây dựng, ước lượng thời gian và cam kết hoàn thành trong **Sprint**.
- Các **Task** có thể có độ phức tạp và yêu cầu khác nhau, nhưng mục tiêu là hoàn thành chúng trong thời gian của Sprint.

## 3. Mối Quan Hệ Giữa **Product Backlog** và **Task**

- **Task** được đội phát triển tạo ra từ các mục trong **Product Backlog** trong suốt quá trình triển khai **Sprint**.
- Mỗi mục trong **Product Backlog** sẽ được chia thành các **Task** cụ thể mà đội phát triển có thể thực hiện trong **Sprint**.

## 4. **Cam Kết Thời Gian**

- Đội phát triển cam kết hoàn thành các **Task** trong **Sprint**.
- Việc cam kết về thời gian hoàn thành thường được tính theo từng **Task**, chứ không phải từng mục trong **Product Backlog**.
- Thời gian ước lượng cho các **Task** có thể được xem xét trong quá trình **Sprint Planning**.

## 5. **Tóm Tắt**

- **Product Backlog** là một danh sách ưu tiên các công việc cần thực hiện trong sản phẩm.
- **Task** là các công việc chi tiết được tạo ra từ các mục trong **Product Backlog**.
- Đội phát triển cam kết hoàn thành các **Task** trong thời gian của **Sprint**.

## 6. Tại sao Product cần phải xây dựng Product Backlog và câu chuyện thực tế
#### Product Owner đứng dưới góc nhìn là một nhà phát hành game (chủ sở hữu sản phẩm sau này) đang tìm kiếm đội ngũ tiềm năng để phát triển dự một dự án game. Sau khi nghiên cứu thị trường, các xu hướng, tiềm năng và quỹ thời gian phát triển cụ thể, Product Owner cần xây dựng lên Product Backlog cho dự án nhằm xác định được các yêu cầu, tính năng, câu chuyện người dùng cụ thể, nhằm các mục đích sau:
- Dựa vào Product Backlog để xác định giá trị hợp đồng với đội ngũ phát triển
- Từ Product Backlog để Sprints Planing, xác định các hạng mục cần làm trong mỗi giai đoạn (Sprint) nhằm thanh toán hợp đồng theo từng giai đoạn
- Dựa vào Product Backlog từ phía chủ sở hữu sản phẩm yêu cầu (Product Owner), đội ngũ phát triển sẽ xây dựng kế hoạch và các tác vụ chi tiết để hoàn thành các yêu cầu hạng mục trên để offer lại giá trị hợp đồng và thời gian hoàn thiện các Sprints
#### Tóm tắt lại Product Backlog chính là 1 bản hợp đồng được giao kết giữa 2 bên là Product Owner và Đội phát triển (Development Team). Đứng dưới góc độ Product Owner là bên mua sản phẩm, Development Team là bên cung cấp sản phẩm. Vậy Nội dung các hạng mục trong bản hợp đồng này nên do bên mua sản phẩm xây dựng và có sự đóng góp hoàn thiện, cải tiến của phía cung cấp sản phẩm để đi tới các hạng mục cuối cùng được giao kết. Điều gì sẽ xảy ra nếu các hạng mục trong bản hợp đồng này hoàn toàn do phía cung cấp sản phầm xây dưng (Development Team), việc này sẽ khiến cho giá trị của hợp đồng hoàn toàn không theo mong muốn của chủ sở hữu sản phẩm sau này (Product Owner).
#### Trong phát triển game cũng có những issues tương tự như câu chuyện trên. Mà chính Product Owner phải là ra quyết định cuối cùng về hướng đi của dự án chứ không chỉ dừng lại ở "tầm nhìn", việc thực hiện hóa "tầm nhìn" vô cùng quan trọng, nói đi đôi với làm, "nói được thì phải làm được"
