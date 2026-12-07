# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên

chia đôi kết quả là số nguyên và không mất đơn dùng (batch+1)//2

## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
| ---- | ----------- | --------------------------- | --------- |
| 1    | 1000        | 1000>=500                   | 500       |
| 2    | 500         | 500>=500                    | 250       |

Cách sửa điều kiện:
đổi >= thành > để khi batch bằng 500 thì vòng lặp dừng

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

vì khi = 0 batch >= capacity luôn đúng nên batch luôn dương
| Lượt | batch |
| ---- | ----- |
| 1 | 50 |
| 2 | 25 |
| 3 | 13 |
| 4 | 7 |
| 5 | 4 |
| 6 | 2 |
| 7 | 1 |
| 8 | 0 |
| 9 | 0 |
Kiểm tra cần thêm trước vòng lặp:
if capacity <= 0:
return None

## 4. Số lần chia đôi theo n

| n         | Số lần chia |
| --------- | ----------- |
| 1.000     | 1           |
| 10.000    | 5           |
| 100.000   | 8           |
| 1.000.000 | 11          |

## 5. Vì sao là O(log n)

vì thuật toán này dùng cách chia đôi số lượng đơn sau mỗi lần lặp

## 6. Ước lượng với 8.000.000 đơn

với sức chứa là 500 thì sau 14 lần chia số đơn còn lại là 489<500 nên chương trình dừng
