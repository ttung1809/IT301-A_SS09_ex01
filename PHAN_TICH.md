# Phân tích lỗi — Hàng chờ đóng gói `PackingQueue`

## 1. Chuỗi nút sau ba lần `enqueue` của mã hiện tại

Mã `enqueue` ban đầu chỉ gắn nút mới vào sau `tail` mà **không cập nhật `tail`**:

```python
def enqueue(self, order):
    node = Node(order)
    if self.tail is None:
        self.head = node
        self.tail = node
    else:
        self.tail.next = node      # thiếu: self.tail = node
    self._size += 1
```

Diễn biến từng bước:

| Bước | Thao tác | `head` | `tail` | Chuỗi nút thực tế |
|---|---|---|---|---|
| 1 | `enqueue("TK101")` | → TK101 | → TK101 | `head → TK101 ← tail` |
| 2 | `enqueue("TK102")` | → TK101 | → TK101 (không đổi) | `head → TK101 → TK102`, `tail → TK101` |
| 3 | `enqueue("TK103")` | → TK101 | → TK101 (không đổi) | `head → TK101 → TK103`, `tail → TK101` |

Ở bước 3, vì `tail` vẫn là nút TK101 nên lệnh `self.tail.next = node` ghi đè
`TK101.next` từ nút TK102 thành nút TK103. **Nút TK102 bị mất khỏi chuỗi**, không
còn đường nào đi tới nó từ `head`.

Vì vậy `dequeue()` lần 1 trả TK101, lần 2 trả TK103, lần 3 thấy `head is None`
nên báo `IndexError("hàng đợi rỗng")` dù `_size` vẫn còn 1 (mới giảm 2 lần).
Đúng như phản ánh: ba đơn vào hàng nhưng chỉ đóng được hai, TK102 không bao giờ
xuất hiện.

## 2. Sửa `enqueue` và sửa `peek`

**Sửa `enqueue`:** trong cả hai nhánh, sau khi nối nút mới thì `tail` phải trỏ tới
nút mới:

```python
def enqueue(self, order):
    node = Node(order)
    if self.tail is None:          # hàng rỗng
        self.head = node
        self.tail = node
    else:                          # hàng không rỗng
        self.tail.next = node
        self.tail = node           # cập nhật tail
    self._size += 1
```

**Vì sao sau khi sửa, `peek()` trả sai đơn?** Mã cũ dùng `return self.tail.value`,
tức là trả về đơn **cuối hàng** (đơn vừa vào). Khi `enqueue` còn lỗi, `tail` tình
cờ đứng yên ở TK101 nên nhìn qua tưởng đúng; sau khi sửa, `tail` luôn là đơn mới
nhất nên `peek()` lộ rõ là trả sai. Đặc tả yêu cầu `peek()` xem đơn **đầu hàng** —
đơn sẽ được đóng gói tiếp theo — nên phải đọc ở `head`:

```python
def peek(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    return self.head.value       # đầu hàng, không phải tail
```

## 3. Chạy tay "hàng rỗng rồi thêm 2 đơn" khi đã sửa `enqueue`, `peek` nhưng chưa sửa `dequeue`

Ban đầu: `head → TK101 → TK102 → TK103`, `tail → TK103`, `_size = 3`.

| Thao tác | Giá trị lấy | `head` sau đó | `tail` sau đó | `_size` |
|---|---|---|---|---|
| `dequeue()` | TK101 | → TK102 | → TK103 (không đổi) | 2 |
| `dequeue()` | TK102 | → TK103 | → TK103 (không đổi) | 1 |
| `dequeue()` | TK103 | **`None`** | **vẫn → TK103** (chưa sửa) | 0 |

Sau lần `dequeue` lấy TK103, hàng đã rỗng nhưng `tail` vẫn trỏ nút cũ TK103
(`head` và `tail` không còn đồng bộ).

- `enqueue("TK104")`: `tail is not None` nên mã đi nhánh `else`, chạy
  `TK103.next = TK104` — gắn nút mới vào sau **nút cũ đã bị lấy ra**, rồi vẫn
  không cập nhật `tail`. `head` vẫn là `None`, nên TK104 không thể truy cập từ
  `head`; `_size` thành 1.
- `enqueue("TK105")`: `tail` vẫn là TK103, chạy `TK103.next = TK105`, **ghi đè
  TK104**. TK104 cũng bị mất, `_size` thành 2.

Kết quả: `dequeue()` báo `IndexError("hàng đợi rỗng")` trong khi `size()` vẫn báo
còn đơn. Đây chính là lỗi "hàng vừa rỗng mà có đơn mới vào thì đơn đó không đóng
gói được".

## 4. Sửa `dequeue` và lý do `enqueue` dựa vào `tail is None`

