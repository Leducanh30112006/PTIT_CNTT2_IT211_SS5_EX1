# [Bài tập 1]: Nguyên tắc cơ bản của REST

## I. Mục tiêu
Nắm được các nguyên tắc chính khi thiết kế REST API.

---

## II. Yêu cầu và bài làm

### 1. Quy tắc đặt tên đường dẫn (URL)
* **REST yêu cầu dùng danh từ (số nhiều) cho đường dẫn (URL), không dùng động từ. Đúng hay sai? Cho ví dụ đúng và sai.**
    * **Trả lời:** Đúng. RESTful API sử dụng danh từ số nhiều để đại diện cho một tập hợp tài nguyên (resources) và dùng các phương thức HTTP để chỉ hành động, thay vì đưa động từ vào URL.
    * *Ví dụ đúng:* `GET /books` (Lấy danh sách sách).
    * *Ví dụ sai:* `GET /getAllBooks` (Đưa động từ "getAll" vào URL).

* **Hãy tự cho 2 ví dụ đúng và 2 ví dụ sai cho API quản lý sinh viên.**
    * *Ví dụ đúng 1:* `POST /students` (Tạo mới một sinh viên).
    * *Ví dụ đúng 2:* `DELETE /students/SV001` (Xóa sinh viên có mã SV001).
    * *Ví dụ sai 1:* `POST /createNewStudent` (Sử dụng hành động tạo mới trong URL).
    * *Ví dụ sai 2:* `POST /students/SV001/delete` (Sử dụng hành động xóa ở cuối URL).

---

### 2. Các phương thức HTTP (HTTP Methods)

| Method | Mục đích chính | Có body không? (thường) |
| :--- | :--- | :--- |
| **GET** | Lấy hoặc đọc dữ liệu từ máy chủ (không làm thay đổi trạng thái tài nguyên). | Không |
| **POST** | Tạo mới một tài nguyên trên máy chủ. | Có |
| **PUT** | Cập nhật toàn bộ tài nguyên (thay thế tài nguyên cũ bằng dữ liệu mới) hoặc tạo mới nếu chưa tồn tại. | Có |
| **PATCH** | Cập nhật một phần của tài nguyên (chỉ thay đổi các trường dữ liệu được gửi lên). | Có |
| **DELETE** | Xóa một tài nguyên cụ thể trên máy chủ. | Không |

---

### 3. Phân biệt PUT và PATCH qua ví dụ nhỏ
*Giả sử có một sản phẩm ban đầu:* `{ "id": 1, "name": "Bút bi", "price": 5000 }`

* **Nếu dùng PUT `/products/1` với body `{ "name": "Bút mực" }` thì sản phẩm sau khi cập nhật sẽ như thế nào?**
    * *Kết quả:* `{ "id": 1, "name": "Bút mực", "price": null }` (Trường `price` bị mất/ghi đè về rỗng hoặc lỗi tùy cấu hình database vì PUT thay thế hoàn toàn đối tượng bằng data mới).
* **Nếu dùng PATCH `/products/1` với cùng body đó thì kết quả ra sao?**
    * *Kết quả:* `{ "id": 1, "name": "Bút mực", "price": 5000 }` (Chỉ có trường `name` bị thay đổi, trường `price` vẫn giữ nguyên giá trị cũ).
* **Giải thích sự khác biệt:**
    * PUT thực hiện cơ chế **thay thế hoàn toàn** (Replace), yêu cầu gửi đầy đủ tất cả thuộc tính. PATCH thực hiện cơ chế **cập nhật từng phần** (Modify), chỉ ghi đè những trường dữ liệu được truyền lên trong request body.

---

### 4. Mã trạng thái HTTP (Status Codes)

| Mã | Ý nghĩa | Tình huống ví dụ |
| :--- | :--- | :--- |
| **200** | **OK:** Yêu cầu thành công và dữ liệu được trả về. | Gửi `GET /students/1`, hệ thống tìm thấy sinh viên và trả về thông tin của sinh viên đó. |
| **201** | **Created:** Tài nguyên mới đã được tạo thành công. | Gửi `POST /students` kèm thông tin hợp lệ, hệ thống tạo thành công sinh viên mới trong DB. |
| **204** | **No Content:** Yêu cầu thành công nhưng không có nội dung trả về trong body. | Gửi `DELETE /students/1` xóa thành công, server trả về 204 để báo hiệu đã thực hiện xong mà không cần trả dữ liệu gì thêm. |
| **400** | **Bad Request:** Yêu cầu lỗi từ phía client (sai cú pháp, thiếu trường dữ liệu bắt buộc). | Gửi `POST /students` nhưng bỏ trống trường dữ liệu bắt buộc là `name`. |
| **404** | **Not Found:** Không tìm thấy tài nguyên được yêu cầu trên máy chủ. | Gửi `GET /students/9999` trong khi ID 9999 không hề tồn tại trong hệ thống. |
| **500** | **Internal Server Error:** Lỗi hệ thống phát sinh từ phía máy chủ khi xử lý yêu cầu. | Server gặp sự cố mất kết nối cơ sở dữ liệu (Database bị sập) đột ngột khi đang xử lý truy vấn. |