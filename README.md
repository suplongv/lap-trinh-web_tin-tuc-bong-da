# ⚽ Website Tin Tức Đá Bóng (`lap-trinh-web_tin-tuc-bong-da`)

Repository khung mã nguồn (Project Skeleton) cho đồ án môn **Lập Trình Web** — nhóm đề tài **Website tin tức** với chủ đề **Website tin tức đá bóng**.  
Cấu trúc thư mục và các file đã được khởi tạo sẵn (chưa viết sẵn code xử lý) và phân tách rõ ràng theo từng module để **5 thành viên** chủ động code độc lập, dễ tích hợp và hạn chế tối đa xung đột (`merge conflict`) trên Git/GitHub.

---

## 📌 1. Thông Tin Tổng Quan Đề Tài

- **Chủ đề:** Website tin tức đá bóng *(thuộc nhóm Website tin tức)*.
- **Công nghệ sử dụng:**
  - **Backend:** PHP + Cơ sở dữ liệu MySQL.
  - **Frontend:** HTML5 / CSS3 / JavaScript + **Bootstrap 5** *(hoặc Tailwind CSS)* đảm bảo giao diện hiện đại, chuẩn Responsive trên cả máy tính và điện thoại.
- **Chức năng bắt buộc:**
  - Trang người dùng (Độc giả xem tin tức, lọc giải đấu, tìm kiếm, bình luận).
  - Trang quản trị Admin (Dashboard & quản lý dữ liệu hệ thống).
  - Đầy đủ thao tác **CRUD** (Thêm / Xem / Sửa / Xóa).
  - Đăng ký, Đăng nhập, Đăng xuất và **Phân quyền** (`Admin` / `User`).
- **Tính năng nâng cao:**
  - **Phân trang (Pagination)** danh sách bài viết, danh mục và kết quả tìm kiếm.
  - **Upload nhiều ảnh** cho bài viết (lưu trực tiếp vào thư mục `images/`).
  - **Tích hợp trình soạn thảo văn bản (Rich Text Editor)** như **CKEditor** hoặc **TinyMCE** khi đăng/sửa bài viết.

---

## 📂 2. Cấu Trúc Thư Mục Dự Án (Tree Source Code)

