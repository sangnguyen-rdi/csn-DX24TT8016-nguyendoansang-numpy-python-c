# Dữ liệu dùng cho đồ án

## Bộ dữ liệu được chọn

- **Tên:** House Price Prediction Dataset Vietnam - 2024
- **Nguồn Kaggle:** [nguyentiennhan/vietnam-housing-dataset-2024](https://www.kaggle.com/datasets/nguyentiennhan/vietnam-housing-dataset-2024)
- **Tệp:** `vietnam_housing_dataset.csv`
- **Nguồn thu thập được mô tả:** tin đăng từ batdongsan.vn
- **Giấy phép Kaggle khai báo:** CC0-1.0
- **Đơn vị giá theo mô tả Kaggle:** tỷ VND; dữ liệu là tin đăng được thu thập năm 2024, không phải giá giao dịch.
- **Kích thước đã kiểm tra:** 30.229 dòng, 12 cột.
- **Phạm vi đồ án:** dự đoán giá rao trong các tin đăng của bộ dữ liệu; không giới hạn Trà Vinh.

Các trường gồm địa chỉ, diện tích, mặt tiền, đường vào, hướng nhà/ban công, số tầng, phòng ngủ, phòng tắm, pháp lý, nội thất và giá.

### Kiểm tra thiếu dữ liệu sơ bộ

| Cột | Số giá trị thiếu |
|---|---:|
| Address | 0 |
| Area | 0 |
| Frontage | 11.564 |
| Access Road | 13.297 |
| House direction | 21.239 |
| Balcony direction | 24.983 |
| Floors | 3.603 |
| Bedrooms | 5.162 |
| Bathrooms | 7.074 |
| Legal status | 4.506 |
| Furniture state | 14.119 |
| Price | 0 |

Kiểm tra chuỗi địa chỉ cho thấy chỉ có 5 dòng khớp Trà Vinh; dữ liệu tập trung chủ yếu ở TP. Hồ Chí Minh và Hà Nội. Vì vậy, phạm vi được chốt là các tin đăng có trong dataset, không tuyên bố đại diện cho toàn thị trường Việt Nam và không đưa ra kết luận riêng cho Trà Vinh.

Notebook EDA ghi nhận không có dòng trùng hoàn toàn. `Price` có min 1.0, p99 10.0, max 11.5; `Area` có min 3.1 m², p99 275.72 m², max 595 m². Chưa loại giá trị cực đoan vì chưa có nguồn để xác minh; cần nêu đây là giới hạn của phân tích.

Pipeline chỉ fit xử lý thiếu trên tập train: numeric điền median rồi chuẩn hóa; categorical điền mode rồi one-hot. `Price` không thiếu; notebook kiểm tra và dừng nếu gặp giá không dương.

### Cách lấy dữ liệu

Notebook `scr/notebooks/linear_regression.ipynb` tự tải CSV từ Kaggle vào bộ nhớ khi không tìm thấy tệp cục bộ. Nếu tải thủ công, đặt `vietnam_housing_dataset.csv` tại `scr/data/`. CSV không lưu trong repository; người chạy tự tải từ nguồn để tránh đưa dữ liệu thô vào Git.

Giấy phép CC0-1.0 là thông tin được Kaggle khai báo cho dataset; cần dẫn nguồn Kaggle và giữ đúng giới hạn diễn giải ở trên khi dùng kết quả. Giá trị đầu vào trong CSV được notebook kiểm tra và xử lý thiếu trong pipeline; không diễn giải dự đoán như giá thẩm định hay giá giao dịch.
