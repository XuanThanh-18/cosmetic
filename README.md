# 💄 Website Bán Mỹ Phẩm - E-commerce Platform

## 📌 Giới thiệu
Dự án xây dựng một **trang web thương mại điện tử chuyên bán mỹ phẩm** với đầy đủ tính năng mua sắm trực tuyến, quản lý sản phẩm, hỗ trợ khách hàng và tích hợp thanh toán an toàn.

## 🚀 Công nghệ sử dụng
- **Frontend**: React.js + TypeScript
- **Backend**: Spring Boot (Java)
- **Database**: MySQL / PostgreSQL
- **Authentication**: JWT Token
- **Payment**: VNPay / Momo / Stripe

## 🎯 Mục tiêu
- Trải nghiệm mua sắm mỹ phẩm trực tuyến thuận tiện
- Quản lý đơn hàng & kho hiệu quả
- Giao diện responsive trên mọi thiết bị
- Thanh toán an toàn, đa dạng

## 👥 Đối tượng sử dụng
- **Guest**: Xem sản phẩm, giỏ hàng tạm, đăng ký/đăng nhập
- **Customer**: Quản lý tài khoản, đặt hàng, thanh toán, review, wishlist
- **Sales Staff**: Xử lý đơn hàng, hỗ trợ khách hàng
- **Inventory Manager**: Quản lý sản phẩm, danh mục, tồn kho
- **Admin**: Quản lý toàn hệ thống, báo cáo, marketing
- **Super Admin**: Chủ cửa hàng, toàn quyền, bảo mật & logs

## 🛒 Tính năng chính
- **Khách hàng**: Đăng ký/đăng nhập, duyệt sản phẩm, giỏ hàng, đặt hàng, thanh toán, theo dõi đơn, review, wishlist
- **Quản trị viên**: Dashboard, quản lý sản phẩm, đơn hàng, khách hàng, khuyến mãi, báo cáo, nội dung
- **Thanh toán**: COD, ngân hàng, ví điện tử, thẻ tín dụng
- **Bảo mật**: HTTPS, XSS, CSRF, SQL Injection prevention

## 🗄️ Cấu trúc Database (chính)
- **Users**: id, email, password, role, status
- **Products**: id, name, price, sale_price, stock, category_id
- **Orders**: id, user_id, status, total_amount, payment_method
- **Order_Items**: order_id, product_id, quantity, price
- **Reviews**: product_id, user_id, rating, content
- **Coupons**: code, type, value, start_date, end_date

## 🔌 API Endpoints
- **Auth**: `/api/auth/register`, `/api/auth/login`, `/api/auth/forgot-password`
- **Products**: `/api/products`, `/api/products/{id}`, `/api/categories`
- **Cart**: `/api/cart`, `/api/cart/add`, `/api/cart/remove`
- **Orders**: `/api/orders`, `/api/orders/{id}`, `/api/orders/{id}/cancel`
- **User**: `/api/user/profile`, `/api/user/addresses`

## 📅 Roadmap
- **Phase 1**: Auth, sản phẩm, giỏ hàng, checkout cơ bản, admin cơ bản
- **Phase 2**: Payment, review, wishlist, tìm kiếm nâng cao, mobile optimization
- **Phase 3**: Loyalty, analytics, live chat, đa ngôn ngữ, tối ưu hiệu năng
- **Phase 4**: Mobile app, social media integration, inventory nâng cao, multi-vendor

## 🧪 Testing
- **Unit Test**: Backend services, React components
- **Integration Test**: API, DB, dịch vụ bên thứ ba
- **E2E Test**: User flow, thanh toán, admin workflows
- **Performance Test**: Load, stress, DB performance

## ☁️ Deployment & DevOps
- **Env**: Dev / Staging / Production
- **CI/CD**: Automated test, deployment, rollback
- **Infra**: Cloud hosting (AWS/GCP), CDN, backup, monitoring

---

📖 *Tài liệu chi tiết: xem file `specifications.md` (cập nhật trong quá trình phát triển).*
