# Hồi quy tuyến tính dự đoán giá nhà đất

## 1. Thông tin đồ án

| Thông tin | Nội dung |
|---|---|
| Tên đề tài | Hồi quy tuyến tính dự đoán giá nhà đất |
| Môn học | Thực tập đồ án cơ sở ngành |
| Sinh viên thực hiện | Nguyễn Đoàn Sang |
| Mã số sinh viên | 170124084 |
| Lớp | DX24TT8016 |
| Chuyên ngành | Công nghệ thông tin |
| Giảng viên hướng dẫn | Nguyễn Nhứt Lam |
| Email sinh viên | [170124084@rdi.edu.vn](mailto:170124084@rdi.edu.vn) |
| Email liên hệ | [lamnn@tvu.edu.vn](mailto:lamnn@tvu.edu.vn) |
| Số điện thoại | [0982118615](tel:+84982118615) |
| Repository | [Mã nguồn đồ án trên GitHub](https://github.com/sangnguyen-rdi/csn-DX24TT8016-nguyendoansang-numpy-python-c) |
| Trạng thái | Đã hoàn thành thực nghiệm và bản demo |

## 2. Giới thiệu

Đồ án xây dựng mô hình hồi quy tuyến tính dự đoán giá nhà đất bằng thuật toán Gradient Descent tự cài đặt với NumPy, sau đó đối chiếu với `LinearRegression` của scikit-learn. Dự án bao gồm khảo sát dữ liệu, tiền xử lý, huấn luyện, đánh giá mô hình và demo nhập thông tin bất động sản trên Google Colab.

## 3. Chức năng

- Khảo sát phân bố dữ liệu, giá trị thiếu và các giá trị cực đoan.
- Tiền xử lý biến số và biến phân loại; thử nghiệm 5 giá trị learning rate.
- Đánh giá bằng MAE, RMSE, R² và so sánh hai mô hình trên tập test.
- Demo nhập thông tin bất động sản và xem giá dự đoán.

> **Phạm vi dữ liệu:** Dự án dùng bộ House Price Prediction Dataset Vietnam - 2024 trên Kaggle. Đây là dữ liệu giá tin đăng, tập trung nhiều ở Hà Nội và TP. Hồ Chí Minh; không phải giá giao dịch và không đại diện mặc định cho toàn thị trường Việt Nam hay riêng Trà Vinh.

## 4. Mục tiêu

- Dự đoán giá nhà từ các đặc trưng như diện tích, số phòng và vị trí.
- Tự cài đặt hồi quy tuyến tính bằng Gradient Descent với NumPy.
- Khảo sát tiền xử lý, chuẩn hóa và learning rate; theo dõi hàm mất mát.
- So sánh với `LinearRegression` của scikit-learn trên cùng dữ liệu.
- Đánh giá bằng MAE, RMSE, R²; trực quan hóa giá thực tế và giá dự đoán.
- Xây dựng demo nhập thông tin nhà để nhận giá dự đoán.

Các hướng mở rộng như hồi quy đa thức, Ridge/Lasso, dữ liệu nhà đất Trà Vinh hoặc lõi C gọi qua `ctypes` chỉ thực hiện sau khi hoàn thành các mục tiêu chính.

## 5. Cấu trúc repository

```text
.
├── README.md
├── setup/                         # Hướng dẫn môi trường, cài đặt và dữ liệu thử
│   └── data/                       # Hướng dẫn nguồn/cách lấy dữ liệu
├── scr/                           # Mã nguồn, notebook, dữ liệu và kết quả thử nghiệm
│   ├── notebooks/
│   │   └── linear_regression.ipynb
│   ├── src/
│   ├── data/
│   └── outputs/
├── progress-report/               # Báo cáo tiến độ hàng tuần (bắt buộc)
├── thesis/                        # Tài liệu đồ án (bắt buộc)
│   ├── doc/                        # Tài liệu DOC/DOCX
│   ├── html/                       # Tài liệu dạng web
│   ├── abs/                        # Slide, video, tóm tắt báo cáo
│   ├── refs/                       # Tài liệu tham khảo
│   └── pdf/                        # Tài liệu PDF
├── soft/                          # Phần mềm liên quan (nếu có)
└── docker/                        # Tập tin Docker (nếu có)
```

Notebook trong `scr/notebooks/` là pipeline thực nghiệm chính; `setup/` có hướng dẫn môi trường và dữ liệu, còn biểu đồ/bảng kết quả nằm trong `scr/outputs/`. `scr/src/` chưa tách thành package Python độc lập; báo cáo và slide vẫn cần hoàn thiện trong `thesis/`. Các phần mềm và Docker là tùy chọn. Không commit CSV thô; notebook tải dữ liệu từ nguồn Kaggle.

## 6. Môi trường và cách chạy

Notebook hiện có: [`linear_regression.ipynb`](./scr/notebooks/linear_regression.ipynb).

Notebook trong repository có output của lần chạy Colab ngày 17/11/2026. Mở `scr/notebooks/linear_regression.ipynb` trên Colab/VS Code và chạy cell từ trên xuống; nếu CSV chưa có sẵn, notebook tải dữ liệu từ Kaggle.

Để chạy notebook trong môi trường Python local:

1. Từ thư mục gốc repository, cài thư viện bằng `python -m pip install -r setup/requirements.txt`.
2. Mở notebook trong Google Colab hoặc VS Code đã kết nối môi trường Python vừa cài.
3. Chạy các cell từ trên xuống dưới. Nếu chưa có CSV cục bộ, notebook sẽ tải CSV từ bộ dữ liệu đã chọn trên Kaggle.

Demo widget ở cell cuối cần các cell huấn luyện chạy trước. Notebook bật custom widget manager trên Google Colab; trong VS Code/Jupyter local, cần kernel có hỗ trợ ipywidgets. Thư viện đã được liệt kê trong [`setup/requirements.txt`](./setup/requirements.txt); phiên bản runtime Colab dùng cho kết quả hiện tại chưa được ghi lại, nên hướng dẫn này chưa đảm bảo tái lập chính xác phiên bản môi trường.

## 7. Dữ liệu và kết quả

**Bộ dữ liệu được chọn:** [House Price Prediction Dataset Vietnam - 2024 trên Kaggle](https://www.kaggle.com/datasets/nguyentiennhan/vietnam-housing-dataset-2024). Phạm vi đồ án được xác định theo các tin đăng có trong bộ dữ liệu, không giới hạn Trà Vinh. Theo mô tả Kaggle, dữ liệu thu thập từ tin đăng batdongsan.vn, giấy phép được khai báo là CC0-1.0 và giá tính bằng tỷ VND. Kiểm tra CSV cho thấy 30.229 dòng, 12 cột; `Price`, `Area` và `Address` không thiếu nhưng nhiều đặc trưng khác bị thiếu. Chỉ có 5 dòng địa chỉ khớp Trà Vinh; dữ liệu tập trung chủ yếu ở TP. Hồ Chí Minh và Hà Nội.

Đây là dữ liệu **giá tin đăng năm 2024**, không phải giá giao dịch. Do mẫu tập trung ở một số đô thị lớn, kết quả chỉ áp dụng cho dữ liệu và cách lấy mẫu này; không khái quát thành mức giá của toàn Việt Nam hoặc Trà Vinh. CSV không lưu trong repository; notebook tải từ Kaggle nếu chưa có tệp cục bộ.

### Khảo sát và tiền xử lý

EDA ghi nhận **0 dòng trùng hoàn toàn**. Giá có min **1.0**, percentile 99% **10.0**, max **11.5**; diện tích có min **3.1 m²**, percentile 99% **275.72 m²**, max **595 m²**. Có đuôi giá trị lớn; chưa loại dòng ngoại lệ vì không có nguồn độc lập để xác minh đó là tin sai hay bất động sản giá trị cao hợp lệ. Vì vậy, các metric phản ánh dữ liệu gốc sau xử lý thiếu, và giới hạn này cần được nêu trong báo cáo.

Tiền xử lý fit trên tập train: numeric được điền median và chuẩn hóa; categorical được điền mode và mã hóa one-hot. Nhãn `Price` không thiếu và notebook từ chối giá không dương.

Notebook Kaggle tham khảo chưa được dùng làm kết quả đồ án: nó bỏ `Area`, `Bedrooms`, `Bathrooms`, `Floors` và vị trí khỏi tập đặc trưng; gán nhãn MAE/RMSE là “triệu VNĐ” dù tài liệu dataset mô tả giá theo tỷ VND; đồng thời điền thiếu theo nhóm trên toàn bộ dữ liệu trước khi chia train/test. Pipeline của đồ án được tự xây dựng.

### Kết quả thử nghiệm mới nhất — 17/11/2026

Notebook chia dữ liệu thành train/validation/test theo tỷ lệ **64%/16%/20%**. Learning rate được chọn theo RMSE validation thấp nhất; sau đó tiền xử lý được fit lại trên train + validation và test được dùng cho đánh giá cuối.

| Learning rate | Validation MAE | Validation RMSE | Validation R² | Loss cuối (train) |
|---:|---:|---:|---:|---:|
| 0.100 | 1.431696 | 1.787596 | 0.338032 | 0.680985 |
| 0.030 | 1.442152 | 1.795060 | 0.332493 | 0.688394 |
| 0.010 | 1.465925 | 1.813487 | 0.318718 | 0.702375 |
| 0.003 | 1.514286 | 1.854816 | 0.287311 | 0.732098 |
| 0.001 | 1.565924 | 1.907127 | 0.246545 | 0.770325 |

Learning rate được chọn là **0.1**. Trên tập test, NumPy Gradient Descent đạt MAE **1.455249**, RMSE **1.815967**, R² **0.323668**; scikit-learn đạt MAE **1.449082**, RMSE **1.810199**, R² **0.327958**. Loss của mô hình cuối giảm từ **0.878056** xuống **0.677165**.

Các lỗi được tính theo đơn vị giá trong CSV; mô tả Kaggle ghi giá theo tỷ VND. Đây là kết quả lần chạy Colab ngày 17/11/2026 trên giá tin đăng, không phải giá giao dịch; phạm vi kết luận giới hạn ở bộ dữ liệu đã chọn. Demo callback đã được kiểm thử trên Colab với thông tin mẫu và trả về **6.091** theo đơn vị giá CSV; demo trên Jupyter local chưa được kiểm thử.

Lần chạy trước khi có validation là baseline với phép chia train/test khác; các metric cũ không nên so sánh trực tiếp với kết quả trên.

Biểu đồ giá thực tế/dự đoán cho thấy sai số còn phân tán rộng và mô hình có xu hướng dự đoán thấp ở nhóm giá cao; R² khoảng 0.32 nên đây là mô hình baseline, không dùng thay cho định giá. Các biểu đồ và bảng kết quả đã xuất riêng để dùng trong báo cáo:

- [Phân phối giá và diện tích](./scr/outputs/eda_price_area_distributions.png)
- [Loss theo learning rate](./scr/outputs/learning_rate_loss_curves.png)
- [Giá thực tế và dự đoán trên test](./scr/outputs/test_actual_vs_predicted.png)
- [Kết quả validation theo learning rate (CSV)](./scr/outputs/validation_learning_rates.csv)
- [So sánh metric test (CSV)](./scr/outputs/test_model_metrics.csv)

## 8. Tiến độ và lịch sử cập nhật

- Báo cáo tiến độ: [`progress-report/`](./progress-report/).
- Cập nhật README và báo cáo tiến độ tối thiểu hàng tuần.
- Commit thường xuyên theo phần việc thực tế, ít nhất một lần mỗi tuần; báo cáo tiến độ mà không có lịch sử commit cập nhật dự án có thể không được tính là hoàn thành.

