# CKD Analysis with SVM/SVR (Scikit-learn)

Dự án này phân tích dữ liệu **Chronic Kidney Disease (CKD)** và xây dựng hai mô hình học máy bằng Scikit-learn:
- **SVM Classification**: dự đoán bệnh nhân có CKD hay không.
- **SVR Regression**: dự đoán chỉ số **Blood Urea (bu)**.

Notebook chính: `SVM_SVR_CKD_Analysis.ipynb`

## Cấu trúc thư mục

```text
svm/
├─ SVM_SVR_CKD_Analysis.ipynb
├─ README.md
└─ Chronic_Kidney_Disease/
   ├─ chronic_kidney_disease_full.arff
   ├─ chronic_kidney_disease.arff
   └─ chronic_kidney_disease.info.txt
```

## Nội dung notebook

Notebook đi theo pipeline đầy đủ:
1. Tải và khám phá dữ liệu CKD từ file ARFF.
2. Xử lý giá trị thiếu (`?`, `b?`) bằng Median/Mode.
3. Mã hóa biến phân loại bằng `LabelEncoder`.
4. Phân tích tương quan (heatmap + liệt kê cặp biến có \(|r| > 0.7\)).
5. Chuẩn hóa dữ liệu bằng `StandardScaler`.
6. Chia tập train/test.
7. Huấn luyện và đánh giá **SVM (SVC)**.
8. Huấn luyện và đánh giá **SVR**.
9. Tối ưu siêu tham số bằng `GridSearchCV`.
10. Trực quan hóa và tổng kết kết quả.

## Yêu cầu môi trường

Khuyến nghị Python 3.9+.

Cài thư viện:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
```

## Cách chạy

1. Mở thư mục dự án trong VS Code.
2. Mở file `SVM_SVR_CKD_Analysis.ipynb`.
3. Chọn kernel Python có đủ thư viện.
4. Chạy tuần tự từ cell 1 đến cuối.

## Kết quả đầu ra chính

- Báo cáo chất lượng mô hình SVM: Accuracy, Precision, Recall, F1-Score, Confusion Matrix.
- Báo cáo chất lượng mô hình SVR: MAE, MSE, RMSE, R².
- Kết quả tối ưu tham số từ GridSearchCV cho cả SVM và SVR.
- Biểu đồ trực quan gồm:
  - Confusion Matrix
  - So sánh trước/sau tuning
  - Residuals plot
  - Actual vs Predicted
  - Correlation heatmap

## Ghi chú

- Đường dẫn dữ liệu ARFF hiện tại trong notebook đang dùng đường dẫn tuyệt đối trên máy Windows.
- Nếu đổi máy hoặc đổi vị trí thư mục, hãy cập nhật biến `arff_file` trong notebook cho phù hợp.

## Tác giả

Khang Nguyen

📧 Email: khangnguyen2x0@gmail.com
