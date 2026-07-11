# Đồ án: Vision Language Action Instruction Tuning: From Understanding to Manipulation

**Môn học:** Nhập môn học máy

**Mã đề tài:** 29

## 👥 Danh sách thành viên (Nhóm 3 người)

| STT | Họ và Tên | MSSV | Vai trò dự kiến |
|:---:|:---|:---|:---|
| 1 | Lê Đức Phúc | 23122045 | Model Setup & Training Pipeline |
| 2 | Nguyễn Tấn Tài | 23122050 | Data Processing & Experiment |
| 3 | Kpuih Thuing | 23122054 | Lên kế hoạch & Làm slide |

## 🎯 Mục tiêu đồ án và Thực tế triển khai

Đề tài tập trung vào việc nghiên cứu cơ chế **Instruction Tuning** trong các mô hình Vision-Language-Action (VLA), cho phép mô hình chuyển đổi từ việc nhận thức hình ảnh/ngôn ngữ sang khả năng thao tác vật lý.

Dựa trên những hạn chế về mặt tài nguyên phần cứng đối với một mô hình LLM quy mô 7 Tỷ tham số (7B Parameters), nhóm đã thiết lập và chạy thành công pipeline Fine-tuning (LoRA) trên nền tảng Kaggle.

**Những gì nhóm đã đạt được trong repository này:**
1. Clone và thiết lập thành công mã nguồn OpenVLA, xử lý toàn bộ các lỗi tương thích thư viện (Tensorflow-graphics, Numpy 2.0).
2. Viết script tải dữ liệu offline (~9.5GB RLDS Libero Dataset) và Base Model (~14GB OpenVLA-7B) để vượt qua giới hạn internet của nền tảng huấn luyện.
3. Chạy thành công tiến trình huấn luyện LoRA cho 17.100 steps (~1 epoch) với Batch Size 16, Loss giảm ổn định từ `4.64` xuống `2.98` và Action Accuracy đạt mức `0.35` - `0.47`.

## 📁 Cấu trúc Repository hiện tại

Nhóm áp dụng cách tiếp cận **Reproducible Notebooks**. Thay vì lưu toàn bộ mã nguồn của tác giả, nhóm cung cấp 3 scripts tự động hóa toàn bộ quá trình: clone code, patch lỗi, tải data và huấn luyện.

```text
InstructVLA/
├── notebooks/
│   ├── 01_dataset_and_env_setup.ipynb  # Tải Libero dataset, clone openvla, tải offline wheels
│   ├── 02_base_model_download.ipynb    # Tải model OpenVLA-7B từ HuggingFace Hub
│   └── 03_training_pipeline.ipynb      # Cài đặt môi trường offline và chạy torchrun finetune.py
├── docs/                               # Chứa slide thuyết trình và báo cáo PDF
└── README.md

```

## ⚙️ Hướng dẫn tái tạo kết quả (Kaggle Environment)

Toàn bộ pipeline được thiết kế để chạy trên Kaggle nhằm tận dụng tài nguyên GPU mạnh mẽ. Vui lòng thực hiện tuần tự các bước sau:

**Bước 1: Chuẩn bị dữ liệu và Môi trường (Notebook 01)**

* Tạo một Kaggle Notebook mới, import `01_dataset_and_env_setup.ipynb`.
* Bật Internet. Chạy toàn bộ cell để tải Libero Dataset, clone mã nguồn và tải các file cài đặt `.whl` offline.
* Sau khi chạy xong, sử dụng tính năng **"Save Version" (Lưu phiên bản)** để xuất Output thành một Kaggle Dataset (ví dụ: `openvla-code-and-data`).

**Bước 2: Tải Base Model (Notebook 02)**

* Tạo Kaggle Notebook mới, import `02_base_model_download.ipynb`.
* Bật Internet. Chạy script để tải mô hình `openvla-7b` (khoảng 14GB).
* Save Version và xuất Output thành Kaggle Dataset thứ hai (ví dụ: `openvla-base-model`).

**Bước 3: Huấn luyện mô hình (Notebook 03)**

* Tạo Kaggle Notebook mới, import `03_training_pipeline.ipynb`.
* **Add Data:** Thêm 2 Dataset đã tạo ở Bước 1 và Bước 2 vào notebook này.
* **Tắt Internet** (tùy chọn, vì thư viện đã có sẵn dạng offline wheels).
* Chọn GPU (Khuyến nghị các dòng GPU có VRAM cao).
* Chạy notebook. Quá trình này sẽ tự động copy code vào thư mục working, cài đặt thư viện từ file `.whl`, tự động chèn log vào file `finetune.py`, và khởi chạy lệnh `torchrun` với cấu hình LoRA r=32.

## 📊 Kết quả Huấn luyện sơ bộ

* **Dataset:** `libero_all_mix`
* **Total Steps:** 17,100
* **Peak Action Accuracy:** ~ 0.4732 (Step 16,100)
* **Final Train Loss:** 2.9890
* Checkpoints được lưu tự động tại: `/kaggle/working/runs_libero_all/`

## 📚 Tài liệu tham khảo chính

* T. Kim et al., *OpenVLA: An Open-Source Vision-Language-Action Model* (arXiv: 2507.17520v2)
* [OpenVLA GitHub Repository](https://github.com/openvla/openvla)