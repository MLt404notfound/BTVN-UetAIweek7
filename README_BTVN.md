# UET.AI2010 – Buổi 8: Từ Hệ chuyên gia đến Học máy và Học sâu

**Sinh viên:** Lê Thiện Minh | **Lớp:** K71A-AI3 | **Đơn vị:** Trường ĐH Công nghệ – ĐHQGHN (UET)

Repository này chứa mã nguồn thực hành, dữ liệu và kết quả chạy thử cho **Buổi 8** học phần UET.AI2010 (*AI hoạt động như thế nào? – Từ Hệ chuyên gia đến Học máy và Học sâu*).

---

## 1. Cấu trúc thư mục

```text
.
├── README.md              # Hướng dẫn chạy, bảng kết quả 14 file và tóm tắt
├── gen_data.py            # Script sinh lại dữ liệu diem_thi.csv, khach_hang.csv, iris.csv
├── ket_qua.txt            # Output tổng hợp của toàn bộ 14 file (nếu xuất từ terminal)
├── code/                  # 14 file thực hành độc lập (01 → 14)
└── data/                  # 3 bộ dữ liệu CSV (diem_thi, iris, khach_hang)
```

---

## 2. Cài đặt và cách chạy

**Yêu cầu:** Python 3 và các thư viện `numpy`, `pandas`, `scikit-learn`, `matplotlib`.

```bash
# Cài đặt thư viện
pip install numpy pandas scikit-learn matplotlib

# (Tùy chọn) Sinh lại dữ liệu cố định (seed = 7)
python gen_data.py

# Chạy từng file từ thư mục gốc
python code/01_linreg.py
python code/02_gradient_descent.py
# ... tương tự cho tới 14_regularization.py
```

**Chạy toàn bộ 14 file và xuất kết quả ra `ket_qua.txt` (PowerShell):**

```powershell
Get-ChildItem code\*.py | Sort-Object Name | ForEach-Object {
    "=== $($_.Name) ==="
    python $_.FullName
    ""
} | Out-File -FilePath ket_qua.txt -Encoding utf8
```

---

## 3. Bảng tổng hợp kết quả 14 file

| STT | File | Chủ đề / Thuật toán | Dữ liệu | Kết quả chính |
| :--- | :--- | :--- | :--- | :--- |
| 01 | `01_linreg.py` | Hồi quy tuyến tính đa biến | `diem_thi.csv` | Hệ số `[0.88, -0.27]`, chặn `1.6`, RMSE `0.71`, $R^2 = 0.897$, dự đoán `(6h, vắng 1)` = **`6.6`** |
| 02 | `02_gradient_descent.py` | Gradient Descent tự cài | `diem_thi.csv` | MSE giảm từ `30.053` → `0.652`, **`w = 0.873, b = 0.915`** |
| 03 | `03_logistic.py` | Hồi quy Logistic | `diem_thi.csv` | Accuracy **`0.867`**; `P(dau)`: 1h=`0.004`, 2h=`0.023`, 3h=`0.131`, 4h=`0.492`, 6h=`0.976` |
| 04 | `04_knn_scratch.py` | k-NN ($k=5$) tự cài | `iris.csv` | Accuracy **`0.978`** |
| 05 | `05_tree.py` | Cây quyết định (`max_depth=3`) | `iris.csv` | Accuracy **`0.933`** (tách theo `rong_canh`, `dai_canh`) |
| 06 | `06_kmeans_scratch.py` | K-Means ($K=3$) tự cài | `khach_hang.csv` | Hội tụ sau **8 vòng**, tâm `[29.0, 73.5]`, `[60.3, 49.0]`, `[88.3, 24.9]`, kích thước `[50, 60, 40]` |
| 07 | `07_qlearning.py` | Q-Learning (lưới $4\times4$) | Tự tạo | Tìm đường tối ưu từ `(0,0)` né bẫy `X=(1,2)` về đích `G=(3,3)` |
| 08 | `08_perceptron.py` | Perceptron 1 lớp | Cổng logic | `AND`: `1.00`, `OR`: `1.00`, `XOR`: **`0.50`** |
| 09 | `09_forward_backward.py` | Lan truyền tới & ngược (1 bước) | 1 mẫu `[1,0]` | `h=[0.646, 0.668]`, `p=0.542`, `L=0.21`, `dW2=[-0.147, -0.152]` |
| 10 | `10_mlp_scratch.py` | MLP `2–4–1` tự cài | Cổng `XOR` | Loss `0.2749` → `0.0006`; dự đoán **`[0.02, 0.98, 0.98, 0.03]`** |
| 11 | `11_moons.py` | So sánh 4 mô hình phi tuyến | `make_moons` | Test acc: Logistic `0.908`, Cây `0.908`, MLP `0.942`, k-NN **`0.950`** *(theo slide)* |
| 12 | `12_digits.py` | MLP `(64, 32)` nhận dạng ảnh | `load_digits` | Train `1.0`, Test **`0.976`** *(theo slide)* |
| 13 | `13_conv.py` | Tích chập 2D (bộ lọc Sobel $3\times3$) | `load_digits` | Ảnh `(8, 8)` → bản đồ đặc trưng **`(6, 6)`** |
| 14 | `14_regularization.py` | Điều chuẩn chống quá khớp | `make_moons` nhiễu cao | Không ĐC: `0.906/0.850`, Weight decay: `0.883/0.858`, Early stopping: `0.778/0.800` *(train/test theo slide)* |

---

## 4. Tóm tắt lý thuyết & thảo luận

* **Hệ chuyên gia vs Học máy vs Học sâu (LLO15):** Học sâu là nhánh con của Học máy, Học máy là nhánh con của AI.
  * **Hệ chuyên gia:** dùng luật NẾU–THÌ do chuyên gia viết; ít dữ liệu, giải thích rõ ràng, phù hợp bài toán hẹp và ổn định.
  * **Học máy:** tự học quy luật từ dữ liệu có cấu trúc; cần lượng dữ liệu vừa phải, giải thích ở mức trung bình.
  * **Học sâu:** dùng mạng nơ-ron nhiều lớp tự học đặc trưng từ dữ liệu thô (ảnh, âm thanh, văn bản); cần rất nhiều dữ liệu và GPU/TPU để huấn luyện.
* **Kiến trúc cơ bản mạng nơ-ron (LLO16):** Gồm lớp đầu vào, các lớp ẩn và lớp đầu ra. Mỗi nơ-ron tính $y = f(w \cdot x + b)$ với hàm kích hoạt phi tuyến (Sigmoid, Tanh, ReLU). Vòng lặp huấn luyện gồm: *Lan truyền tới → Tính mất mát → Lan truyền ngược → Hạ gradient*.
* **So sánh trên Iris:** k-NN ($k=5$) đạt `0.978`, MLP `(16, 8)` đạt `0.956`, Cây quyết định đạt `0.933` (khi kiểm tra chéo 5 phần, cả 3 đạt xấp xỉ `0.960`–`0.967`).