```text
lap-trinh-web_tin-tuc-bong-da/
├── admin/                              # Khu vực Quản trị hệ thống (Thành viên 2 & Thành viên 5)
│   ├── actions/                        # Xử lý logic Backend Admin (Thành viên 2)
│   │   ├── category_action.php         # Xử lý Thêm / Sửa / Xóa danh mục (giải đấu)
│   │   ├── comment_action.php          # Xử lý ẩn / xóa bình luận vi phạm
│   │   ├── post_action.php             # Xử lý Thêm / Sửa / Xóa bài viết + lưu nội dung Editor & nhiều ảnh
│   │   └── user_action.php             # Xử lý khóa / mở khóa / phân quyền / xóa tài khoản user
│   ├── includes/                       # Khung giao diện dùng chung trang Admin (Thành viên 5)
│   │   ├── footer.php                  # Footer Admin + nhúng script khởi tạo CKEditor/TinyMCE
│   │   ├── header.php                  # Header & thanh Topbar trang Admin
│   │   └── sidebar.php                 # Menu điều hướng dọc (Sidebar) của trang Admin
│   ├── categories.php                  # Trang giao diện & bảng quản lý Danh mục / Giải đấu
│   ├── comments.php                    # Trang giao diện & bảng quản lý Bình luận
│   ├── index.php                       # Trang Dashboard thống kê tổng quan hệ thống
│   ├── post_form.php                   # Form Thêm / Sửa bài viết (nhúng Editor + chọn upload nhiều ảnh)
│   ├── posts.php                       # Trang danh sách quản lý Bài viết
│   └── users.php                       # Trang danh sách quản lý Người dùng (Khóa / Xóa user)
│
├── api/                                # API / Xử lý tương tác phía Người dùng (Thành viên 3)
│   ├── comment_action.php              # Xử lý gửi bình luận mới & xóa bình luận phía người dùng
│   └── posts_api.php                   # API/PHP trả danh sách bài mới, lọc giải đấu, tìm kiếm, phân trang
│
├── assets/                             # Tài nguyên tĩnh Giao diện (Thành viên 4 & Thành viên 5)
│   ├── css/
│   │   ├── admin.css                   # CSS giao diện Dashboard & bảng quản trị Admin (Thành viên 5)
│   │   └── style.css                   # CSS giao diện trang người dùng Responsive (Thành viên 4)
│   └── js/
│       ├── admin.js                    # JS khởi tạo CKEditor/TinyMCE, preview nhiều ảnh, xác nhận xóa
│       └── main.js                     # JS tương tác trang người dùng (menu mobile, album ảnh, form)
│
├── auth/                               # Module Xác thực & Tài khoản (Thành viên 1 & Thành viên 4)
│   ├── login.php                       # Trang & xử lý Đăng nhập (phân luồng Admin / User)
│   ├── logout.php                      # Xử lý Đăng xuất & hủy Session
│   └── register.php                    # Trang & xử lý Đăng ký tài khoản người dùng mới
│
├── config/                             # Cấu hình cốt lõi hệ thống (Thành viên 1 - Leader)
│   ├── config.php                      # Khai báo hằng số hệ thống (BASE_URL, session, đường dẫn images/)
│   └── database.php                    # Kết nối PHP với MySQL (PDO / MySQLi)
│
├── database/                           # Cơ sở dữ liệu MySQL (Thành viên 1 - Leader)
│   └── football_news.sql               # File SQL khởi tạo các bảng, khóa ngoại và dữ liệu mẫu
│
├── docs/                               # Tài liệu thiết kế, Sơ đồ & Báo cáo (Thành viên 1 & Thành viên 5)
│   ├── bao-cao-va-danh-gia.md          # Nơi lưu slide báo cáo (.ppt/.pdf) & bảng đánh giá 5 thành viên
│   └── erd-usecase.md                  # Sơ đồ ERD, sơ đồ Use Case & kiến trúc hệ thống
│
├── images/                             # Thư mục lưu trữ hình ảnh upload của dự án (Thành viên 2)
│   ├── avatars/                        # Lưu ảnh đại diện tài khoản người dùng
│   │   └── .gitkeep
│   └── posts/                          # Lưu ảnh bìa & danh sách nhiều ảnh đính kèm của bài viết
│       └── .gitkeep
│
├── includes/                           # Các thư viện PHP & Layout dùng chung
│   ├── auth_middleware.php             # Kiểm tra đăng nhập & chặn quyền truy cập trái phép (TV1)
│   ├── footer.php                      # Footer giao diện trang người dùng (TV4)
│   ├── functions.php                   # Hàm tiện ích chung: tạo slug, format ngày giờ, flash message (TV1)
│   ├── header.php                      # Header + Navbar giải đấu + Thanh tìm kiếm trang người dùng (TV4)
│   ├── pagination.php                  # Hàm tính toán & hiển thị thanh Phân trang (TV3)
│   ├── post_queries.php                # Hàm truy vấn bài mới, lọc giải đấu, tìm kiếm, tăng view (TV3)
│   └── upload_helper.php               # Hàm xử lý upload nhiều ảnh lưu vào thư mục images/ (TV2)
│
├── .gitignore                          # Cấu hình bỏ qua file tạm khi đẩy code lên GitHub
├── category.php                        # Trang danh sách bài viết theo Giải đấu / Danh mục (TV3 & TV4)
├── index.php                           # Trang chủ: Tin nổi bật, tin mới nhất, tin theo giải đấu (TV3 & TV4)
├── post.php                            # Trang chi tiết bài viết + Album ảnh + Tăng lượt xem + Bình luận (TV3 & TV4)
├── README.md                           # Tài liệu hướng dẫn cấu trúc repo & phân công nhóm
└── search.php                          # Trang tìm kiếm bài viết theo từ khóa + Phân trang (TV3 & TV4)
```

---

