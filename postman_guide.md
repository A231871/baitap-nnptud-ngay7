# Hướng dẫn test chức năng Inventory trên Postman (để chụp vào file Word)

Bật server Node.js của bạn (`npm start` hoặc `nodemon ./bin/www`). Tất cả các route bên dưới sử dụng prefix `/api/v1`.

### 1. Tạo Product (Tự động tạo Inventory)
- **Method:** `POST`
- **URL:** `http://localhost:3000/api/v1/products`
- **Body (raw JSON):**
```json
{
  "title": "Sản phẩm test 1",
  "price": 100000,
  "description": "Mô tả sản phẩm test",
  "category": "<MỘT_OBJECT_ID_CATEGORY_CÓ_SẴN>"
}
```
*Ghi chú: Thay `<MỘT_OBJECT_ID_CATEGORY_CÓ_SẴN>` bằng một ID category hợp lệ có trong DB của bạn. Sau khi send, sẽ nhận được object chứa `product` mới tạo và `inventory` tương ứng với stock=0, reserved=0, soldCount=0.*
**-> Chụp ảnh request và response trên Postman.**

*Copy cái `_id` của Product vừa tạo ra để dùng cho các bước dưới, ta gọi nó là `<PRODUCT_ID>`*

### 2. Lấy danh sách toàn bộ Inventory (Có join với Product)
- **Method:** `GET`
- **URL:** `http://localhost:3000/api/v1/inventory`
- **Body:** Không có
**-> Chụp ảnh request và response (sẽ thấy danh sách tồn kho có populate thông tin sản phẩm).**

### 3. Lấy Inventory theo ID
- **Method:** `GET`
- **URL:** `http://localhost:3000/api/v1/inventory/<INVENTORY_ID>` *(Lấy `_id` của inventory từ API trên)*
**-> Chụp ảnh request và response.**

### 4. Tăng Stock (add_stock)
- **Method:** `POST`
- **URL:** `http://localhost:3000/api/v1/inventory/add_stock`
- **Body (raw JSON):**
```json
{
  "product": "<PRODUCT_ID>",
  "quantity": 100
}
```
**-> Chụp ảnh request và response (sẽ thấy stock tăng lên 100).**

### 5. Giảm Stock (remove_stock)
- **Method:** `POST`
- **URL:** `http://localhost:3000/api/v1/inventory/remove_stock`
- **Body (raw JSON):**
```json
{
  "product": "<PRODUCT_ID>",
  "quantity": 20
}
```
**-> Chụp ảnh request và response (sẽ thấy stock giảm đi 20).**

### 6. Đặt hàng (reservation)
- **Method:** `POST`
- **URL:** `http://localhost:3000/api/v1/inventory/reservation`
- **Body (raw JSON):**
```json
{
  "product": "<PRODUCT_ID>",
  "quantity": 30
}
```
**-> Chụp ảnh request và response (sẽ thấy stock giảm 30 và reserved tăng 30).**

### 7. Bán hàng (sold)
- **Method:** `POST`
- **URL:** `http://localhost:3000/api/v1/inventory/sold`
- **Body (raw JSON):**
```json
{
  "product": "<PRODUCT_ID>",
  "quantity": 30
}
```
**-> Chụp ảnh request và response (sẽ thấy reserved giảm 30 và soldCount tăng 30).**

---
Sau khi chụp các ảnh trên từ Postman, bạn dán (paste) toàn bộ vào file Word để nộp bài nhé!
