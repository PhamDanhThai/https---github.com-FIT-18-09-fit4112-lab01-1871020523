# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** ........................................  
**Lớp:** ........................................  
**Mã sinh viên:** ........................................  
**Dữ liệu:** `transactions_demo.csv` (dữ liệu demo giả lập)  
**Link mã nguồn:** https://github.com/FIT-18-09/fit4112-lab01-1871020523

## 1. Làm sạch và tạo giỏ hàng

- Số dòng trước/sau làm sạch: **152 / 149**; loại **3 dòng**.
- Các dòng bị loại gồm: 1 hóa đơn hủy có `InvoiceNo` bắt đầu bằng `C` và số lượng âm; 1 dòng có `UnitPrice = 0`; 1 dòng thuộc `France` vì phạm vi phân tích chỉ chọn `United Kingdom`.
- Số hóa đơn hợp lệ: **40**.
- Kích thước ma trận basket: **40 hóa đơn × 9 sản phẩm**.
- Mỗi hàng là một hóa đơn; mỗi cột là một sản phẩm. `1` nghĩa là hóa đơn có mua sản phẩm, `0` nghĩa là không mua. Số lượng mua nhiều chiếc vẫn chỉ được mã hóa thành `1` vì Apriori phân tích sự xuất hiện của mặt hàng, không phân tích số lượng.

Hóa đơn hủy và số lượng âm cần loại để không coi hàng bị trả/hủy là nhu cầu mua thực tế. Đơn giá không dương không phù hợp với dữ liệu doanh thu bán hàng. Việc lọc quốc gia giúp phạm vi phân tích nhất quán theo yêu cầu notebook.

## 2. Năm luật kết hợp đáng chú ý

Các luật dưới đây lấy từ lần chạy `MIN_SUPPORT = 0.10`, `MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3`.

| STT | Nếu mua (tiền đề) | Thì thường mua (kết quả) | Support | Confidence | Lift |
|---:|---|---|---:|---:|---:|
| 1 | Eggs | Rice, Tea | 0.200 | 1.000 | 5.000 |
| 2 | Cookies, Rice | Eggs | 0.175 | 1.000 | 5.000 |
| 3 | Milk | Coffee, Tea | 0.200 | 0.615 | 3.077 |
| 4 | Coffee | Milk | 0.250 | 1.000 | 3.077 |
| 5 | Rice | Eggs | 0.200 | 0.800 | 4.000 |

**Cách đọc chỉ số:** ví dụ luật `Coffee → Milk` có support 0.25 nghĩa là 25% tổng số hóa đơn có cả Coffee và Milk; confidence 1.00 nghĩa là trong dữ liệu demo, tất cả hóa đơn có Coffee cũng có Milk; lift khoảng 3.077 nghĩa là sự xuất hiện của Milk trong nhóm có Coffee cao khoảng 3.077 lần so với tỷ lệ Milk chung.

## 3. Thử thay đổi min_support

Giữ nguyên `MIN_CONFIDENCE = 0.30` và `MAX_LEN = 3`, chạy trên cùng ma trận 40 hóa đơn × 9 sản phẩm.

| min_support | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

**Nhận xét:** khi tăng min_support từ 0.10 lên 0.20, một tập mục phải xuất hiện trong ít nhất 20% hóa đơn thay vì 10% mới được giữ lại. Vì vậy nhiều tập mục ít phổ biến bị loại, kéo theo ít tổ hợp đủ điều kiện sinh luật hơn. Số tập mục phổ biến giảm từ 70 xuống 35 và số luật giảm từ 211 xuống 84.

## 4. Diễn giải 2 luật

- **Luật `Coffee → Milk`:** support 0.25, confidence 1.00, lift 3.077. Trong 40 hóa đơn, 25% có cả Coffee và Milk. Trong tập demo, mọi hóa đơn có Coffee đều có Milk. Lift lớn hơn 1 cho thấy hai mặt hàng đồng xuất hiện nhiều hơn mức kỳ vọng nếu độc lập. Đây là mối liên hệ trong dữ liệu, không chứng minh Coffee khiến khách mua Milk.
- **Luật `Milk → Coffee, Tea`:** support 0.20, confidence khoảng 0.615, lift khoảng 3.077. Có 20% hóa đơn chứa đồng thời Milk, Coffee và Tea; trong số hóa đơn có Milk, khoảng 61.5% cũng có cả Coffee và Tea. Đây có thể là gợi ý để thử trưng bày nhóm đồ uống cùng nhau.

Một ví dụ cho thấy không nên chỉ nhìn confidence: `Cookies → Tea` có confidence 1.00 nhưng lift chỉ 1.25. Tea vốn đã xuất hiện phổ biến trong dữ liệu, nên confidence cao chưa chắc là mối liên hệ nổi bật; cần xem thêm lift và support.

## 5. Đề xuất và giới hạn

- **Đề xuất:** thử đặt Coffee cạnh Milk hoặc tạo gợi ý mua kèm Coffee–Milk tại quầy/ứng dụng. Có thể thử thêm nhóm Milk–Coffee–Tea ở khu vực đồ uống.
- **Căn cứ:** luật `Coffee → Milk` có confidence 1.00, lift 3.077 và support 0.25 trong tập demo. Nên thử nghiệm ở quy mô nhỏ và theo dõi tỷ lệ mua kèm thực tế trước khi triển khai rộng.
- **Hạn chế:** dữ liệu là dữ liệu demo giả lập, chỉ có 40 hóa đơn và 9 sản phẩm; kết quả không đại diện cho hành vi mua sắm thực tế. Luật kết hợp thể hiện đồng xuất hiện, không chứng minh quan hệ nhân quả và không xét đặc điểm khách hàng, thời gian hay lợi nhuận.

## 6. Tệp đầu ra

Sau khi chạy lần lượt ba notebook, các tệp được tạo trong `data/processed/`:
- `cleaned_transactions.csv`
- `basket_bool.csv`
- `association_rules.csv` (lần chạy `MIN_SUPPORT = 0.10`)

**Lưu ý:** các con số trong báo cáo được tính trên dữ liệu demo có sẵn trong repository. Nếu thay dữ liệu hoặc thay tham số, cần chạy lại notebook và cập nhật báo cáo theo kết quả mới.