## 👥 3. Phân Công Công Việc & Ánh Xạ File Cho 5 Thành Viên

Bảng dưới đây đối chiếu đúng nhiệm vụ trong bản phân công và chỉ rõ **ai làm việc trên những file nào** để không chồng chéo code:

| Thành viên | Vai trò chính | Chi tiết công việc theo đề bài | Các file / thư mục phụ trách chính |
| :--- | :--- | :--- | :--- |
| **Thành viên 1**<br>*(Leader)* | Quản lý dự án, Git/GitHub, Database, Tích hợp, Auth & Phân quyền | • Vẽ sơ đồ ERD / Use Case.<br>• Tạo & quản lý repo GitHub.<br>• Thiết kế Database MySQL.<br>• Code module Đăng nhập, Đăng xuất, Đăng ký, Phân quyền (`Admin`/`User`).<br>• Gộp code (`merge`), kiểm thử tổng thể và deploy hosting. | • `config/config.php`<br>• `config/database.php`<br>• `database/football_news.sql`<br>• `includes/auth_middleware.php`<br>• `includes/functions.php`<br>• `auth/login.php`, `auth/register.php`, `auth/logout.php` *(phần logic)*<br>• `docs/erd-usecase.md` |
| **Thành viên 2**<br>*(Backend Admin)* | CRUD bài viết, danh mục, người dùng & tính năng nâng cao | • Trang Admin: Xử lý Thêm / Sửa / Xóa bài viết & danh mục.<br>• Tích hợp trình soạn thảo Editor (`CKEditor` hoặc `TinyMCE`).<br>• Xử lý **upload nhiều ảnh** lưu vào thư mục `images/`.<br>• Xử lý khóa / mở khóa / xóa tài khoản user & quản lý bình luận. | • `includes/upload_helper.php`<br>• `admin/actions/post_action.php`<br>• `admin/actions/category_action.php`<br>• `admin/actions/user_action.php`<br>• `admin/actions/comment_action.php`<br>• Phối hợp gắn dữ liệu vào `admin/*.php` & `images/posts/` |
| **Thành viên 3**<br>*(Backend User)* | Xử lý dữ liệu phía người dùng | • API / PHP lấy danh sách bài mới, tin nổi bật.<br>• Lọc bài viết theo giải đấu / danh mục.<br>• Tìm kiếm bài viết theo từ khóa.<br>• Xử lý **phân trang (Pagination)**.<br>• Lấy chi tiết bài viết, tự động **tăng lượt xem** (`views`).<br>• Xử lý gửi / xóa bình luận. | • `includes/post_queries.php`<br>• `includes/pagination.php`<br>• `api/posts_api.php`<br>• `api/comment_action.php`<br>• Phối hợp đổ dữ liệu vào `index.php`, `category.php`, `post.php`, `search.php` |
| **Thành viên 4**<br>*(Frontend User)* | Giao diện trang người dùng (Responsive) | • Thiết kế giao diện Trang chủ (tin nổi bật, tin theo giải đấu).<br>• Giao diện Trang danh mục, Trang chi tiết bài viết, Trang tìm kiếm.<br>• Giao diện Form đăng nhập / đăng ký.<br>• Đảm bảo hiển thị Responsive tốt trên cả máy tính và điện thoại. | • `includes/header.php`, `includes/footer.php`<br>• `index.php`, `category.php`, `post.php`, `search.php` *(phần HTML/CSS/UI)*<br>• `auth/login.php`, `auth/register.php` *(phần giao diện form)*<br>• `assets/css/style.css`<br>• `assets/js/main.js` |
| **Thành viên 5**<br>*(Frontend Admin + Báo cáo)* | Giao diện Admin + Slide thuyết trình | • Thiết kế giao diện Dashboard / Bảng quản trị Admin.<br>• Thu thập dữ liệu tin tức mẫu.<br>• Vẽ sơ đồ hệ thống / database cho báo cáo.<br>• Làm slide báo cáo (`.ppt` hoặc `.pdf`).<br>• Ghi nhận bảng đánh giá mức độ hoàn thành của 5 người. | • `admin/includes/header.php`, `sidebar.php`, `footer.php`<br>• `admin/index.php`, `posts.php`, `post_form.php`, `categories.php`, `users.php`, `comments.php` *(phần giao diện UI)*<br>• `assets/css/admin.css`, `assets/js/admin.js`<br>• `docs/bao-cao-va-danh-gia.md` + file Slide báo cáo |

