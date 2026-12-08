**Phân tích và thiết kế: kho sách Fahasa**

**1\. Input / Output**

| Chức năng | Input | Output / Lỗi |
| ----- | ----- | ----- |
| 1\. Xem kho | Danh sách sách | In danh sách và tổng số sách, số cuốn, giá trị kho. Kho rỗng: Kho sách đang trống. |
| 2\. Nhập sách | Mã, tên, giá, số lượng | Sách cũ: cộng tồn. Sách mới: thêm vào kho. Báo lỗi nếu mã, tên, giá hoặc số lượng sai. |
| 3\. Bán sách | Mã sách, số lượng bán | Trừ tồn và in số còn lại. Báo lỗi nếu mã không có, số lượng sai hoặc bán quá tồn. |
| 4\. Top 3 | Danh sách sách | In 3 sách có tồn nhiều nhất. Bằng tồn thì giữ thứ tự cũ. |
| Menu | Số từ 1 đến 5 | Chọn chức năng. Sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5\. Chọn 5: thoát chương trình. |

**2\. Luồng chương trình**

Khởi tạo kho bằng make\_books().

Hiển thị menu và nhập lựa chọn.

Chọn 1: Xem kho và tính tổng.

Chọn 2: Kiểm tra mã, nhập thêm hoặc thêm sách mới.

Chọn 3: Kiểm tra mã và số lượng rồi bán sách.

Chọn 4: Hiển thị Top 3 sách tồn nhiều nhất.

Chọn 5: In thông báo và kết thúc.

Nhập sai: Báo lỗi và hiển thị lại menu.  
**3\. Top 3 và thứ tự của kho; bộ nhớ phụ**

Không sắp xếp trực tiếp books vì sẽ làm thay đổi thứ tự kho ban đầu.

Tạo bản sao bằng books\[:\], sau đó sắp xếp giảm dần theo số lượng tồn.

Python sort ổn định nên sách bằng tồn vẫn giữ thứ tự cũ.

Bộ nhớ phụ: **O(n)** vì tạo thêm danh sách n phần tử.  
**4\. Big-O**

| Chức năng | Big-O thời gian | Lý do |
| ----- | ----- | ----- |
| Xem kho | O(n) | Duyệt danh sách để in và tính tổng. |
| Nhập sách | O(n) | Phải tìm mã sách trong kho. |
| Bán sách | O(n) | Phải tìm mã sách trong kho. |
| Top 3 | O(n log n) | Sao chép và sắp xếp danh sách. |

