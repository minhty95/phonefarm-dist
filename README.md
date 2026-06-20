# phonefarm-dist (public) — kênh phát hành & cập nhật

Chứa `appcast.xml` + các bản build `.zip` (qua Releases) cho Sparkle.
Để **public** nên app khách tải update được; an toàn vì bản build đã biên dịch (Nuitka) + khoá license máy.

- SUFeedURL (khai trong app): `https://raw.githubusercontent.com/minhty95/phonefarm-dist/main/appcast.xml`
- Bản build `.zip` đặt ở Releases; `appcast.xml` (raw, cố định) trỏ tới chúng.
- KHÔNG đẩy source / khoá private lên đây.
