# Credit Risk Screening Threshold

**Dự án thực nghiệm:** so sánh ba mô hình dự đoán vỡ nợ và chọn ngưỡng ưu tiên rà soát khi số hồ sơ cần xử lý có giới hạn. Dùng [dữ liệu công khai trên Kaggle](data/README.md), không phải dữ liệu ngân hàng và không phải hệ thống duyệt vay.

[Notebook đã chạy](notebooks/credit_risk_modeling.ipynb) · [Báo cáo PDF](reports/Bao_cao_Credit_Risk.pdf) · [Báo cáo HTML (tải xuống để mở)](reports/Bao_cao_Credit_Risk.html) · [Bảng kết quả](outputs/tables/)

## Kết quả chính

Test có **6.392 hồ sơ**, gồm 1.407 ca vỡ nợ. Kịch bản chính không dùng hạng tín dụng hay lãi suất. XGBoost được chọn theo Average Precision (AP) trên Validation, không chọn bằng Test.

| Mô hình | ROC-AUC trên Test | AP trên Test | Ca vỡ nợ tìm được khi cùng rà 1.278 hồ sơ |
| --- | ---: | ---: | ---: |
| Logistic Regression | 0,8012 | 0,5933 | 750 |
| Random Forest | 0,8459 | 0,6926 | 863 |
| **XGBoost** | **0,8703** | **0,7327** | **882** |

![Đường precision–recall trên Test, so kịch bản chính với thí nghiệm thêm hạng và lãi suất](outputs/figures/04_precision_recall_test.png)

### Chọn ngưỡng khi số hồ sơ cần rà bị giới hạn

Với ngân sách giả định 20% trên Validation, ngưỡng XGBoost được khóa ở **0,6262**. Mang nguyên ngưỡng sang Test, số cảnh báo nhầm giảm **734 → 409**, nhưng số ca vỡ nợ phát hiện được cũng giảm **1.045 → 899** so với ngưỡng mặc định 0,50. Lượng hồ sơ rà thực tế là **20,46%** trên Test. Phép này khác đối chứng xếp hạng đúng 1.278 hồ sơ trong bảng trên.

![Hai ma trận nhầm lẫn cho ngưỡng mặc định và ngưỡng khóa của XGBoost](outputs/figures/07_confusion_matrix_test.png)

## Cách làm

- 32.581 dòng gốc, còn 31.958 sau làm sạch; chia Train/Validation/Test theo tỷ lệ 60/20/20 có phân tầng (seed 42). Điền giá trị thiếu, mã hóa và chuẩn hóa chỉ học từ Train.
- So sánh Logistic Regression, Random Forest và XGBoost trên cùng tập. Chọn mô hình và khóa ngưỡng ở Validation; Test dùng để đánh giá.
- Giải thích XGBoost bằng TreeSHAP; thử thêm hạng tín dụng và lãi suất như một kịch bản riêng, vì thời điểm hai biến này có sẵn chưa được xác minh.
- Đây là đánh giá hồi cứu trên một lần chia. Không có định danh khách hàng, thời gian hay chi phí thật; không xác nhận hiệu quả ngoài thời gian, xác suất hiệu chuẩn hoặc công bằng. Không dùng kết quả để tự động chấp nhận hay từ chối khoản vay.

## Tái lập

**Colab:** mở notebook, chọn **Run all** với CPU. Notebook thử tải bản dữ liệu Kaggle đã kiểm tra SHA-256. Nếu không tải được, tải CSV theo [hướng dẫn](data/README.md) rồi đưa vào thư mục làm việc.

**Máy cá nhân (Python 3.12):**

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Mở `notebooks/credit_risk_modeling.ipynb` và chạy toàn bộ. CSV nguồn không nằm trong Git. Phiên bản thư viện và kiểm tra dữ liệu: [manifest.json](outputs/tables/manifest.json).

- `data/`: nguồn và hướng dẫn tải (không commit dữ liệu)
- `notebooks/`: 10 ô mã đã chạy; gồm EDA, huấn luyện, đánh giá và SHAP
- `outputs/figures/`: 7 biểu đồ, có ROC, precision–recall và ma trận nhầm lẫn
- `outputs/tables/`: chia tập, lựa chọn mô hình, ngưỡng khóa, đối chứng Top-K và SHAP
- `reports/`: PDF và HTML đọc offline
