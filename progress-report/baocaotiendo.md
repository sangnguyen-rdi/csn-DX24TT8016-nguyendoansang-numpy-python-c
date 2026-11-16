# Báo cáo tiến độ — cập nhật 17/11/2026

## Đề tài

**Hồi quy tuyến tính dự đoán giá nhà đất** — giảng viên hướng dẫn: Nguyễn Nhứt Lam.

## Công việc đã thực hiện

- Xác định yêu cầu: Gradient Descent với NumPy, khảo sát learning rate/chuẩn hóa, so sánh scikit-learn, đánh giá MAE/RMSE/R² và làm demo.
- Kiểm tra notebook trên Google Colab: runtime Linux, Python `/usr/bin/python3`, 2 CPU.
- Ghi nhận `nvidia-smi` không tìm thấy; chưa xác nhận được runtime có GPU hay không.
- Tạo README, hướng dẫn setup ban đầu và cây thư mục repository.
- Tạo các thư mục khung theo yêu cầu; chuyển notebook vào `scr/notebooks/`.
- Kiểm tra notebook Kaggle và CSV công khai `House Price Prediction Dataset Vietnam - 2024`: 30.229 dòng, 12 cột, giá theo mô tả là tỷ VND; CSV chưa được đưa vào repository.
- Phát hiện chỉ có 5 dòng địa chỉ khớp Trà Vinh; nhiều cột đầu vào thiếu dữ liệu, cần đánh giá cẩn thận.
- Chốt dùng bộ dữ liệu Kaggle 2024 cho phạm vi tin đăng có trong dataset, không giới hạn Trà Vinh; giới hạn rõ rằng đây là giá rao và mẫu tập trung ở Hà Nội/TP. Hồ Chí Minh, không đại diện mặc định cho cả nước.
- Phát hiện notebook tham khảo không dùng diện tích/phòng ngủ/phòng tắm/số tầng/vị trí làm đặc trưng; nhãn đơn vị MAE/RMSE có thể sai và điền thiếu trước khi chia tập.
- Tạo pipeline khảo sát và mô hình thử nghiệm riêng trong `scr/notebooks/linear_regression.ipynb`.
- Chạy notebook cập nhật trên Colab với train/validation/test (64%/16%/20%); output xác nhận 30.229 dòng, 12 cột, ma trận sau preprocessing có 94 đặc trưng.
- EDA ghi nhận không có dòng trùng hoàn toàn; Price có p99 10.0/max 11.5, Area có p99 275.72 m²/max 595 m². Giữ các giá trị cực đoan vì chưa có nguồn để xác minh, cần nêu giới hạn khi viết báo cáo.
- Thử 5 learning rate trên validation; chọn `learning_rate=0.1` với validation MAE/RMSE/R² = 1.431696/1.787596/0.338032. Loss giảm theo các vòng lặp.
- Đánh giá test sau khi fit lại trên train + validation: NumPy GD MAE/RMSE/R² = 1.455249/1.815967/0.323668; scikit-learn = 1.449082/1.810199/0.327958. Đơn vị theo giá trong CSV (mô tả Kaggle ghi tỷ VND).
- Bổ sung `setup/requirements.txt` và hướng dẫn cài đặt/chạy notebook. Phiên bản thư viện dùng trong runtime Colab chưa được ghi lại nên dependencies chưa khóa phiên bản đầy đủ.
- Cập nhật demo widget: bật custom widget manager trên Colab và hỗ trợ Jupyter local có ipywidgets.
- Kiểm tra output notebook đã chia sẻ trên Colab: các bảng validation/test và biểu đồ hiển thị, không có lỗi Python; test NumPy GD MAE/RMSE/R² = 1.455249/1.815967/0.323668, scikit-learn = 1.449082/1.810199/0.327958. Chọn learning rate 0.1 (validation MAE/RMSE/R² = 1.431696/1.787596/0.338032).
- Người dùng bấm thử demo trên Colab với thông tin mẫu; callback trả kết quả 6.091 theo đơn vị giá trong CSV. Jupyter local chưa kiểm thử.
- Xuất ba biểu đồ và hai bảng CSV từ notebook vào `scr/outputs/` để dùng trong báo cáo. Biểu đồ test cho thấy dự đoán phân tán rộng và có xu hướng thấp hơn ở nhóm giá cao; R² khoảng 0.32, nên diễn giải đây là baseline.

## Kết quả hiện tại

Đã kiểm tra output lần chạy Colab được chia sẻ. Learning rate 0.1 có RMSE validation thấp nhất trong 5 giá trị thử; loss giảm trong biểu đồ. Trên test, scikit-learn nhỉnh hơn nhẹ so với NumPy Gradient Descent. Demo callback trả dự đoán 6.091 cho thông tin mẫu trên Colab. Output bảng metric, biểu đồ và widget state chứa kết quả demo đã được đồng bộ vào notebook trong repository. Dữ liệu được chốt là tin đăng năm 2024 từ Kaggle; kết quả chỉ phản ánh bộ tin đăng này, không phải giá giao dịch hoặc đại diện cho toàn thị trường Việt Nam.

## Khó khăn / việc cần xác nhận

- Cần điền thông tin liên hệ thật vào README.
- Cần ghi lại phiên bản thư viện thực tế trong Colab để tăng khả năng tái lập môi trường.
- Cần kiểm thử demo trên Jupyter local nếu yêu cầu phải hỗ trợ môi trường này.

## Kế hoạch tuần tiếp theo

1. Bắt đầu viết báo cáo theo mẫu/yêu cầu của khoa; trình bày dữ liệu, tiền xử lý, Gradient Descent, kết quả và giới hạn.
2. Nêu rõ các giá trị cực đoan được giữ nguyên vì chưa có nguồn để xác minh; không diễn giải kết quả như giá giao dịch.
3. Ghi lại phiên bản Python/thư viện từ runtime Colab nếu còn truy cập được.
4. Bổ sung thông tin tác giả thật, hoàn thiện slide/video theo yêu cầu và commit tiến độ.
5. Chỉ kiểm thử demo trên Jupyter local nếu cần hỗ trợ môi trường này.

## Ghi chú commit

Báo cáo này không thay thế yêu cầu commit. Chưa có commit nào được tạo trong phiên này; cần duy trì lịch sử commit ít nhất hàng tuần.
