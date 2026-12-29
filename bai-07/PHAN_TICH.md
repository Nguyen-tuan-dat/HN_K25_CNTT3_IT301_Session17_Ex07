# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Danh sách ban đầu (đang theo thứ tự giờ khởi hành):

``` text
[FT101:250, FT108:290, FT102:310, FT103:250, FT110:275, FT105:290]
```

Merge sort chia danh sách thành hai nửa, rồi tiếp tục chia đến khi mỗi
nhánh chỉ còn một phần tử:

``` text
                                  Toàn bộ 6 chuyến
             [FT101:250, FT108:290, FT102:310, FT103:250, FT110:275, FT105:290]
                              /                                      \
             [FT101:250, FT108:290, FT102:310]          [FT103:250, FT110:275, FT105:290]
                    /                  \                         /                 \
             [FT101:250]       [FT108:290, FT102:310]    [FT103:250]       [FT110:275, FT105:290]
                                      /       \                                /       \
                              [FT108:290] [FT102:310]                  [FT110:275] [FT105:290]
```

Các lần trộn của mã hiện tại (đang dùng dấu `<`):

1.  Trộn `[FT108:290]` và `[FT102:310]`:
    -   290 \< 310 nên lấy FT108 trước.
    -   Kết quả: `[FT108:290, FT102:310]`.
2.  Trộn `[FT101:250]` với `[FT108:290, FT102:310]`:
    -   250 \< 290 nên lấy FT101 trước.
    -   Kết quả nửa trái: `[FT101:250, FT108:290, FT102:310]`.
3.  Trộn `[FT110:275]` và `[FT105:290]`:
    -   275 \< 290 nên lấy FT110 trước.
    -   Kết quả: `[FT110:275, FT105:290]`.
4.  Trộn `[FT103:250]` với `[FT110:275, FT105:290]`:
    -   250 \< 275 nên lấy FT103 trước.
    -   Kết quả nửa phải: `[FT103:250, FT110:275, FT105:290]`.
5.  Trộn hai nửa cuối:
    -   Nửa trái: `[FT101:250, FT108:290, FT102:310]`.
    -   Nửa phải: `[FT103:250, FT110:275, FT105:290]`.
    -   Vì `250 < 250` là sai, nhánh `else` lấy FT103 ở nửa phải trước
        FT101 ở nửa trái.
    -   Kết quả cuối:
        `[FT103:250, FT101:250, FT110:275, FT105:290, FT108:290, FT102:310]`.

## 2. Lần trộn đưa FT103 lên trước

FT103 bị đưa lên trước FT101 ở **lần trộn cuối cùng**, khi hai nửa đã
được trộn với nhau.

Phép so sánh quyết định là:

``` python
key(FT101) < key(FT103)
250 < 250
```

Biểu thức này cho kết quả `False`, nên chương trình chạy vào `else` và
lấy phần tử bên phải là FT103. Vì thế FT103 (09:15) đứng trước FT101
(05:30), trái với quy định.

## 3. Tính ổn định và dấu so sánh

Một thuật toán sắp xếp được gọi là **ổn định** nếu các phần tử có khóa
bằng nhau vẫn giữ nguyên thứ tự tương đối như trong danh sách đầu vào.

Trong bài này, khóa sắp xếp là giá vé `t[1]`. Danh sách đầu vào đã theo
giờ tăng dần. Vì vậy, nếu hai chuyến có cùng giá, giữ nguyên thứ tự ban
đầu cũng chính là giữ chuyến khởi hành sớm hơn đứng trước.

Trong vòng trộn, khi khóa hai phần tử bằng nhau, phải ưu tiên phần tử ở
nửa trái vì nửa trái chứa phần tử đứng trước trong thứ tự ban đầu của
đoạn đang trộn.

Mã cũ dùng:

``` python
if key(left[i]) < key(right[j]):
```

Khi hai khóa bằng nhau, điều kiện sai và chương trình lấy phần tử bên
phải. Điều này làm mất tính ổn định.

Sửa thành:

``` python
if key(left[i]) <= key(right[j]):
```

Khi bằng nhau, điều kiện đúng nên phần tử bên trái được lấy trước. Đây
là điểm then chốt tạo ra tính ổn định của vòng trộn.

## 4. Vì sao lỗi không lộ khi mọi chuyến khác giá nhau

Nếu mọi chuyến có giá khác nhau thì không có hai khóa bằng nhau. Khi đó,
việc đổi `<` thành `<=` không làm thay đổi quyết định so sánh nào: một
giá hoặc nhỏ hơn, hoặc lớn hơn giá còn lại.

Do đó, lỗi chỉ xuất hiện khi có ít nhất hai chuyến cùng giá. Các tuyến
mà giá vé của mọi chuyến đều khác nhau vẫn có thể cho kết quả đúng dù
thuật toán trộn chưa ổn định.

