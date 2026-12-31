# Phân tích và thiết kế: ghép sách dùng hết phiếu quà tặng Fahasa

## 1. Input / Output

Dữ liệu kho là danh sách `books` gồm các bộ `(mã, tên, giá)` theo thứ tự nhập kho và tập `codes` lưu các mã sách đang có để kiểm tra trùng nhanh.

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem sách | Không nhập thêm | In từng dòng `<stt>. <mã> \| <tên> \| <giá>`, cuối cùng `Có <n> cuốn` | Kho rỗng vẫn in `Có 0 cuốn`, không lỗi chỉ số. |
| 2. Tìm hai cuốn cho một phiếu (`find_pair`) | Giá trị phiếu (`str`, qua `check_amount` thành `int` từ 1000 đến 5000000, cho phép dấu `.`) | In `Phiếu <giá trị>: <mã> <tên> + <mã> <tên>` (cuốn đứng trước in trước) hoặc `Phiếu <giá trị>: không có hai cuốn nào vừa đúng` | Bẫy 1 (240.000đ, chỉ 1 cuốn 120.000đ): không tự ghép chính nó, báo không có cặp.<br>Bẫy 2 (170.000đ): ghép được `FH103` và `FH105` (cùng 85.000đ).<br>Bẫy 3 (không có cặp, kho rỗng hoặc 1 cuốn): trả `None`, không lỗi.<br>Bẫy 4 (có chữ, ngoài khoảng 1000..5000000): `Lỗi: Số tiền phải là số nguyên từ 1000 đến 5000000`.<br>Bẫy 5 (200.000 cuốn): xong trong 2 giây, không sửa `books`. |
| 3. Tìm cho nhiều phiếu (`find_many`) | Chuỗi các phiếu cách nhau bởi `;` (`str`), ví dụ `200000; 90000` | In lần lượt từng dòng kết quả theo đúng thứ tự nhập | Bẫy 4: chuỗi rỗng hoặc toàn `;` báo `Lỗi: Chưa nhập phiếu nào`; phiếu thứ `k` sai báo `Lỗi: Phiếu thứ <k>: Số tiền phải là số nguyên từ 1000 đến 5000000` và không in dòng kết quả nào. |
| 4. Thêm sách (`add_book`) | `code` (`str`), `name` (`str`), `price_text` (`str`) | Chuẩn hóa mã viết hoa, bỏ khoảng trắng hai đầu, thêm cuối `books`, cập nhật `codes`, in `Đã thêm <mã> \| <tên> \| <giá>` | Bẫy 4 (dữ liệu sai thì không thêm vào `books` và `codes`):<br>- Mã sai dạng: `Lỗi: Mã sách phải có dạng FH và 3 chữ số`.<br>- Mã trùng (không phân biệt hoa thường): `Lỗi: Mã sách đã có: <mã>`.<br>- Tên rỗng hoặc > 40 ký tự: `Lỗi: Tên sách phải có từ 1 đến 40 ký tự`.<br>- Giá sai: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 5000000`. |
| 5. Thoát | Lựa chọn `"5"` (`str`) | In `Kho có <n> cuốn. Tạm biệt!` và kết thúc | Không có lỗi. |
| Chọn menu sai | Chuỗi khác `"1"`..`"5"` | In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại menu | Chương trình không dừng. |

## 2. Luồng chương trình

Tách thành 2 tệp: `phieu_qua.py` xử lý nghiệp vụ và ném `ValueError` khi sai dữ liệu; `main.py` chạy vòng lặp menu nhập/xuất và bắt `ValueError` để in `Lỗi: <thông báo>`.

```plaintext
Bắt đầu
  books = make_books()
  codes = tập hợp các mã trong books
  Lặp mãi mãi:
    In menu chính (1-5)
    Đọc choice = input().strip()

    Nếu choice == "5":
      In "Kho có <len(books)> cuốn. Tạm biệt!"
      Thoát vòng lặp

    Nếu choice không thuộc {"1", "2", "3", "4"}:
      In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
      Tiếp tục vòng lặp

    Thử (try):
      Nếu choice == "1":
        Duyệt books in "<stt>. <mã> | <tên> | <giá>" và "Có <n> cuốn"
      Nếu choice == "2":
        Đọc chuỗi tiền -> voucher = check_amount(...)
        Gọi show_pair(voucher, find_pair(books, voucher))
      Nếu choice == "3":
        Đọc chuỗi nhiều phiếu -> gọi find_many(books, text)
        Với mỗi (voucher, pair) trả về, gọi show_pair(voucher, pair)
      Nếu choice == "4":
        Đọc code, name, price_text
        Gọi add_book(books, codes, code, name, price_text)
        In "Đã thêm <mã> | <tên> | <giá>"
    Bắt ValueError as error:
      In "Lỗi: <error>"
