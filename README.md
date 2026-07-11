# OX En Provence - Hệ thống Bán lẻ Mỹ phẩm Chính hãng

Chào mừng bạn đến với **OX En Provence**, một dự án website thương mại điện tử cao cấp chuyên kinh doanh và quản lý các sản phẩm mỹ phẩm chính hãng. Dự án được phát triển với mô hình Full-stack, cung cấp giao diện mua sắm sang trọng, mượt mà dành cho khách hàng cùng hệ thống quản trị (Admin Dashboard) mạnh mẽ, trực quan.

---

## 📌 Tổng quan dự án

Dự án được phân chia rõ ràng thành 3 thành phần chính:
1. **Frontend**: Giao diện người dùng thuần túy (Vanilla HTML/CSS/JS) với phong cách thiết kế hiện đại, hiệu ứng Glassmorphism sang trọng và khả năng tương thích cao trên nhiều thiết bị (Responsive).
2. **Backend**: API Server xây dựng bằng Node.js & Express, sử dụng Prisma ORM để quản lý và tương tác với cơ sở dữ liệu.
3. **Cơ sở dữ liệu (Database)**: Microsoft SQL Server, lưu trữ thông tin sản phẩm, thương hiệu, danh mục, người dùng, giỏ hàng, đơn hàng và các đánh giá sản phẩm.

---

## 🛠️ Công nghệ sử dụng

### Frontend (Giao diện người dùng)
- **HTML5 & CSS3**: Cấu trúc và thiết kế giao diện tùy biến (Vanilla CSS), không dùng framework CSS để tối ưu hóa hiệu suất và tự do thiết kế.
- **JavaScript (ES6+)**: Xử lý logic nghiệp vụ phía máy khách, hiệu ứng giao diện, giỏ hàng, và gọi API không đồng bộ qua `fetch()`.
- **Thư viện tích hợp**: FontAwesome 6 (icon), Google Fonts (Playfair Display & Montserrat).

### Backend (Máy chủ dịch vụ)
- **Node.js & Express**: Framework nền tảng xây dựng RESTful APIs.
- **Prisma Client (ORM)**: Đồng bộ cấu trúc dữ liệu và thực thi các câu lệnh truy vấn SQL Server hiệu quả, an toàn.
- **BcryptJS**: Mã hóa mật khẩu người dùng trước khi lưu trữ.
- **JSON Web Token (JWT)**: Xác thực người dùng và phân quyền (User/Admin).
- **CORS & Dotenv**: Hỗ trợ chia sẻ tài nguyên giữa các nguồn khác nhau và quản lý biến môi trường.

### Database (Cơ sở dữ liệu)
- **Microsoft SQL Server**: Hệ quản trị cơ sở dữ liệu quan hệ mạnh mẽ.
- **Prisma Schema**: Định nghĩa các bảng vật lý và mối quan hệ (1-n, n-n) giữa các thực thể trực tiếp bằng mã nguồn.

---

## 📂 Cấu trúc thư mục dự án

```text
doantotnghiep/
├── backend/                  # Mã nguồn server API (Node.js & Prisma)
│   ├── prisma/
│   │   └── schema.prisma     # Định nghĩa cấu trúc database cho Prisma
│   ├── src/
│   │   ├── controllers/      # Bộ điều khiển xử lý logic nghiệp vụ cho từng route
│   │   ├── middlewares/      # Middleware xác thực token JWT & kiểm tra vai trò
│   │   ├── routes/           # Định nghĩa các endpoints cho API
│   │   ├── utils/            # Các hàm tiện ích dùng chung
│   │   ├── db-seed.js        # Script khởi tạo dữ liệu mẫu (seeding)
│   │   ├── server.js         # Điểm khởi đầu của ứng dụng Backend
│   │   └── check-users.js    # Script kiểm tra người dùng trong DB
│   ├── uploads/              # Nơi chứa ảnh sản phẩm được tải lên
│   ├── .env                  # Cấu hình biến môi trường và kết nối DB
│   └── package.json          # Quản lý dependencies của Node.js
│
├── frontend/                 # Giao diện người dùng tĩnh (HTML/CSS/JS)
│   ├── index.html            # Trang chủ chính của website
│   └── src/
│       ├── assets/           # Tài nguyên tĩnh gồm CSS (styles.css), ảnh, video hero
│       ├── components/       # Các khối giao diện dùng chung (Header, Footer)
│       ├── utils/            # Lớp dịch vụ API (api.js) và kịch bản giao diện (script.js)
│       └── views/            # Các trang giao diện chức năng
│           ├── Admin/        # Trang quản trị quản lý sản phẩm & đơn hàng (admin.html)
│           ├── Auth/         # Trang đăng ký / đăng nhập (login.html)
│           ├── Cart/         # Trang giỏ hàng và thanh toán (cart.html)
│           ├── Orders/       # Trang danh sách đơn hàng đã mua (orders.html)
│           ├── Product/      # Trang chi tiết sản phẩm (product.html)
│           └── OXAndYou/     # Trang blog, giới thiệu thương hiệu (oxandyou.html)
│
└── cosodulieu/               # Thư mục chứa file vật lý của SQL Server (.mdf & .ldf)
```

