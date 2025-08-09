# ML Project with Parkinson's Dataset

## 1. Giới thiệu

Đây là repository chứa các notebook thực hiện các bài toán Machine Learning, cụ thể:

- **`streammlit.ipynb`** – Sử dụng **Streamlit** để xây dựng ứng dụng web tương tác cho mô hình ML (ví dụ hiển thị biểu đồ, nhận dữ liệu đầu vào, dự đoán…)  
- **`SVM_(4).ipynb`** – Triển khai mô hình **Support Vector Machine (SVM)** để phân loại bệnh Parkinson dựa trên bộ dữ liệu âm thanh.

## 2. Dataset – Parkinson’s Voice Data (UCI ML Repository)

- Dataset lấy từ UCI Machine Learning Repository: **Parkinson’s Data Set** (Oxford Parkinson’s Disease Detection Dataset)   
**Số mẫu**: 195 bản ghi từ 31 bệnh nhân.
- **Số đặc trưng (features)**: 22 (ví dụ: MDVP:Fo, Jitter, Shimmer, NHR, HNR, DFA, spread1, PPE…).
- **Nhãn mục tiêu (`status`)**:
  - `0`: Người bình thường
  - `1`: Người mắc bệnh Parkinson
- **Định dạng**: CSV (`parkinsons.data`), không có giá trị thiếu.
- **Link tải**: [https://archive.ics.uci.edu/dataset/174/parkinsons](https://archive.ics.uci.edu/dataset/174/parkinsons)


## 3. Cấu trúc repository
.
├── streammlit.ipynb # Notebook triển khai ứng dụng Streamlit
├── SVM_(4).ipynb # Notebook huấn luyện mô hình SVM
├── README.md # File mô tả project
└── data/
└── parkinsons.data # Dataset Parkinson

## 4. Cài đặt và chạy
### 4.1. Yêu cầu
- Python 3.x
- Các thư viện:
  ```bash
  pip install pandas scikit-learn streamlit matplotlib
### 4.2. Tải dataset
- Truy cập link dataset

- Tải file parkinsons.data và lưu vào thư mục data/

### 4.3. Chạy notebook
- Mở SVM_(4).ipynb bằng Jupyter Notebook hoặc VSCode để huấn luyện và đánh giá mô hình.

- Chạy app web:
```bash
streamlit run streammlit.ipynb