## 5. Lát cắt với k âm và cách sửa

Trong Python, lát cắt `ranked[:k]` với `k` âm đếm từ cuối danh sách:

-   Nếu `ranked` có 6 phần tử thì `ranked[:-1]` lấy 5 phần tử đầu, bỏ
    phần tử cuối.
-   Vì vậy `k = -1` làm chương trình trả về 5 mã chuyến, không phải list
    rỗng.
-   Với `k = 0`, `ranked[:0]` là list rỗng `[]`.

Muốn mọi `k <= 0` đều trả về `[]`, phải kiểm tra `k` **trước khi cắt
list**:

``` python
if k <= 0:
    return []
```

Sau đó mới sắp xếp và lấy `ranked[:k]`.

## 6. Dùng sorted thay thế

Có. Trong Python, `sorted(trips, key=lambda t: t[1])` là phép sắp xếp ổn
định. Các chuyến có cùng giá sẽ giữ thứ tự tương đối ban đầu. Vì `trips`
ban đầu theo giờ khởi hành, chuyến sớm hơn sẽ đứng trước khi cùng giá.

`sorted()` cũng trả về list mới và không sửa `trips`.

Tuy nhiên, yêu cầu bài tập là tự sửa `merge_sort_by` và không dùng
`sorted()` hoặc `sort()` trong phần cài đặt. Vì vậy, `sorted()` chỉ phù
hợp để giải thích hoặc làm kết quả đối chiếu trong test, không dùng để
thay thế thuật toán được yêu cầu.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

Gọi `n` là số chuyến:

-   `merge_sort_by` có thời gian `O(n log n)`.
-   `cheapest` còn tạo list kết quả tối đa `k` phần tử, nên tổng thời
    gian vẫn là `O(n log n)` khi `n` lớn.
-   Bộ nhớ phụ của Merge sort là `O(n)` cho các list trung gian; ngăn
    xếp đệ quy là `O(log n)`. List kết quả của `cheapest` dùng thêm tối
    đa `O(min(k, n))`, không làm thay đổi mức tổng quát `O(n)`.

Khi `k` rất nhỏ (ví dụ `k = 3`) nhưng `n` rất lớn, có thể dùng **heap
kích thước tối đa k**: duyệt các chuyến một lần, chỉ giữ lại k chuyến
tốt nhất. Ý tưởng này có thể giảm thời gian xuống khoảng `O(n log k)` và
bộ nhớ xuống `O(k)`. Khi cần giữ quy tắc cùng giá thì chuyến sớm trước,
phải thiết kế khóa/tiêu chí phụ để bảo toàn thứ tự đầu vào.

## 8. Bộ dữ liệu thử

Các kết quả dưới đây được chạy sau khi sửa code:

  -------------------------------------------------------------------------------------------------------------------------------------------------------
  Dữ liệu                                                              Kết quả mong đợi        Kết quả sau khi sửa
  -------------------------------------------------------------------- ----------------------- ----------------------------------------------------------
  `cheapest(TRIPS, 0)`                                                 `[]`                    `[]`

  `cheapest(TRIPS, 10)` với 6 chuyến                                   6 mã theo thứ tự giá    `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']`
                                                                       tăng dần, cùng giá giữ  
                                                                       thứ tự ban đầu          

  `cheapest([], 3)`                                                    `[]`                    `[]`

  3 chuyến cùng giá:                                                   `['A', 'B', 'C']`       `['A', 'B', 'C']`
  `[("05:00", 200, "A"), ("08:00", 200, "B"), ("11:00", 200, "C")]`,                           
  `k=3`                                                                                        
  -------------------------------------------------------------------------------------------------------------------------------------------------------

Ngoài bốn trường hợp trên, các test tự động còn kiểm tra:

-   Ba chuyến rẻ nhất.
-   Thứ tự các chuyến cùng giá.
-   `k = 0`, `k = -1`, và list rỗng.
-   `k` lớn hơn số chuyến.
-   Tính ổn định trên 200 bộ dữ liệu ngẫu nhiên bằng cách đối chiếu với
    `sorted()` (chỉ dùng trong test làm chuẩn tham chiếu).

## Kết luận và phần code đã sửa

Có hai lỗi độc lập:

1.  Dùng `<` trong vòng trộn khiến phần tử bên phải thắng khi hai giá
    bằng nhau. Sửa thành `<=` để Merge sort ổn định.
2.  Không chặn `k <= 0` trước khi cắt list. Thêm `if k <= 0: return []`.

Sau khi sửa, kết quả chạy chương trình là:

``` text
Ba chuyến rẻ nhất: ['FT101', 'FT103', 'FT110']
Hai chuyến rẻ nhất: ['FT101', 'FT103']
Khách nhập -1: []
Khách nhập 10: 6 chuyến
```