---

## ✨ Các tính năng nổi bật

### 1. Phân hệ Khách hàng (Client Portal)
* **Trang chủ lôi cuốn**: Banner video chuyển động, thông điệp thương hiệu, danh sách các danh mục và sản phẩm nổi bật trực quan.
* **Bộ lọc thông minh**: Tìm kiếm sản phẩm trực tiếp hoặc lọc theo danh mục (Chăm sóc da, Tóc, Râu, Nước hoa, Trang điểm, v.v.).
* **Trang chi tiết sản phẩm**: Xem thông tin chi tiết, chọn số lượng, hiển thị trạng thái tồn kho, bộ sưu tập ảnh và các đánh giá từ khách hàng khác.
* **Hệ thống Giỏ hàng**:
  - Khi chưa đăng nhập: Giỏ hàng được lưu trữ tạm thời tại `localStorage`.
  - Khi đăng nhập thành công: Tự động đồng bộ giỏ hàng dưới local lên cơ sở dữ liệu phía Server.
* **Danh sách yêu thích (Wishlist)**: Đánh dấu các sản phẩm yêu thích để tiện theo dõi sau này.
* **Thanh toán đơn giản**: Điền thông tin giao nhận hàng và đặt hàng nhanh chóng bằng hình thức Ship COD.
* **Quản lý đơn hàng & Lịch sử mua sắm**: Người dùng có thể theo dõi danh sách đơn hàng đã mua kèm trạng thái thực tế (Đang xử lý, Đang giao, Đã hoàn thành).
* **Đánh giá sản phẩm**: Viết nhận xét và chấm điểm sao cho sản phẩm sau khi sử dụng.
* **Blog OX and You**: Cung cấp thông tin bổ ích về xu hướng làm đẹp và chăm sóc cơ thể.

### 2. Phân hệ Quản trị (Admin Dashboard)
* **Xác thực bảo mật 2 lớp**: Đăng nhập bằng tài khoản Admin chuyên dụng và nhập **Mã PIN bảo mật** (mặc định: `2026`) để truy cập khu vực quản trị.
* **Dashboard tổng quan**: Thống kê nhanh số lượng sản phẩm, doanh thu dự tính, số đơn hàng đang chờ duyệt.
* **Quản lý sản phẩm**:
  - Xem danh sách sản phẩm với các chỉ số tồn kho, mức giá.
  - Thêm mới sản phẩm (điền tên, chọn thương hiệu, danh mục, mô tả, giá cả, số lượng tồn kho và đính kèm hình ảnh).
  - Cập nhật thông tin chi tiết hoặc Xóa bỏ các sản phẩm không còn kinh doanh.
* **Quản lý đơn hàng**:
  - Tiếp nhận danh sách các đơn hàng từ khách mua.
  - Xem chi tiết danh sách sản phẩm cấu thành từng đơn hàng.
  - Thay đổi trạng thái đơn hàng (Duyệt đơn, Đang giao, Đã hoàn thành, Hủy đơn).

---

## 🚀 Hướng dẫn cài đặt và Khởi chạy dự án

Để dự án hoạt động trơn chu trên máy tính của bạn, vui lòng thực hiện tuần tự các bước cấu hình và cài đặt sau:

