**Phần A: Phân tích & Đề xuất (Đa giải pháp)**

**1. Phân tích I/O**

- **Input (từ Controller):** categoryName (String), discountPercentage (Double).

- **Output (về Controller):** Số lượng sản phẩm đã cập nhật thành công (Integer) hoặc một thông báo lỗi/Exception nếu dữ liệu không hợp lệ.

**2. Đề xuất 2 giải pháp**

- **Giải pháp 1 (Lặp & Lưu - SaveAll):** \* Sử dụng findByCategoryAndStatus để lấy toàn bộ 50.000 bản ghi lên RAM.

  - Dùng for-each tính toán giá mới cho từng Object.

  - Gọi productRepository.saveAll(products).

- **Giải pháp 2 (Query trực tiếp - @Modifying):**

  - Viết một câu lệnh UPDATE duy nhất bằng JPQL hoặc Native SQL trong Repository.

  - Sử dụng @Modifying để báo cho JPA biết đây là lệnh thay đổi dữ liệu.

  - Phép tính newPrice được thực hiện trực tiếp bởi Database Server.

**Phần B: So sánh và Lựa chọn**

| **Tiêu chí**             | **Giải pháp 1 (SaveAll / Dirty Checking)**                                 | **Giải pháp 2 (@Modifying & @Query)**                                                        |
|--------------------------|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| **RAM (Memory)**         | **Rất cao**: Phải chứa 50.000 Object trên bộ nhớ. Dễ gây lỗi OutOfMemory.  | **Rất thấp**: Chỉ truyền câu lệnh SQL đi, RAM không bị ảnh hưởng.                            |
| **Tốc độ (Performance)** | **Chậm**: Gửi 50.000 câu lệnh UPDATE đơn lẻ (hoặc theo batch) xuống DB.    | **Rất nhanh**: Chỉ tốn 1 câu lệnh SQL duy nhất cho 50.000 hàng.                              |
| **Tính đồng bộ**         | **Tốt**: Persistence Context luôn giữ trạng thái mới nhất của các Entity.  | **Rủi ro**: Lệnh UPDATE trực tiếp không làm mới dữ liệu trong 1st Level Cache của Hibernate. |
| **Logic nghiệp vụ**      | Dễ viết logic phức tạp bằng Java (ví dụ: làm tròn giá theo quy tắc riêng). | Giới hạn trong các phép toán SQL đơn giản.                                                   |

**=\> Lựa chọn:** **Giải pháp 2 (@Modifying)** là lựa chọn tối ưu cho con số 50.000 bản ghi để đảm bảo hệ thống không bị treo (Time-out) hoặc tràn bộ nhớ.

**Phần C: Thiết kế & Triển khai Code**

**1. Thiết kế luồng logic (Service Layer)**

1.  **Kiểm tra Bẫy 1:** Nếu % giảm giá \< 0 hoặc \> 100 -\> Ném ra IllegalArgumentException.

2.  **Kiểm tra Bẫy 2:** Gọi hàm countByCategoryAndStatus để đếm số lượng sản phẩm thỏa mãn.

3.  Nếu số lượng = 0 -\> Trả về thông báo \"Không tìm thấy sản phẩm nào\".

4.  **Thực thi:** Gọi Repository để cập nhật hàng loạt.

5.  **Kết quả:** Trả về số lượng dòng đã được tác động.
