# Photo Sharing

Ứng dụng chia sẻ ảnh gồm frontend React và backend Express, sử dụng MongoDB để lưu người dùng, ảnh và bình luận.

## Tính năng

- Đăng ký và đăng nhập bằng tài khoản/mật khẩu.
- Xác thực API bằng JWT.
- Xem danh sách người dùng và thống kê số ảnh, số bình luận.
- Xem hồ sơ, ảnh và bình luận của người dùng.
- Thêm, sửa, xóa bình luận của chính mình.
- Upload ảnh mới.
- Dữ liệu mẫu gồm 6 người dùng, ảnh và bình luận mẫu.

## Công nghệ

- Frontend: React 18, React Router, Material UI
- Backend: Node.js, Express, Mongoose
- Database: MongoDB
- Authentication: JSON Web Token, bcryptjs

## Yêu cầu

- Node.js và npm
- MongoDB hoặc MongoDB Atlas

## Cài đặt

### 1. Cấu hình backend

Tạo file `photo-sharing-backend/.env`:

```env
DB_URL=mongodb+srv://<username>:<password>@<cluster>/<database>
JWT_SECRET=your-secret-key
PORT=8081
```

`JWT_SECRET` và `PORT` là tùy chọn; giá trị mặc định lần lượt là secret dùng cho môi trường lab và `8081`.

### 2. Cài dependencies

```bash
cd photo-sharing-backend
npm install

cd ../photo-sharing-frontend
npm install
```

### 3. Nạp dữ liệu mẫu

Lệnh này xóa dữ liệu hiện tại trong các collection liên quan rồi tạo lại dữ liệu mẫu:

```bash
cd photo-sharing-backend
node db/dbLoad.js
```

### 4. Chạy ứng dụng

Mở hai terminal:

```bash
# Terminal 1 - backend
cd photo-sharing-backend
npm start
```

```bash
# Terminal 2 - frontend
cd photo-sharing-frontend
npm start
```

Frontend chạy tại [http://localhost:3000](http://localhost:3000), backend chạy tại [http://localhost:8081](http://localhost:8081).

Nếu backend chạy ở địa chỉ khác, tạo `photo-sharing-frontend/.env`:

```env
REACT_APP_API_BASE_URL=http://localhost:8081
```

## Tài khoản mẫu

Sau khi chạy `dbLoad.js`, các tài khoản mẫu đều dùng mật khẩu `password`:

| Login name | Người dùng |
| --- | --- |
| `ian` | Ian Malcolm |
| `ellen` | Ellen Ripley |
| `peregrin` | Peregrin Took |
| `rey` | Rey Kenobi |
| `april` | April Ludgate |
| `john` | John Ousterhout |

## API chính

Các endpoint có đánh dấu **JWT** yêu cầu header:

```http
Authorization: Bearer <token>
```

| Method | Endpoint | Mô tả | Auth |
| --- | --- | --- | --- |
| `POST` | `/admin/login` | Đăng nhập | Không |
| `POST` | `/admin/logout` | Đăng xuất | JWT |
| `POST` | `/user` | Đăng ký tài khoản | Không |
| `GET` | `/user/list` | Danh sách người dùng | JWT |
| `GET` | `/user/:id` | Thông tin người dùng | JWT |
| `GET` | `/photosOfUser/:id` | Ảnh của người dùng | JWT |
| `GET` | `/commentsOfUser/:id` | Bình luận của người dùng | JWT |
| `POST` | `/commentsOfPhoto/:photo_id` | Thêm bình luận | JWT |
| `PUT` | `/commentsOfPhoto/:photo_id/:comment_id` | Sửa bình luận của mình | JWT |
| `DELETE` | `/commentsOfPhoto/:photo_id/:comment_id` | Xóa bình luận của mình | JWT |
| `POST` | `/photos/new` | Upload ảnh | JWT |
| `GET` | `/images/:file_name` | Lấy file ảnh | Không |

## Cấu trúc thư mục

```text
photo-sharing-backend/       # Express API, MongoDB models, routes, seed data
photo-sharing-frontend/      # React UI
README.md
```

## Scripts

### Frontend

```bash
npm start       # Chạy development server
npm test        # Chạy test
npm run build   # Build production
```

### Backend

```bash
npm start       # Chạy Express với nodemon
node db/dbLoad.js
```
