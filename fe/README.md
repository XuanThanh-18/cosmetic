# 📖 Project Structure - Cosmetic E-commerce (ReactJS)

## 🛠 Giải thích cấu trúc

### 1. Separation of Concerns (Tách biệt trách nhiệm)

- **`components/`**  
  Chứa các UI component nhỏ, có thể tái sử dụng (Button, Input, Modal...).

- **`features/`**  
  Quản lý **logic nghiệp vụ** theo từng domain (ví dụ: sản phẩm, giỏ hàng, người dùng...).

- **`pages/`**  
  Code UI theo từng route (Home, Product, Cart, Auth...).

---

### 2. Layouts

- **`MainLayout`**: Navbar, Footer, Content → dành cho khách hàng.
- **`AuthLayout`**: Giao diện đăng nhập/đăng ký.
- **`AdminLayout`**: Sidebar quản trị, Dashboard.

---

### 3. State Management

- Sử dụng **Redux Toolkit** hoặc **Zustand** để quản lý state global (cart, user, auth).
- Mỗi feature có file `slice.js` riêng → dễ maintain, dễ mở rộng.

---

### 4. API Layer

- Tạo file **`services/api.js`** để config **axios instance** (baseURL, interceptor token).
- Mỗi feature có **`api.js`** riêng.
  - Ví dụ: `product/api.js` chứa `getProducts`, `getProductDetail`.

---

### 5. Styling

- Dùng **CSS Module (`.module.scss`)** hoặc **styled-components** để tránh xung đột CSS.
- Định nghĩa **global variables** tại `assets/styles/_variables.scss`.

---