### Bước 1: Khởi động Cơ sở dữ liệu SQL Server
Bạn có thể lựa chọn 1 trong 2 cách sau để thiết lập cơ sở dữ liệu:
* **Cách 1 (Khuyên dùng)**: Sử dụng cơ chế tự động tạo bảng của Prisma. Hãy khởi động SQL Server trên máy bạn, tạo một cơ sở dữ liệu trống tên là `doanmypham`.
* **Cách 2**: Đính kèm (Attach) file cơ sở dữ liệu vật lý nằm trong thư mục [cosodulieu](file:///d:/Website/cosodulieu) (`doanmypham.mdf`) vào SQL Server Management Studio (SSMS) của bạn.

### Bước 2: Cấu hình biến môi trường Backend
1. Truy cập thư mục [backend](file:///d:/Website/backend).
2. Tạo hoặc sửa file `.env` đã có sẵn.
3. Thay đổi chuỗi kết nối `DATABASE_URL` cho đúng với cấu hình SQL Server trên máy của bạn (tên Server, Port, User, Password):
   ```env
   # Kết nối sử dụng tài khoản SQL Server Authentication
   DATABASE_URL="sqlserver://<TÊN_SERVER_HOẶC_IP>:<PORT>;database=doanmypham;user=<TÊN_USER>;password=<MẬT_KHẨU>;encrypt=true;trustServerCertificate=true;"
   
   # Hoặc kết nối Windows Authentication (nếu chạy local)
   DATABASE_URL="sqlserver://localhost:1433;database=doanmypham;integratedSecurity=true;trustServerCertificate=true;"
   
   PORT=5000
   JWT_SECRET=ox_shoppi_secret_key_2026
   JWT_EXPIRES_IN=7d
   ```

### Bước 3: Cài đặt và Chạy Backend
Mở Terminal tại thư mục [backend](file:///d:/Website/backend) và chạy lần lượt các lệnh sau:

1. **Cài đặt các gói phụ thuộc (Dependencies)**:
   ```bash
   npm install
   ```

2. **Khởi tạo cấu trúc bảng tự động vào SQL Server**:
   ```bash
   npx prisma db push --force-reset
   ```

3. **Tạo Prisma Client để mã nguồn nhận diện mô hình dữ liệu**:
   ```bash
   npx prisma generate
   ```

4. **Nạp dữ liệu mẫu (Seeding) gồm danh mục, nhãn hàng & 50 sản phẩm mẫu**:
   ```bash
   node src/db-seed.js
   ```
   *Đợi màn hình hiển thị thông báo `✅ Đã seed thành công...` là hoàn tất.*

5. **Khởi động server Backend ở chế độ phát triển (Development)**:
   ```bash
   npm run dev
   ```
   *Hệ thống sẽ chạy tại địa chỉ: `http://localhost:5000`.*

### Bước 4: Khởi chạy giao diện Frontend
Vì Frontend được thiết kế bằng mã nguồn tĩnh, bạn có thể chạy bằng các cách đơn giản sau:
* **Cách 1**: Mở trình biên dịch VS Code -> Cài đặt Extension **Live Server** -> Chuột phải vào file [index.html](file:///d:/Website/frontend/index.html) -> Chọn **Open with Live Server**.
* **Cách 2**: Click đúp trực tiếp vào file [index.html](file:///d:/Website/frontend/index.html) tại thư mục `frontend/` để mở trên bất kỳ trình duyệt nào (Chrome, Edge, Firefox, Safari).

> ⚠️ **Lưu ý quan trọng**: Khi khởi chạy ứng dụng lần đầu tiên trên trình duyệt máy mới, để tránh các xung đột cache giỏ hàng hoặc token cũ (nếu có), hãy nhấn **F12** -> chọn tab **Application / Storage** -> Chọn **Local Storage** -> Click chuột phải chọn **Clear** để làm sạch trình duyệt. Sau đó tải lại trang để trải nghiệm.

---

## 🔐 Thông tin tài khoản mặc định

Sau khi thực hiện bước Seeding dữ liệu thành công, bạn có thể sử dụng các tài khoản mặc định dưới đây để kiểm thử hệ thống:

### Tài khoản Quản trị viên (Admin)
- **Email đăng nhập**: `admin@shoppi.com`
- **Mật khẩu**: `Admin@123`
- **Mã PIN bảo mật** (yêu cầu khi vào trang quản trị): `2026`

### Tài khoản Khách hàng (User) mẫu
- **Email đăng nhập**: `testuser@shoppi.com`
- **Mật khẩu**: `User@123`

---

*Chúc bạn có những trải nghiệm tuyệt vời cùng dự án **OX En Provence**! Nếu gặp bất kỳ vướng mắc nào trong quá trình cấu hình, hãy kiểm tra lại trạng thái kết nối SQL Server và thông tin cổng PORT.*