**Sửa `dequeue`:** khi lấy nút cuối cùng, `head` thành `None` thì phải đưa `tail`
về `None` để giữ bất biến "hàng rỗng ⇔ cả `head` và `tail` đều `None`":

```python
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    value = self.head.value
    self.head = self.head.next
    if self.head is None:          # vừa lấy nút cuối cùng
        self.tail = None
    self._size -= 1
    return value
```

Sau khi sửa, ở bước lấy TK103: `head = None` và `tail = None`. Lần
`enqueue("TK104")` thấy `tail is None` nên đặt `head = tail = TK104`; lần
`enqueue("TK105")` nối sau TK104 và dời `tail` sang TK105. Hai đơn mới đóng gói
được bình thường.

**Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng?**

- `enqueue` cần biết **có nút cuối nào để nối vào hay không**; `tail` chính là
  con trỏ trả lời câu hỏi đó. Nếu `tail is None` thì không có nút nào, nút mới
  vừa là `head` vừa là `tail`.
- Với `dequeue` đã sửa, hàng rỗng được biểu diễn nhất quán bởi `head is None` và
  `tail is None`; kiểm tra `tail` là kiểm tra trực tiếp điều kiện cần cho thao tác
  nối, không phải duyệt chuỗi, nên vẫn O(1).
- Nếu chỉ kiểm tra `head is None`, khi `tail` còn sót nút cũ (đúng lỗi đang sửa)
  ta sẽ tạo nút mới và cho `head` trỏ vào nó nhưng vẫn có một nhánh nối lẫn lộn
  phía sau `tail`; trạng thái rỗng phải được kiểm tra và bảo trì ở **cả hai đầu**.

## 5. Big-O của bốn thao tác

| Thao tác | Độ phức tạp | Giải thích |
|---|---|---|
| `enqueue(order)` | **O(1)** | Nối vào sau `tail`, cập nhật `tail`. |
| `dequeue()` | **O(1)** | Lấy `head.value`, dời `head` sang nút kế. |
| `peek()` | **O(1)** | Đọc trực tiếp `head.value`. |
| `size()` | **O(1)** | Trả về biến đếm `_size`. |

Nếu **không có `tail`**, `enqueue` phải duyệt từ `head` đến nút cuối để tìm chỗ
nối, tốn **O(n)** mỗi lần thêm.

## 6. Bốn bộ dữ liệu thử

| # | Kịch bản | Thao tác | Kết quả mong đợi |
|---|---|---|---|
| 1 | Hàng 1 đơn | `enqueue("A")`; `peek()`; `dequeue()`; `size()` | `peek()` = `"A"`; `dequeue()` = `"A"`; `size()` = `0`; `head` và `tail` đều `None` |
| 2 | Lấy hết rồi thêm lại | `enqueue("A")`, `enqueue("B")`; `dequeue()` × 2; kiểm tra `head`/`tail`; `enqueue("C")`, `enqueue("D")`; `dequeue()` × 2 | Hai lần đầu trả `"A"`, `"B"`; sau khi hết, `head` = `tail` = `None`; hai lần sau trả `"C"`, `"D"`; `size()` = `0` |
| 3 | `peek()` khi rỗng | Gọi `peek()` trên hàng mới tạo, và trên hàng vừa lấy hết | Cả hai lần đều `IndexError("hàng đợi rỗng")`; tương tự với `dequeue()` khi rỗng |
| 4 | Thêm xen kẽ lấy | `enqueue("A")`, `enqueue("B")`; `dequeue()`; `enqueue("C")`; `peek()`; `dequeue()`; `dequeue()` | Lần lượt trả `"A"`, rồi `peek()` = `"B"`, rồi `"B"`, `"C"`; giữ đúng thứ tự FIFO; `size()` = `0` |

## 7. Vì sao test kiểm tra `q.tail is None` ngay sau khi lấy hết?

Khi lấy nút cuối, `dequeue()` vẫn **trả về đúng giá trị** và `head` trở thành
`None`, nên nếu chỉ nhìn kết quả `dequeue()` hoặc chỉ nhìn `head` thì tưởng mọi
thứ đã đúng. Nhưng nếu quên đưa `tail` về `None`, `tail` vẫn trỏ nút cũ đã rời
hàng — một trạng thái sai **ẩn**, chưa gây lỗi ngay.

Lỗi chỉ lộ ra ở lần `enqueue` kế tiếp: `tail is not None` khiến nút mới bị nối
sau nút cũ thay vì trở thành `head`, nên đơn mới "biến mất" khỏi hàng. Kiểm tra
`q.tail is None` ngay tại thời điểm lấy hết sẽ bắt được lỗi ở đúng gốc, thay vì
đợi đến khi một thao tác sau đó thất bại khó truy vết. Đây chính là bài học
"lấy phần tử cuối cùng mà quên đưa `tail` về `None`".
