# Merry Christmas

Thiệp chúc mừng Giáng Sinh trực tuyến với hiệu ứng tuyết rơi, pháo hoa, đếm ngược và nhạc nền.

## Demo


## Tính năng

- **Thiệp mở** — Animation thiệp Giáng Sinh tự động mở khi vào trang
- **Tuyết rơi** — Hiệu ứng tuyết rơi bằng Canvas với các ký tự tuyết xoay
- **Đếm ngược** — Bộ đếm ngược đến ngày Giáng Sinh 25/12 với hiệu ứng lật số
- **Pháo hoa** — Hiệu ứng pháo hoa tự động bắn định kỳ
- **Nhạc nền** — Playlist 4 bài nhạc Giáng Sinh, tự động chuyển bài
- **Lời chúc xoay vòng** — 8 câu chúc tiếng Việt tự động thay đổi
- **Hộp quà** — Nhấn để nhận lời chúc ngẫu nhiên kèm confetti
- **Gửi bạn bè** — Tạo link cá nhân hóa với tên người nhận (`?to=TenBanBe`)
- **Hiệu ứng con trỏ** — Sparkle lấp lánh theo chuột/touch
- **Trang trí** — Cây thông, người tuyết, ông già Noel bay, chuông lắc, dây đèn, ngôi sao nhấp nháy
- **Parallax** — Background di chuyển theo chuột
- **Responsive** — Hiển thị tốt trên cả máy tính và điện thoại

## Cấu trúc

```
MerryChrismasCanvas/
├── index.html          # Trang chính (HTML + CSS + JS trong 1 file)
├── images/             # Hình ảnh trang trí
│   ├── bg1.jpg         # Background
│   ├── tree.png        # Cây thông
│   ├── snowman.png     # Người tuyết
│   ├── santa.png       # Ông già Noel
│   ├── bell.png        # Chuông
│   └── seo.png         # Ảnh SEO/OG
├── music/              # Nhạc nền
│   ├── last-chrismas.mp3
│   ├── hoa-nhip-giang-sinh.mp3
│   ├── 1.mp3
│   └── chill.mp3
└── README.md
```

## Cá nhân hóa

Thêm tham số `?to=` vào URL để gửi lời chúc đến người cụ thể:

```
https://domain/?to=Nguyen%20Van%20A
```

## Công nghệ

- HTML / CSS / JavaScript thuần (Vanilla)
- Canvas API (tuyết rơi)
- Google Fonts (Mountains of Christmas, Dancing Script, Quicksand)
- Deploy trên Vercel
