# Đồ án: Vision Language Action Instruction Tuning: From Understanding to Manipulation

**Môn học:** Nhập môn học máy

**Mã đề tài:** 29

## 👥 Danh sách thành viên (Nhóm 3 người)

| STT | Họ và Tên | MSSV | Vai trò dự kiến |
|:---:|:---|:---|:---|
| 1 | Lê Đức Phúc | 23122045 | Model Setup & Làm slide |
| 2 | Nguyễn Tấn Tài | 23122050 | Data Processing & Experiment |
| 3 | Kpuih Thuing | 23122054 | Training Pipeline & Báo cáo |

## 🎯 Mục tiêu đồ án (Scope)

Đề tài tập trung vào việc nghiên cứu cơ chế **Instruction Tuning** trong các mô hình Vision-Language-Action (VLA), cho phép mô hình chuyển đổi từ việc nhận thức hình ảnh/ngôn ngữ sang khả năng thao tác vật lý.

Theo yêu cầu "Mini Implement", repository này được xây dựng để:
- Setup thành công kiến trúc mô hình VLA cơ bản.
- Tải và xử lý dataset kiểm chứng (tested datasets).
- Huấn luyện mô hình từ đầu (from scratch) thành công **tối thiểu 1 epoch** để chứng minh pipeline hoạt động ổn định.

## 📁 Cấu trúc Repository

```
InstructVLA/
├── data/ # Chứa script tải dữ liệu (Dữ liệu gốc được chặn bởi .gitignore)
├── docs/ # Paper, slide, báo cáo
├── models/ # Định nghĩa kiến trúc mạng (Vision Encoder, LLM, Action Head)
├── utils/ # Các hàm hỗ trợ (data loader, metrics)
├── notebooks/ # Notebook kiểm thử (Exploratory Data Analysis)
├── results/ # Lưu kết quả huấn luyện
├── train.py # Script chạy huấn luyện chính
├── requirements.txt # Danh sách thư viện cần thiết
└── README.md
```

## ⚙️ Cài đặt môi trường

Khuyến nghị sử dụng Python 3.9+ và môi trường ảo (Virtual Environment).

```bash
# 1. Clone repository
git clone https://github.com/RamanujanJR/InstructVLA.git
cd vla-instruction-tuning
# 2. Tạo môi trường ảo (Tuỳ chọn nhưng khuyến nghị)
python -m venv venv
source venv/bin/activate # (Trên Windows dùng: venv\Scripts\activate)
# 3. Cài đặt thư viện
pip install -r requirements.txt
```

## 🚀 Hướng dẫn chạy thử (Quickstart)

*(Lưu ý: Phần này sẽ được cập nhật chi tiết sau khi nhóm hoàn thiện script)*

Hiện tại, để kiểm tra pipeline huấn luyện 1 epoch, sử dụng lệnh:

```bash
python train.py
```

## 📚 Tài liệu tham khảo chính

* [Bài báo gốc (arXiv: 2507.17520v2) - TBD]