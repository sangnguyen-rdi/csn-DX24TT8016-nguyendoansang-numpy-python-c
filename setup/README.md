# Cài đặt và chạy

## Môi trường

Notebook dùng NumPy, pandas, Matplotlib, Requests, scikit-learn và ipywidgets. Cài các thư viện trong môi trường Python đang dùng:

```bash
python -m pip install -r setup/requirements.txt
```

Yêu cầu scikit-learn 1.2 trở lên vì notebook dùng tham số `sparse_output` của `OneHotEncoder`. Chưa khóa phiên bản các thư viện còn lại do phiên bản runtime Colab dùng cho lần chạy kết quả chưa được ghi lại; cần ghi lại phiên bản thực tế trước khi dùng kết quả làm báo cáo cuối.

## Chạy notebook

Mở `scr/notebooks/linear_regression.ipynb` từ thư mục gốc repository và chạy lần lượt các cell. Nếu chưa có CSV trong `scr/data/`, notebook tải bộ dữ liệu đã chọn từ Kaggle. Xem [`data/README.md`](./data/README.md) để biết nguồn và phạm vi sử dụng.

Demo widget nằm ở cell cuối và cần các cell huấn luyện chạy trước. Trên Google Colab, notebook bật custom widget manager; trong VS Code/Jupyter local, cần chạy bằng kernel có hỗ trợ ipywidgets.

## Dữ liệu

Xem [`data/README.md`](./data/README.md) để ghi nguồn và cách lấy dữ liệu. Chỉ lưu dữ liệu có quyền phân phối.
