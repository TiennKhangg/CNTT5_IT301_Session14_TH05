# Phân tích và thiết kế: tài khoản cảnh báo VietinBank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Kiểm tra giao dịch | Số tài khoản (`str`), số tiền (`str`) | `CHẶN: tài khoản <stk> nằm trong danh sách cảnh báo` hoặc `Cho phép chuyển <tiền>đ tới <stk>` | `Lỗi: Số tài khoản phải gồm 9 đến 14 chữ số` / `Lỗi: Số tiền phải là số nguyên từ 10000 trở lên` |
| 2. Thêm tài khoản cảnh báo | Số tài khoản (`str`) | `Đã thêm <stk>. Danh sách có <k> tài khoản.` | `Lỗi: Số tài khoản phải gồm 9 đến 14 chữ số` / `Lỗi: Tài khoản đã có trong danh sách cảnh báo` |
| 3. Kiểm tra một lô tài khoản | Chuỗi các số tài khoản cách nhau dấu phẩy (`str`) | `Chặn <k>/<n>: <stk1, stk2, ...>` | `Lỗi: Số tài khoản phải gồm 9 đến 14 chữ số` |
| 4. Đo tra cứu list và set | Không | Bảng `n \| list (ms) \| set (ms)` với `n` = 10000, 20000, 40000 | — |
| 5. Thoát | Không | `Đã đóng công cụ kiểm tra. Tạm biệt!` | — |
| Chọn menu | Số (`str`: `"1"`–`"5"`) | Chạy chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `index = build_index(make_blacklist())` (`set` các số tài khoản đã chuẩn hóa).
2. Lặp vô hạn:
   - In menu bằng `show_menu()` và đọc lựa chọn.
   - Chọn `1`: đọc số tài khoản và số tiền, gọi `check_transfer`, in kết quả; bắt `ValueError` in `Lỗi: <thông báo>`.
   - Chọn `2`: đọc số tài khoản, gọi `add_to_blacklist`, in kết quả; bắt `ValueError` in `Lỗi: <thông báo>`.
   - Chọn `3`: đọc chuỗi lô tài khoản, gọi `screen_batch`, in số lượng và danh sách bị chặn; bắt `ValueError` in `Lỗi: <thông báo>`.
   - Chọn `4`: gọi `bench((10000, 20000, 40000))` và in bảng kết quả.
   - Chọn `5`: in thông báo tạm biệt và `break`.
   - Ngược lại: báo lựa chọn không hợp lệ.

## 3. Số đo trên máy của bạn

Đo với `queries = 2000` lần tra cứu:

| n | list (ms) | set (ms) | Tỉ lệ khi n gấp đôi (list) |
|---|---|---|---|
| 10000 | 536.24 | 0.32 | — |
| 20000 | 612.07 | 0.25 | ~1.14x |
| 40000 | 653.18 | 0.26 | ~1.07x |

## 4. Big-O của `in` trên `list` và `set`

- **`in` trên `list`**: duyệt tuần tự từng phần tử từ đầu đến khi gặp hoặc hết danh sách, độ phức tạp $O(n)$ cho mỗi lần tra cứu. Với $q$ lần tra cứu, tổng thời gian là $O(q \cdot n)$.
- **`in` trên `set`**: sử dụng bảng băm (hash table), độ phức tạp trung bình $O(1)$ cho mỗi lần tra cứu, không phụ thuộc kích thước $n$ của danh sách. Với $q$ lần tra cứu, tổng thời gian là $O(q)$.

## 5. Kết luận gửi ban quản lý

- Khi danh sách tài khoản cảnh báo lên tới hàng chục hoặc hàng trăm nghìn tài khoản, việc tra cứu bằng `list` mất hàng trăm mili-giây chỉ cho 2.000 giao dịch, không đáp ứng được yêu cầu xử lý thời gian thực.
- Chuyển sang lưu chỉ mục bằng `set` (`build_index` tạo một lần, tra cứu nhiều lần) giúp giảm thời gian tra cứu xuống dưới 1 ms (nhanh hơn hàng nghìn lần so với `list`), đảm bảo hệ thống kiểm tra giao dịch và lọc lô 100.000 tài khoản hoạt động tức thì.
