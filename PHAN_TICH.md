# PHÂN TÍCH BÀI TOÁN TÍNH DOANH THU THEO KHOẢNG NGÀY

## 1. Mục tiêu

Cho danh sách `revenue`, trong đó `revenue[i]` là doanh thu của ngày thứ `i + 1`, cùng danh sách câu hỏi `queries`. Mỗi câu hỏi gồm `(first_day, last_day)`.

Yêu cầu tính tổng doanh thu từ ngày `first_day` đến hết ngày `last_day`, với cách đánh số ngày bắt đầu từ 1.

## 2. Ý tưởng: Prefix Sum

Dùng mảng cộng dồn `prefix`:

- `prefix[0] = 0`.
- `prefix[k]` là tổng doanh thu của `k` ngày đầu tiên.
- Công thức xây dựng: `prefix[k] = prefix[k - 1] + revenue[k - 1]`.

Tổng doanh thu từ ngày `L` đến ngày `R` được tính bằng:

`prefix[R] - prefix[L - 1]`

Vì vậy, mỗi câu hỏi chỉ cần hai lần truy cập mảng và một phép trừ.

## 3. Cấu trúc các hàm

### `build_prefix(revenue)`

Duyệt danh sách doanh thu đúng một lần để tạo mảng cộng dồn có độ dài `n + 1`.

### `period_total(prefix, first_day, last_day)`

Trả về tổng doanh thu trong khoảng ngày được yêu cầu bằng công thức hiệu hai prefix sum.

### `answer_all(revenue, queries)`

Tạo mảng cộng dồn đúng một lần trước vòng lặp truy vấn. Sau đó sử dụng lại mảng này để trả lời tất cả câu hỏi.

## 4. Độ phức tạp

Gọi `n` là số ngày và `q` là số câu hỏi:

| Công việc | Độ phức tạp |
|---|---:|
| Xây dựng prefix sum | `O(n)` |
| Trả lời một câu hỏi | `O(1)` |
| Trả lời q câu hỏi | `O(q)` |
| Toàn bộ chương trình | `O(n + q)` |
| Bộ nhớ phụ | `O(n)` |

Không được gọi `build_prefix(revenue)` bên trong vòng lặp xử lý từng câu hỏi, vì như vậy sẽ tốn `O(n × q)` thời gian.

## 5. Kết quả mẫu

Với:

`revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`

Mảng cộng dồn thu được:

`prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`

| Khoảng ngày | Tổng doanh thu |
|---|---:|
| 1 đến 10 | 550 triệu đồng |
| 3 đến 5 | 186 triệu đồng |
| 7 đến 7 | 47 triệu đồng |
| 1 đến 1 | 42 triệu đồng |
| 10 đến 10 | 63 triệu đồng |

## 6. Các trường hợp kiểm thử

- Một ngày: tổng phải bằng doanh thu của ngày đó.
- Toàn bộ khoảng ngày.
- Khoảng ngày chỉ có một ngày.
- Danh sách câu hỏi rỗng.
- Danh sách doanh thu rỗng.
- Kiểm tra tất cả khoảng ngày có thể có trên dữ liệu mẫu.
- Kiểm tra hiệu năng với 20.000 ngày và 20.000 câu hỏi trong giới hạn 2 giây.

## 7. Cách chạy

Chạy chương trình:

```bash
python doanh_thu_ngay.py
```

Chạy kiểm thử:

```bash
python -m pytest -v
```

Đặt `doanh_thu_ngay.py`, `test_doanh_thu_ngay.py` và `PHAN_TICH.md` trong cùng một thư mục.
