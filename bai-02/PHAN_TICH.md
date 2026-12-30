
# Phân tích lỗi: xếp giá vé bằng Merge Sort

## 1. Cây chia của mã hiện tại

Dữ liệu ban đầu:

[290, 250, 310, 250, 275, 330, 265]

Cây chia của mã hiện tại:

    [290, 250, 310, 250, 275, 330, 265]
                    mid = 3
                  /         
       [290, 250, 310]       [275, 330, 265]
          mid = 1                mid = 1
         /       \              /       
      [290]     [310]         [275]     [265]

Các phần tử bị mất:

- Lần chia đầu: mất 250 tại vị trí 3.
- Nhánh trái: mất 250 tại vị trí 1.
- Nhánh phải: mất 330 tại vị trí 1.

Tổng cộng mất 3 phần tử.

## 2. Lỗi làm mất phần tử

Dòng code sai:

    right = merge_sort(a[mid + 1:])

Lý do: Bỏ qua phần tử tại vị trí mid khi chia nửa phải.

Lỗi này vi phạm bước B3 trong đặc tả.

Cách sửa:

    right = merge_sort(a[mid:])

Ngoài ra, điều kiện cơ sở cũng sai:

    if len(a) == 1:

Phải sửa thành:

    if len(a) <= 1:

Vì list rỗng cũng phải được xem là trường hợp cơ sở.

List một phần tử không bị ảnh hưởng vì khi len(a) == 1, hàm trả về ngay, không thực hiện chia tiếp.

## 3. Lỗi với tuyến chưa mở bán

Khi gọi merge_sort([]):

| Lần gọi | len(a) | mid | Nửa trái | Nửa phải |
| --------- | -----: | --: | ---------- | ---------- |
| 1         |      0 |   0 | []         | []         |
| 2         |      0 |   0 | []         | []         |
| 3         |      0 |   0 | []         | []         |

Giải thích:

- Điều kiện len(a) == 1 không đúng với list rỗng.
- mid = 0.
- a[:0] trả về [].
- a[1:] cũng trả về [].
- Hàm tiếp tục gọi lại chính nó với list rỗng.

Câu hỏi kiểm tra đệ quy có câu trả lời KHÔNG là:

Trường hợp cơ sở có đúng không?

Vì list rỗng không được xử lý nên đệ quy không thể dừng.

## 4. Đầu vào khác gọi đệ quy mãi

Ngoài list rỗng, list có hai phần tử cũng có thể gây đệ quy vô hạn.

Ví dụ:

    a = [5, 4]

Ta có:

- len(a) = 2
- mid = 1
- Nửa trái: [5]
- Nửa phải: a[2:] = []

Trong trường hợp này, nhánh phải tiếp tục gọi đệ quy với list rỗng và không dừng.

## 5. Cây chia và các lần trộn sau khi sửa

Dữ liệu:

    [290, 250, 310, 250, 275, 330, 265]

Cây chia sau khi sửa:

                    [290, 250, 310, 250, 275, 330, 265]
                              /                 
                   [290, 250, 310]          [250, 275, 330, 265]
                     /       \                 /          
                  [290]   [250, 310]       [250, 275]   [330, 265]
                           /      \          /     \      /     
                        [250]   [310]      [250]  [275] [330]  [265]

Các lần trộn:

| Lần trộn | Hai list đầu vào                   | Kết quả                           | Số phép so sánh |
| ---------- | ------------------------------------- | ----------------------------------- | -----------------: |
| 1          | [250], [310]                          | [250, 310]                          |                  1 |
| 2          | [290], [250, 310]                     | [250, 290, 310]                     |                  2 |
| 3          | [250], [275]                          | [250, 275]                          |                  1 |
| 4          | [330], [265]                          | [265, 330]                          |                  1 |
| 5          | [250, 275], [265, 330]                | [250, 265, 275, 330]                |                  3 |
| 6          | [250, 290, 310], [250, 265, 275, 330] | [250, 250, 265, 275, 290, 310, 330] |                  6 |

Tổng số phép so sánh:

    1 + 2 + 1 + 1 + 3 + 6 = 14

Kết quả cuối cùng:

    [250, 250, 265, 275, 290, 310, 330]

## 6. Vì sao trả a[:]

Trong trường hợp cơ sở, sử dụng:

    return a[:]

Thay vì:

    return a

Vì a[:] tạo ra một list mới có cùng phần tử với list ban đầu.

Ví dụ:

    a = [300]

    b = a[:]
    b.append(200)

    print(a)  # [300]
    print(b)  # [300, 200]

Nếu sử dụng return a, kết quả trả về sẽ tham chiếu đến chính list ban đầu. Điều này không đảm bảo yêu cầu trả về list mới.

## 7. Độ sâu đệ quy

Độ sâu đệ quy là số lần chia tối đa trên một nhánh từ list ban đầu đến list có một phần tử.

Công thức:

    Độ sâu = ceil(log2(n))

Với n = 7:

    ceil(log2(7)) = 3

Độ sâu tối đa là 3 lần chia.

Với n = 4000:

    ceil(log2(4000)) = 12

Độ sâu tối đa là 12 lần chia.

Lưu ý: Nếu tính cả lời gọi hàm ban đầu và lời gọi tại lá thì số mức gọi tương ứng là 4 và 13.

## 8. Bộ dữ liệu thử

| Dữ liệu    | Kết quả mong đợi | Kết quả sau khi sửa |
| ------------ | -------------------- | ---------------------- |
| []           | []                   | []                     |
| [300]        | [300]                | [300]                  |
| [5, 4]       | [4, 5]               | [4, 5]                 |
| [5, 2, 5, 1] | [1, 2, 5, 5]         | [1, 2, 5, 5]           |

Các kết quả trên cần được xác nhận bằng cách chạy chương trình.

---

## Kết luận

Nguyên nhân chính khiến ứng dụng FUTA bị lỗi nằm trong hàm merge_sort():

1. Điều kiện cơ sở chỉ kiểm tra list có một phần tử, bỏ qua list rỗng.
2. Chia nửa phải bằng a[mid + 1:] làm mất phần tử tại vị trí mid.

Sau khi sửa hai lỗi trên, thuật toán có thể xử lý list rỗng, list một phần tử, phần tử trùng nhau và giữ nguyên list ban đầu.

Độ phức tạp thời gian của Merge Sort là O(n log n), độ phức tạp bộ nhớ là O(n).
