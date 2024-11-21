
### Tổng quan:
- Thể loại: Casual Puzzle, Sort, Merge
- Nền tảng: IOS, Android
- Phong cách đồ hoạ: 3D, màn hình dọc
- Theme: Cooking, Baking theme

### Phương pháp áp dụng trong phát triển dự án
Chúng ta áp dụng quy trình **Scrum** ở mức linh hoạt theo từng giai đoạn và quy mô nhân sự. Tìm hiểu thêm về Scrum ở đây [Đọc chi tiết](https://github.com/namnp243/CakeSort_ProjectManager/wiki/Scrum-trong-ph%C3%A1t-tri%E1%BB%83n-Game)

### Các công cụ phục vụ phát triển dự án
- Công cụ làm việc nhóm: Telegram
- Công cụ quản lý dự án: Github Project
- Công cụ quản lý GDD: Google Driver, Github Wiki
- Công cụ quản lý Assets: Github Project, Google Driver

### Reference:
- **Scrum Project Template** [Cake Sort - Github Project](https://github.com/users/namnp243/projects/1/views/2)
- **Game Reference** [Cake Sort Puzzle 3D](https://apps.apple.com/vn/app/cake-sort-x%E1%BA%BFp-b%C3%A1nh-s%E1%BA%AFc-m%C3%A0u/id6448392144?l=vi)
- **Game Design Document** [Xem chi tiết](https://docs.google.com/document/u/2/d/1i9aTQWcl0AFw7tRFEjyVdTGW3isislS9FXVW5WVE3g8/edit?usp=drive_web&ouid=116796388773538111363)
- **Game Config Table** [Xem chi tiết](https://docs.google.com/spreadsheets/d/1uY0wxJoimFAjK8rJK4vExZUZgLkTJbaIyqdmdMBHSew/edit?gid=1055741881#gid=1055741881)

---

## Việc ứng dụng **Scrum** đóng vai trò quan trọng trong việc tổ chức các giai đoạn phát triển, từ ý tưởng ban đầu đến khi hoàn thành sản phẩm. Thông qua việc lập kế hoạch, xây dựng các **Sprint** ngắn, **Scrum** giúp đội ngũ phát triển tập trung vào việc cải tiến liên tục, tối ưu hóa từng tính năng và giải quyết nhanh các vấn đề phát sinh.

## Dưới đây là các bước cơ bản để triển khai Scrum trong phát triển dự án Game Puzzle - Cake Sort:

### 1. Xây dựng Product Backlog
- Product Owner tạo Product Backlog bao gồm danh sách các tính năng và yêu cầu cho game, ví dụ: hệ thống kéo và thả để sắp xếp lát bánh, cơ chế ghép nối lát bánh và hoàn thành bánh, cơ chế thắng - thua, hiệu ứng chuyển động mượt mà cho các lát bánh, tích hợp quảng cáo, tối ưu hóa hiệu suất game cho các thiết bị di động, v.v.
- Xem chi tiết Product Backlog tại đây [Cake Sort - Product Backlog](https://github.com/users/namnp243/projects/1/views/2)
### 2. Xác định mục tiêu cho Sprint
- **Xây dựng mục tiêu cụ thể cho Sprint:** trước mỗi Sprint, Product Owner cần xác định được rõ ràng mục tiêu của Sprint. Trong phát triển game, Sprint đầu tiên thường hướng tới mục tiêu xây dựng gammeplay cơ bản - bỏ qua các yếu tố âm thanh, hiệu ứng, đồ họa đẹp mắt.
- Sau Sprint đầu tiên "Basic Gameplay" thường sẽ là các Sprint: "Gameplay - Refinement" -> "Gameplay - Bug Fixing" -> "Gameplay - Optimize"
    - Gameplay - Refinement: Nếu Sprint đầu tiên "Basic Gameplay" hướng tới phiên bản sản phẩm tập trung vào thử nghiệm các giá trị cốt lỗi (core) của gameplay, thì phiên Sprint "Gameplay - Refinement" tập trung vào mục tiêu xây dựng phiên bản tăng cường các trải nghiệm người dùng như đồ họa, hiệu ứng (vfx), hoạt ảnh (animation), độ mượt mà, tích hợp thêm nội dung cho gameplay,...
   - Gameplay - Bug Fixing: Sprint tập trung xử lý các lỗi kỹ thuật (bugs) của **Increment** từ Sprint "Basic Gameplay"
   - Gameplay - Optimize: Sprint tập trung vào cập nhập, cải tiến các phản hồi trải nghiệm từ phía người dùng hay nội bộ đội phát triển. Nội dung phản hồi tập trung **Increment** của Sprint "Gameplay - Refinement".  

### 3. Xây dựng Sprint Backlog (Sprint Planing)
- Product Owner chọn các hạn mục từ Product Backlog cần hoàn thành để đạt được mục tiêu của Sprint.
- Sprint "Basic Gameplay" bao gồm các tính năng, yêu cầu chính sau:
   - Hệ thống kéo và thả để sắp xếp lát bánh.
   - Cơ chế ghép nối lát bánh và hoàn thành bánh.
   - Hiệu ứng chuyển động mượt mà cho các lát bánh.
   - Các cấp độ với độ khó tăng dần (config 10 - 15 levels)
   - Cơ chế thắng - thua
   - v.v...
- Các hạng mục trong Sprint Backlog được đội phát triển chia nhỏ thành các Task cụ thể. Một vài ví dụ:
   - Hệ thống kéo và thả để sắp xếp lát bánh:
      - Tạo logic kéo và thả đối tượng **(Unity Dev)**.
      - Thiết kế điểm tiếp xúc và phản hồi khi thả đúng vị trí **(Unity Dev)**.
      - Thử nghiệm tính năng trên thiết bị **(QC)**.
      - v.v...
   - Cơ chế ghép nối lát bánh và hoàn thành bánh:
      - Tích hợp hệ thống kiểm tra ghép nối lát bánh **(Unity Dev)**.
      - Viết logic hoàn thành bánh **(Unity Dev)**.
      - Thêm hiệu ứng chuyển động hoàn tất khi ghép đúng **(Unity Dev)**.
      - Xử lý tình huống khi không còn bước ghép hợp lệ **(Unity Dev)**.
      - v.v...
   - Các cấp độ với độ khó tăng dần:
      - Thiết kế bộ dữ liệu config cấp độ, levels **(Unity Dev)**.
      - Tạo file chỉnh sửa và quản lý cấp độ - json **(GD)**.
      - Tối ưu hóa độ khó theo từng cấp độ **(GD)**.
      - v.v...

### 4. Thực thi Sprint
- Daily Scrum: Đội phát triển họp ngắn (khoảng 15 phút) để cập nhật tiến độ, thảo luận về các vấn đề hoặc trở ngại gặp phải.
- Đội phát triển làm việc tự chủ, sử dụng công cụ quản lý dự án **Github Project** để cùng nhau hoàn thành Task trong Sprint và cam kết hoàn thành Sprint Goal.
> Lưu ý: Daily Scrum chỉ nên áp dụng với các dự án mà trong đó đội phát triển hoạt động độc lập


### 5. Kiểm Thử và Đánh Giá
- Khi kết thúc Sprint, đội phát triển trình bày kết quả đạt được cho Product Owner và các bên liên quan. Trong phát triển game, kết quả của mỗi Sprint thường được phản ánh qua **Increment** - bản tăng trưởng - bản build.
- Việc kiểm thử được thực hiện sau mỗi Sprint để đánh giá mức độ hoàn thành Sprint Goal đồng thời để xác định mục tiêu, kế hoạch, nội dung cho các Sprint tiếp theo. Ví dụ: Kết quả kiểm thử, đánh giá Sprint "Basic Gameplay" là nội dung và mục tiêu của Sprint "Gameplay Bug Fixing", tương tự kết quả kiểm thử,  đánh giá Sprint "Gameplay - Refinement" là nội dung và mục tiêu của Sprint "Gameplay Optimize"