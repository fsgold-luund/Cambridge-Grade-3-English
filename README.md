# Cambridge Grade 3 English — Interactive Learning Platform

Nền tảng học tiếng Anh tương tác cho học sinh Lớp 3 theo giáo trình Cambridge Global English, dành cho giáo viên và học sinh Việt Nam.

## 📂 Cấu trúc

```
├── Cambridge_Grade3_ULTIMATE_ENHANCED.html   ← Mở file này bằng trình duyệt
├── videos/                                   ← Video bài học cho từng Unit
│   ├── unit1.mp4 ... unit10.mp4
└── images/                                   ← Hình minh họa (phong cách EduKids)
    ├── classroom.jpg, zoo.jpg, home_kitchen.jpg, playground.jpg, park.jpg, beach.jpg
    └── bobby_mascot.jpg
```

## 🚀 Cách sử dụng

1. Clone hoặc tải repo này về.
2. Mở `Cambridge_Grade3_ULTIMATE_ENHANCED.html` bằng trình duyệt (Chrome/Edge/Safari).
3. Giữ nguyên cấu trúc thư mục — file HTML tham chiếu tới `videos/` và `images/` bằng đường dẫn tương đối.

## ⚠️ Lưu ý về `videos/unit9.mp4` (322MB)

File này **vượt quá giới hạn 100MB/file của GitHub** nên **không được đưa vào lần commit/push đầu tiên** (xem `.gitignore`). Cách bổ sung sau:

- **Cách 1 (khuyên dùng — đơn giản nhất):** Vào tab **Releases** trên GitHub → **Draft a new release** → kéo thả `unit9.mp4` vào phần đính kèm (hỗ trợ tới 2GB, không cần cài thêm gì) → Publish. Sau đó cập nhật đường dẫn video Unit 9 trong file HTML trỏ tới link tải từ Release đó (hoặc để trong thư mục local như hướng dẫn dưới).
- **Cách 2:** Cài [Git LFS](https://git-lfs.github.com/), chạy `git lfs install && git lfs track "*.mp4"` trước khi add/commit lại toàn bộ thư mục `videos/`.
- **Cách 3:** Giữ file này ở máy local / Google Drive riêng, chỉ chia sẻ nội bộ, không đưa lên GitHub.

## 🎓 Nội dung

10 Units × 3 Lessons = 30 bài học hoàn chỉnh, mỗi bài 20 câu hỏi (600 câu), video, từ vựng minh họa, phát âm, chứng chỉ PDF, bảng xếp hạng, thành tích, và bảng điều khiển giáo viên.