Kết thúc
```

## 3. Các bước và lưu đồ của find_pair; chạy tay phiếu 200.000đ

### Các bước của `find_pair(books, voucher)`

- **B1:** Khởi tạo từ điển rỗng `seen = {}` (khóa là giá sách, giá trị là cuốn sách đầu tiên gặp có mức giá đó).
- **B2:** Duyệt từng cuốn `book` trong `books` từ đầu đến cuối:
  - **B2.1:** Lấy `price = book[2]` và tính số tiền còn thiếu `need = voucher - price`.
  - **B2.2:** Tra trước: nếu `need` đã có trong `seen`, trả về `(seen[need], book)` và dừng ngay (`seen[need]` đứng trước `book` trong kho).
  - **B2.3:** Ghi sau: nếu `price` chưa có trong `seen`, lưu `seen[price] = book`.
- **B3:** Duyệt hết `books` mà không gặp cặp nào thì trả về `None`.

### Lưu đồ

```mermaid
flowchart TD
    A(["Bắt đầu"]) --> B["Khởi tạo seen = {}"]
    B --> C{"Còn cuốn book trong books?"}
    C -- "Không" --> H["Trả về None"]
    H --> I(["Kết thúc"])
    C -- "Có" --> D["price = book[2]; need = voucher - price"]
    D --> E{"need có trong seen?"}
    E -- "Có" --> F["Trả về (seen[need], book)"]
    F --> I
    E -- "Không" --> G["Nếu price chưa có trong seen thì seen[price] = book"]
    G --> C
```

### Bảng chạy tay với phiếu 200.000đ

| Cuốn đang xét | Giá cần tìm | Đã có trong từ điển? | Từ điển sau bước |
|---|---|---|---|
| `FH101` (Dế Mèn phiêu lưu ký, 65.000đ) | 135.000đ | Chưa | `{65000: FH101}` |
| `FH102` (Tuổi thơ dữ dội, 120.000đ) | 80.000đ | Chưa | `{65000: FH101, 120000: FH102}` |
| `FH103` (Số đỏ, 85.000đ) | 115.000đ | Chưa | `{65000: FH101, 120000: FH102, 85000: FH103}` |
| `FH104` (Đất rừng phương Nam, 135.000đ) | 65.000đ | Có (`FH101`) -> Trả về `(FH101, FH104)` và dừng | `{65000: FH101, 120000: FH102, 85000: FH103}` |

## 4. Tra trước, ghi sau; hai cuốn cùng giá

**Vì sao phải tra trước rồi mới ghi:**
Khi tra trước, `seen` chỉ chứa các cuốn đứng trước cuốn hiện tại nên chắc chắn không bao giờ ghép một cuốn với chính nó.

Chạy tay phiếu **240.000đ** nếu làm ngược (**ghi trước, tra sau**):
1. Xét `FH101` (65.000đ): ghi `seen[65000] = FH101`, tra `240.000 - 65.000 = 175.000đ` -> chưa có.
2. Xét `FH102` (120.000đ): ghi `seen[120000] = FH102` trước, sau đó tra `240.000 - 120.000 = 120.000đ` -> tìm thấy ngay chính `FH102` vừa ghi và trả về `(FH102, FH102)`. Kết quả sai vì kho chỉ có 1 cuốn giá 120.000đ.

Nếu **tra trước, ghi sau**, lúc xét `FH102` thì `120000` chưa có trong `seen`, nên không tự ghép; duyệt hết kho trả về `None`. Chỉ khi thêm cuốn thứ hai `FH109` (120.000đ), lúc xét `FH109` tra `120000` mới gặp `FH102` và trả về `(FH102, FH109)`.

**Vì sao hai cuốn cùng giá vẫn tìm được:**
Với phiếu **170.000đ**, kho có `FH103` (85.000đ) và `FH105` (85.000đ):
- Khi xét `FH103`: tra `85.000đ` chưa có trong `seen`, sau đó ghi `seen[85000] = FH103`.
- Khi xét `FH105`: tra `85.000đ` **trước khi ghi**, thấy ngay `FH103` trong `seen` nên trả về `(FH103, FH105)` ngay lập tức, không bị ghi đè và luôn là hai cuốn khác nhau.

## 5. Số cặp của vét cạn và Big-O

Với kho có `n` cuốn, bản vét cạn dùng 2 vòng lặp lồng nhau (`i < j`) phải thử tối đa:
`n * (n - 1) / 2` cặp.

- Với `n = 8`: `8 * 7 / 2 = 28` cặp.
- Với `n = 200.000`: `200.000 * 199.999 / 2 = 19.999.900.000` cặp (gần 20 tỷ cặp).

So sánh hai cách:

| Cách làm | Độ phức tạp thời gian | Bộ nhớ phụ |
|---|---|---|
| Vét cạn (2 vòng lặp) | `O(n^2)` | `O(1)` |
| Bảng băm duyệt một lượt (`dict`) | Trung bình `O(n)` (mỗi lần tra/ghi `dict` là `O(1)`) | `O(n)` (lưu tối đa `n` phần tử trong `seen`) |

Đổi lại thêm `O(n)` bộ nhớ cho từ điển `seen`, thời gian tìm kiếm giảm từ `O(n^2)` xuống `O(n)` nên kho 200.000 cuốn chỉ cần duyệt tối đa 200.000 bước, chạy xong trong chưa tới 1 giây.
