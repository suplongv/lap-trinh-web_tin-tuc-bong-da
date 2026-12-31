# ⚽ Website Tin Tức Bóng Đá

Hệ thống **Website Tin Tức Đá Bóng** là nền tảng cập nhật tin tức thể thao, lịch sử trận đấu, chuyển nhượng và bình luận bóng đá trong nước & quốc tế. Dự án được xây dựng theo hướng tách biệt rõ ràng giữa tầng giao diện (Frontend), tầng xử lý dữ liệu (Backend PHP) và cơ sở dữ liệu quan hệ (MySQL), giúp mã nguồn trực quan, dễ đọc hiểu, dễ bảo trì và mở rộng.

---

## 📖 Mục Lục

1. [Giới Thiệu Hệ Thống](#-1-giới-thiệu-hệ-thống)
2. [Công Nghệ Sử Dụng](#-2-công-nghệ-sử-dụng)
3. [Tính Năng Chính](#-3-tính-năng-chính)
4. [Kiến Trúc & Luồng Hoạt Động](#-4-kiến-trúc--luồng-hoạt-động)
5. [Cấu Trúc Thư Mục Mã Nguồn (Source Tree)](#-5-cấu-trúc-thư-mục-mã-nguồn-source-tree)
6. [Thiết Kế Cơ Sở Dữ Liệu](#-6-thiết-kế-cơ-sở-dữ-liệu)
7. [Hướng Dẫn Cài Đặt & Chạy Dự Án](#-7-hướng-dẫn-cài-đặt--chạy-dự-án)
8. [Phân Công Nhóm & Quy Trình Phối Hợp Git](#-8-phân-công-nhóm--quy-trình-phối-hợp-git)

---

## 🎯 1. Giới Thiệu Hệ Thống

Dự án thuộc nhóm đề tài **Website tin tức**, tập trung vào lĩnh vực **tin tức bóng đá** với hai phân hệ chính:

- **Trang Độc giả (Client / User Portal):** Cung cấp giao diện đọc báo hiện đại, tối ưu hiển thị trên cả máy tính lẫn điện thoại (Responsive), cho phép theo dõi tin tâm điểm, lọc tin theo từng giải đấu, tìm kiếm bài viết và tương tác bình luận.
- **Trang Quản trị (Admin Dashboard):** Cung cấp công cụ cho ban biên tập và quản trị viên thống kê số liệu, soạn thảo bài viết đa phương tiện, tải lên bộ sưu tập nhiều hình ảnh trận đấu, quản lý chuyên mục giải đấu và kiểm soát tài khoản người dùng.

---

## 🛠️ 2. Công Nghệ Sử Dụng

| Thành phần | Công nghệ / Thư viện | Mục đích sử dụng |
| :--- | :--- | :--- |
| **Backend** | PHP (8.x khuyến nghị) | Xử lý nghiệp vụ máy chủ, xác thực phiên (Session), API và truy vấn dữ liệu |
| **Cơ sở dữ liệu** | MySQL / MariaDB (`utf8mb4`) | Lưu trữ người dùng, danh mục giải đấu, bài viết, thư viện ảnh và bình luận |
| **Frontend** | HTML5, CSS3, JavaScript | Xây dựng cấu trúc trang, hiệu ứng tương tác và kiểm tra dữ liệu biểu mẫu |
| **UI Framework** | Bootstrap 5 *(hoặc Tailwind CSS)* | Thiết kế giao diện hiện đại, đồng bộ và chuẩn Responsive đa thiết bị |
| **Rich Text Editor** | CKEditor / TinyMCE | Trình soạn thảo nội dung bài viết trực quan trong trang quản trị |
| **Quản lý mã nguồn** | Git & GitHub | Quản lý phiên bản, làm việc nhóm theo nhánh (`branch`) và gộp mã (`merge`) |

---

## ✨ 3. Tính Năng Chính

### 🌐 Phân hệ Người dùng (Độc giả)
- **Trang chủ tin tức:** Hiển thị bài viết tâm điểm (tin nổi bật), danh sách tin mới nhất và các chuyên mục theo từng giải đấu (Ngoại Hạng Anh, Champions League, La Liga, Bóng đá Việt Nam, Chuyển nhượng...).
- **Lọc theo danh mục / giải đấu:** Xem toàn bộ bài viết thuộc một giải đấu cụ thể.
- **Tìm kiếm & Phân trang (Pagination):** Tìm bài viết theo từ khóa và chia trang danh sách tin tức rõ ràng, tối ưu tốc độ tải trang.
- **Chi tiết bài viết:** Đọc nội dung định dạng đa phương tiện, xem album nhiều hình ảnh đính kèm của trận đấu, gợi ý tin liên quan và **tự động tăng lượt xem (`views`)**.
- **Bình luận tương tác:** Người dùng đã đăng nhập có thể gửi bình luận thảo luận dưới bài viết và xóa bình luận của chính mình.

### 🔐 Phân hệ Xác thực & Phân quyền (Auth)
- **Đăng ký & Đăng nhập:** Tạo tài khoản độc giả mới, mã hóa mật khẩu an toàn và quản lý phiên đăng nhập.
- **Đăng xuất:** Hủy phiên làm việc an toàn.
- **Phân quyền truy cập (`Admin` / `User`):** Kiểm soát chặt chẽ quyền hạn; chặn người dùng thường hoặc khách vãng lai truy cập khu vực `/admin/`, đồng thời chặn đăng nhập đối với tài khoản bị khóa.

### ⚙️ Phân hệ Quản trị (Admin)
- **Dashboard tổng quan:** Thống kê nhanh tổng số bài viết, danh mục, người dùng, bình luận và tổng lượt xem.
- **Quản lý bài viết (Full CRUD):** Thêm, xem, sửa, xóa bài viết; tích hợp trình soạn thảo **CKEditor / TinyMCE**.
- **Upload nhiều ảnh:** Hỗ trợ tải lên ảnh đại diện và nhiều ảnh chi tiết cho một bài viết, lưu trữ trực tiếp vào thư mục `images/posts/`.
- **Quản lý danh mục (Full CRUD):** Thêm, sửa, xóa các chuyên mục / giải đấu bóng đá.
- **Quản lý người dùng & bình luận:** Phân quyền, khóa/mở khóa hoặc xóa tài khoản vi phạm; kiểm duyệt và xóa bình luận spam.

---

## 🏗️ 4. Kiến Trúc & Luồng Hoạt Động

Mã nguồn được tổ chức theo hướng **Modular PHP** (tách biệt cấu hình, hàm truy vấn, xử lý hành động và giao diện hiển thị) để bất kỳ ai tiếp cận dự án cũng dễ dàng lần theo luồng chạy:

```text
[Trình duyệt Người dùng / Admin]
        │
        ├──► Trang Giao diện gốc (index.php, category.php, post.php, search.php)
        │         └── Gọi hàm đọc dữ liệu từ: includes/post_queries.php & includes/pagination.php
        │         └── Gửi bình luận / lấy JSON qua: api/comment_action.php & api/posts_api.php
        │
        ├──► Xác thực (auth/login.php, auth/register.php, auth/logout.php)
        │         └── Kiểm tra quyền truy cập qua: includes/auth_middleware.php
        │
        └──► Khu vực Quản trị (admin/*.php)
                  └── Giao diện dùng chung: admin/includes/ (header, sidebar, footer)
                  └── Gửi Form xử lý CRUD tới: admin/actions/*_action.php
                  └── Xử lý lưu nhiều file ảnh qua: includes/upload_helper.php ──► images/posts/
                                │
                                ▼
             [config/database.php ──► MySQL Database]
```

---

## 📂 5. Cấu Trúc Thư Mục Mã Nguồn (Source Tree)

```text
lap-trinh-web_tin-tuc-bong-da/
├── admin/                              # Phân hệ Quản trị hệ thống (Admin Panel)
│   ├── actions/                        # Các file xử lý nghiệp vụ Backend (nhận request POST/GET)
│   │   ├── category_action.php         # Xử lý Thêm / Sửa / Xóa danh mục giải đấu
│   │   ├── comment_action.php          # Xử lý kiểm duyệt / xóa bình luận vi phạm
│   │   ├── post_action.php             # Xử lý Thêm / Sửa / Xóa bài viết, lưu nội dung Editor & nhiều ảnh
│   │   └── user_action.php             # Xử lý khóa / mở khóa / phân quyền / xóa tài khoản người dùng
│   ├── includes/                       # Các thành phần giao diện dùng chung của trang Admin
│   │   ├── footer.php                  # Chân trang Admin & nhúng script khởi tạo Editor
│   │   ├── header.php                  # Đầu trang & thanh công cụ Topbar Admin
│   │   └── sidebar.php                 # Thanh điều hướng dọc (Sidebar Menu) của Admin
│   ├── categories.php                  # Trang giao diện quản lý Danh mục / Giải đấu
│   ├── comments.php                    # Trang giao diện quản lý Bình luận độc giả
│   ├── index.php                       # Trang Dashboard thống kê số liệu tổng quan
│   ├── post_form.php                   # Trang biểu mẫu Thêm / Sửa bài viết (Editor + Upload nhiều ảnh)
│   ├── posts.php                       # Trang danh sách & bộ lọc quản lý Bài viết
│   └── users.php                       # Trang danh sách quản lý Tài khoản người dùng
│
├── api/                                # Các điểm cuối xử lý dữ liệu & tương tác phía Người dùng
│   ├── comment_action.php              # Xử lý gửi bình luận mới và xóa bình luận cá nhân
│   └── posts_api.php                   # API trả dữ liệu danh sách bài mới, lọc giải đấu, tìm kiếm, phân trang
│
├── assets/                             # Tài nguyên tĩnh phục vụ giao diện (Frontend Assets)
│   ├── css/
│   │   ├── admin.css                   # Định dạng giao diện cho trang Dashboard & bảng quản trị
│   │   └── style.css                   # Định dạng giao diện trang đọc tin tức (Responsive)
│   └── js/
│       ├── admin.js                    # Khởi tạo CKEditor/TinyMCE, xem trước nhiều ảnh upload, xác nhận xóa
│       └── main.js                     # Hiệu ứng giao diện người dùng, menu di động, xem album ảnh
│
├── auth/                               # Phân hệ Xác thực tài khoản (Authentication)
│   ├── login.php                       # Giao diện & xử lý Đăng nhập hệ thống
│   ├── logout.php                      # Xử lý Đăng xuất & hủy phiên làm việc
│   └── register.php                    # Giao diện & xử lý Đăng ký tài khoản mới
│
├── config/                             # Cấu hình nền tảng của ứng dụng
│   ├── config.php                      # Hằng số hệ thống (BASE_URL, múi giờ, giới hạn upload, phân trang)
│   └── database.php                    # Thiết lập kết nối PHP tới MySQL
│
├── database/                           # Lưu trữ kịch bản Cơ sở dữ liệu
│   └── football_news.sql               # File SQL khởi tạo cấu trúc bảng, khóa ngoại và dữ liệu mẫu
│
├── docs/                               # Tài liệu phân tích thiết kế & báo cáo dự án
│   ├── bao-cao-va-danh-gia.md          # Tài liệu tổng hợp báo cáo, slide thuyết trình & đánh giá tiến độ
│   └── erd-usecase.md                  # Sơ đồ thực thể liên kết (ERD), Use Case & kiến trúc hệ thống
│
├── images/                             # Thư mục lưu trữ hình ảnh tải lên của hệ thống
│   ├── avatars/                        # Chứa ảnh đại diện của người dùng
│   │   └── .gitkeep
│   └── posts/                          # Chứa ảnh bìa và bộ sưu tập nhiều ảnh đính kèm của bài viết
│       └── .gitkeep
│
├── includes/                           # Thư viện hàm dùng chung & bố cục giao diện người dùng
│   ├── auth_middleware.php             # Hàm kiểm tra trạng thái đăng nhập và phân quyền Admin/User
│   ├── footer.php                      # Chân trang giao diện độc giả
│   ├── functions.php                   # Hàm tiện ích chung (tạo slug URL, định dạng ngày giờ, chống XSS)
│   ├── header.php                      # Đầu trang, thanh menu giải đấu & ô tìm kiếm cho độc giả
│   ├── pagination.php                  # Bộ tính toán trang (LIMIT/OFFSET) & tạo thanh phân trang HTML
│   ├── post_queries.php                # Tập hợp hàm truy vấn bài viết, danh mục, tìm kiếm và tăng lượt xem
│   └── upload_helper.php               # Bộ hàm kiểm tra & lưu nhiều file ảnh vào thư mục images/
│
├── .gitignore                          # Danh sách file tạm / cấu hình cục bộ không đẩy lên Git
├── category.php                        # Trang hiển thị tin tức theo từng Giải đấu / Danh mục
├── index.php                           # Trang chủ Website tin tức bóng đá
├── post.php                            # Trang xem chi tiết bài viết, thư viện ảnh & bình luận
├── README.md                           # Tài liệu giới thiệu và hướng dẫn sử dụng dự án
└── search.php                          # Trang tìm kiếm bài viết theo từ khóa
```

---

## 🗄️ 6. Thiết Kế Cơ Sở Dữ Liệu

Cơ sở dữ liệu MySQL (định nghĩa tại `database/football_news.sql`) bao gồm **5 bảng cốt lõi** liên kết chặt chẽ qua khóa ngoại:

| Tên bảng | Vai trò | Các trường dữ liệu tiêu biểu |
| :--- | :--- | :--- |
| **`users`** | Quản lý tài khoản & phân quyền | `id` (PK), `username`, `full_name`, `email`, `password`, `avatar`, `role` (`admin` / `user`), `status` (`active` / `locked`), `created_at` |
| **`categories`** | Danh mục / Giải đấu bóng đá | `id` (PK), `name`, `slug`, `description`, `created_at` |
| **`posts`** | Nội dung bài viết tin tức | `id` (PK), `category_id` (FK), `author_id` (FK), `title`, `slug`, `summary`, `content` *(HTML từ Editor)*, `thumbnail`, `is_featured`, `views`, `status`, `created_at`, `updated_at` |
| **`post_images`** | Thư viện nhiều ảnh của bài viết | `id` (PK), `post_id` (FK), `image_path` *(lưu đường dẫn trong `images/posts/`)*, `caption`, `created_at` |
| **`comments`** | Bình luận của độc giả | `id` (PK), `post_id` (FK), `user_id` (FK), `content`, `created_at` |

---

## 🚀 7. Hướng Dẫn Cài Đặt & Chạy Dự Án

### Yêu cầu môi trường
- **XAMPP**, **Laragon**, **WAMP** hoặc môi trường cài sẵn **PHP >= 8.0** và **MySQL / MariaDB**.
- Trình duyệt web hiện đại (Chrome, Edge, Firefox, Safari).

### Các bước cài đặt
1. **Sao chép mã nguồn (Clone repository)** vào thư mục gốc của Web Server (`C:\xampp\htdocs\` với XAMPP hoặc `C:\laragon\www\` với Laragon):
   ```bash
   git clone https://github.com/suplongv/lap-trinh-web_tin-tuc-bong-da.git
   cd lap-trinh-web_tin-tuc-bong-da
   ```
2. **Khởi tạo Cơ sở dữ liệu:**
   - Bật dịch vụ **Apache** và **MySQL** trong bảng điều khiển XAMPP / Laragon.
   - Truy cập `http://localhost/phpmyadmin`, tạo cơ sở dữ liệu mới (ví dụ: `football_news_db` với bảng mã `utf8mb4_unicode_ci`).
   - Nhập (`Import`) file `database/football_news.sql` vào cơ sở dữ liệu vừa tạo.
3. **Cấu hình kết nối:**
   - Kiểm tra và cập nhật thông số `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS` trong `config/config.php` và `config/database.php` cho khớp với máy của bạn.
4. **Đảm bảo quyền ghi thư mục ảnh:**
   - Kiểm tra thư mục `images/posts/` và `images/avatars/` có quyền ghi (`write`) để chức năng upload nhiều ảnh hoạt động bình thường.
5. **Truy cập ứng dụng trên trình duyệt:**
   - **Trang độc giả:** `http://localhost/lap-trinh-web_tin-tuc-bong-da/`
   - **Trang quản trị Admin:** `http://localhost/lap-trinh-web_tin-tuc-bong-da/admin/`

---

## 👥 8. Phân Công Nhóm & Quy Trình Phối Hợp Git

Dự án được tổ chức phát triển theo mô hình nhóm **5 thành viên**, mỗi thành viên phụ trách một mảng chuyên môn độc lập để tối ưu hiệu suất và hạn chế xung đột mã nguồn:

| Vai trò | Phạm vi phụ trách | Nhiệm vụ chi tiết | Nhóm file đảm nhận chính |
| :--- | :--- | :--- | :--- |
| **Thành viên 1**<br>*(Team Leader)* | Quản lý dự án, Git/GitHub, Database, Tích hợp, Auth & Phân quyền | Thiết kế sơ đồ ERD/Use Case; quản lý repo GitHub; xây dựng CSDL; lập trình Đăng ký, Đăng nhập, Đăng xuất, Phân quyền (`Admin`/`User`); gộp code (`merge`), kiểm thử tổng thể và triển khai hosting. | `config/*`, `database/football_news.sql`, `includes/auth_middleware.php`, `includes/functions.php`, `auth/*` *(xử lý logic)*, `docs/erd-usecase.md` |
| **Thành viên 2**<br>*(Backend Admin)* | CRUD quản trị & Tính năng nâng cao | Lập trình Thêm/Sửa/Xóa bài viết & danh mục trong trang Admin; tích hợp Editor (`CKEditor`/`TinyMCE`); xử lý upload nhiều ảnh lưu vào `images/`; khóa/mở khóa/xóa tài khoản người dùng & kiểm duyệt bình luận. | `includes/upload_helper.php`, `admin/actions/*`, phối hợp xử lý dữ liệu trong `admin/*.php` & `images/posts/` |
| **Thành viên 3**<br>*(Backend User)* | Xử lý dữ liệu phía người dùng | Xây dựng API/PHP lấy bài viết mới, tin nổi bật, lọc theo giải đấu/danh mục, tìm kiếm theo từ khóa, xử lý **phân trang**, lấy chi tiết bài viết, tăng lượt xem và gửi/xóa bình luận. | `includes/post_queries.php`, `includes/pagination.php`, `api/*`, phối hợp đổ dữ liệu ra các trang gốc `*.php` |
| **Thành viên 4**<br>*(Frontend User)* | Giao diện người dùng (Responsive) | Thiết kế giao diện Trang chủ (tin nổi bật, tin theo giải), Trang danh mục, Trang chi tiết bài viết, Trang tìm kiếm và biểu mẫu Đăng nhập/Đăng ký hiển thị tốt trên cả máy tính & điện thoại. | `includes/header.php`, `includes/footer.php`, `index.php`, `category.php`, `post.php`, `search.php`, `assets/css/style.css`, `assets/js/main.js` |
| **Thành viên 5**<br>*(Frontend Admin & Báo cáo)* | Giao diện Admin & Tài liệu thuyết trình | Thiết kế giao diện Dashboard và các bảng quản trị Admin; thu thập dữ liệu mẫu; vẽ sơ đồ hệ thống/database cho báo cáo; chuẩn bị slide thuyết trình (`.ppt`/`.pdf`) và bảng đánh giá tiến độ nhóm. | `admin/includes/*`, giao diện `admin/*.php`, `assets/css/admin.css`, `assets/js/admin.js`, `docs/bao-cao-va-danh-gia.md` |

### Quy ước nhánh làm việc (Git Branching)
Mỗi tính năng hoặc phân hệ được phát triển trên nhánh riêng (`feature/...`), sau đó tạo **Pull Request** về nhánh `main` để kiểm tra trước khi hợp nhất:

```bash
# 1. Cập nhật code mới nhất từ nhánh chính
git checkout main
git pull origin main

# 2. Tạo và chuyển sang nhánh tính năng riêng (ví dụ: feature/auth, feature/admin-crud, feature/user-ui...)
git checkout -b feature/<ten-chuc-nang>

# 3. Lưu thay đổi và đẩy nhánh lên GitHub để tạo Pull Request
git add .
git commit -m "feat: mo ta ngan gon chuc nang vua hoan thanh"
git push -u origin feature/<ten-chuc-nang>
```
