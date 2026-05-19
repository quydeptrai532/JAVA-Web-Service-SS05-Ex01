1. REST yêu cầu dùng danh từ (số nhiều) cho URL, không dùng động từ

Đúng. URL nên biểu diễn tài nguyên (resource), còn hành động được thể hiện bằng HTTP method.

Ví dụ:

Đúng: GET /products
Sai: GET /getProducts
2. API quản lý sinh viên

Ví dụ đúng:

GET /students
POST /students

Ví dụ sai:

GET /getStudents
POST /addStudent

<img width="1092" height="433" alt="image" src="https://github.com/user-attachments/assets/8ffda9e1-cf5f-4245-baf7-ddd3a7661000" />
4. Phân biệt PUT và PATCH

Sản phẩm ban đầu:

{
   "id":1,
   "name":"Bút bi",
   "price":5000
}

Dùng:

PUT /products/1

Body:

{
   "name":"Bút mực"
}

Kết quả:

{
   "id":1,
   "name":"Bút mực",
   "price":null
}

(vì PUT thay thế toàn bộ dữ liệu)

Dùng:

PATCH /products/1

Body:

{
   "name":"Bút mực"
}

Kết quả:

{
   "id":1,
   "name":"Bút mực",
   "price":5000
}

Giải thích:

PUT: thay thế toàn bộ đối tượng.
PATCH: chỉ cập nhật các trường được gửi lên.

<img width="1088" height="470" alt="image" src="https://github.com/user-attachments/assets/26e2959b-b517-4772-add4-948896ff13e6" />
