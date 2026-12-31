# Xa Quê MV — EchoMimicV3-Flash (Kaggle & Google Colab)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/giangptav-cmyk/xa-que-echomimic-colab/blob/main/XaQue_EchoMimicV3_Colab.ipynb)

Bộ notebook miễn phí giúp tạo video ca nhạc từ **1 tấm ảnh + 1 file bài hát** với đầy đủ:
- **Tách riêng giọng hát (Vocal)** bằng `Demucs` để khẩu hình chỉ nhép theo giọng hát, không bị giật theo nhạc nền.
- **Cử động thân thể, tay, biểu cảm khuôn mặt & Lip-sync** bằng `EchoMimicV3-Flash` (8 bước, tối ưu VRAM với `mmgp`, hỗ trợ nối mượt nhiều đoạn).
- **Tự động tạo phụ đề lời bài hát tiếng Việt (SRT)** bằng `Faster-Whisper`.
- **Ghép lại nhạc gốc chất lượng cao + chèn phụ đề MV** và xuất file `XaQue_MV_Final.mp4`.

---

## 1. Chạy trên **Kaggle Notebooks** *(Khuyên dùng — 30 giờ GPU T4 x2/tuần · 30GB RAM)*
- File notebook: [`XaQue_EchoMimicV3_Kaggle.ipynb`](https://github.com/giangptav-cmyk/xa-que-echomimic-colab/blob/main/XaQue_EchoMimicV3_Kaggle.ipynb)
- **Cách nhập vào Kaggle:**
  1. Mở một Notebook mới trên Kaggle (từ trang dataset `xa-que-input` bấm **New Notebook**).
  2. Chọn **File → Import Notebook → Link** và dán:
     `https://github.com/giangptav-cmyk/xa-que-echomimic-colab/blob/main/XaQue_EchoMimicV3_Kaggle.ipynb`
  3. Cột bên phải (**Session options**): bật **Accelerator = `GPU T4 x2`**, **Internet = `ON`**, và gắn **Input = `xa-que-input`**.
  4. Bấm **Run All** → tải file `XaQue_MV_Final.mp4` trong mục **Output (`/kaggle/working`)**.

## 2. Chạy trên **Google Colab**
- File notebook: [`XaQue_EchoMimicV3_Colab.ipynb`](https://colab.research.google.com/github/giangptav-cmyk/xa-que-echomimic-colab/blob/main/XaQue_EchoMimicV3_Colab.ipynb)
- Chọn **Runtime → Change runtime type → `T4 GPU`** → chạy từ **Bước 0 → Bước 7**.
