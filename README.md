# Xa Quê MV — EchoMimicV3-Flash Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/giangptav-cmyk/xa-que-echomimic-colab/blob/main/XaQue_EchoMimicV3_Colab.ipynb)

Notebook Google Colab miễn phí (chạy trên **GPU T4 15GB VRAM**) giúp tạo video ca nhạc từ **1 tấm ảnh + 1 file bài hát** với đầy đủ:
- **Tách riêng giọng hát (Vocal)** bằng `Demucs` để khẩu hình chỉ nhép theo giọng hát, không bị giật theo nhạc nền.
- **Cử động thân thể, tay, biểu cảm khuôn mặt & Lip-sync** bằng `EchoMimicV3-Flash` (8 bước, tự tối ưu VRAM với `mmgp`, hỗ trợ nối mượt nhiều đoạn cho video dài).
- **Tự động tạo phụ đề lời bài hát tiếng Việt (SRT)** bằng `Faster-Whisper` (có ô chỉnh lại chữ trước khi xuất).
- **Ghép lại nhạc gốc chất lượng cao + chèn phụ đề MV** và tự tải file `.mp4` về máy.

## Hướng dẫn nhanh
1. Bấm nút **Open in Colab** ở trên (hoặc mở trực tiếp [XaQue_EchoMimicV3_Colab.ipynb](https://colab.research.google.com/github/giangptav-cmyk/xa-que-echomimic-colab/blob/main/XaQue_EchoMimicV3_Colab.ipynb)).
2. Vào **Thời gian chạy (Runtime) → Thay đổi loại thời gian chạy → Chọn `T4 GPU`** → bấm **Lưu**.
3. Chạy lần lượt từ **Bước 0** đến **Bước 7**. Nên chạy thử `15–20` giây trước để kiểm tra kết quả rồi mới chạy đoạn dài hơn hoặc cả bài.