---

## 🗄️ 4. Gợi Ý Cấu Trúc Bảng Cơ Sở Dữ Liệu (MySQL)

Để 5 thành viên thống nhất tên bảng trước khi code, **Thành viên 1** có thể thiết kế `database/football_news.sql` gồm 5 bảng chính sau:

1. **`users`** *(Tài khoản & Phân quyền)*: `id`, `username`, `full_name`, `email`, `password`, `avatar`, `role` (`admin` | `user`), `status` (`active` | `locked`), `created_at`.
2. **`categories`** *(Danh mục / Giải đấu bóng đá — VD: Ngoại Hạng Anh, Champions League, La Liga, V-League, Chuyển Nhượng)*: `id`, `name`, `slug`, `description`, `created_at`.
3. **`posts`** *(Bài viết tin tức)*: `id`, `category_id`, `author_id`, `title`, `slug`, `summary`, `content` *(lưu HTML từ CKEditor/TinyMCE)*, `thumbnail`, `is_featured`, `views`, `status`, `created_at`, `updated_at`.
4. **`post_images`** *(Lưu nhiều ảnh của 1 bài viết)*: `id`, `post_id`, `image_path` *(đường dẫn trong `images/posts/...`)*, `caption`, `created_at`.
5. **`comments`** *(Bình luận bài viết)*: `id`, `post_id`, `user_id`, `content`, `created_at`.

---

## 🌿 5. Quy Trình Làm Việc Nhóm Với Git / GitHub

Để tránh lỗi đè code khi 5 người cùng làm việc:

1. **Clone dự án về thư mục `htdocs` (XAMPP) hoặc `www` (Laragon):**
   ```bash
   git clone <link-repo-github-cua-nhom>
   cd lap-trinh-web_tin-tuc-bong-da
   ```
2. **Mỗi thành viên tạo nhánh (`branch`) riêng theo vai trò của mình:**
   - Thành viên 1: `git checkout -b feature/tv1-database-auth`
   - Thành viên 2: `git checkout -b feature/tv2-backend-admin`
   - Thành viên 3: `git checkout -b feature/tv3-backend-user`
   - Thành viên 4: `git checkout -b feature/tv4-frontend-user`
   - Thành viên 5: `git checkout -b feature/tv5-frontend-admin`
3. **Commit & Push nhánh cá nhân lên GitHub, tạo Pull Request để Thành viên 1 (Leader) review và `merge` vào `main`:**
   ```bash
   git add .
   git commit -m "Mo ta ngan gon phan viec vua hoan thanh"
   git push -u origin <ten-nhanh-cua-ban>
   ```
4. **Cập nhật code mới nhất từ nhánh `main` trước mỗi buổi code mới:**
   ```bash
   git checkout main
   git pull origin main
   ```

---

## 🚀 6. Hướng Dẫn Chạy Dự Án Trên Máy Cá Nhân

1. Cài đặt **XAMPP** hoặc **Laragon** (PHP >= 8.0, MySQL/MariaDB).
2. Đặt thư mục `lap-trinh-web_tin-tuc-bong-da` vào `C:\xampp\htdocs\` (hoặc `C:\laragon\www\`).
3. Khởi động **Apache** và **MySQL**, mở `http://localhost/phpmyadmin`, tạo database và import file `database/football_news.sql` (sau khi Thành viên 1 hoàn thiện).
4. Kiểm tra thông tin kết nối DB trong `config/config.php` & `config/database.php`.
5. Truy cập trình duyệt:
   - **Trang người dùng:** `http://localhost/lap-trinh-web_tin-tuc-bong-da/`
   - **Trang quản trị Admin:** `http://localhost/lap-trinh-web_tin-tuc-bong-da/admin/`
