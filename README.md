# 日本語バトル 3D – Online

Game đối kháng 3D học JLPT N1, chạy trên GitHub Pages.

## Tính năng bản thử nghiệm
- Đấu trường 3D dựng bằng Three.js.
- Luyện tập offline với CPU.
- Tạo phòng và tham gia bằng mã phòng.
- Kết nối P2P bằng PeerJS/WebRTC.
- Câu hỏi từ vựng JLPT N1, trả lời đúng để nạp năng lượng.
- Điều khiển bàn phím và nút cảm ứng.

## Triển khai miễn phí bằng GitHub Pages

1. Tạo tài khoản tại https://github.com/
2. Xác minh email.
3. Đăng nhập GitHub, bấm dấu `+` ở góc trên bên phải → **New repository**.
4. Đặt tên repository: `nihongo-battle-3d-online`.
5. Chọn **Public**, tích **Add a README file**, bấm **Create repository**.
6. Trong repository, bấm **Add file** → **Upload files**.
7. Giải nén ZIP này trên máy tính. Kéo file `index.html` và `README.md` vào trang Upload files.
8. Bấm **Commit changes**.
9. Vào tab **Settings** → **Pages**.
10. Ở **Build and deployment**, chọn **Deploy from a branch**.
11. Branch chọn `main`, folder chọn `/ (root)`, bấm **Save**.
12. Chờ 1–5 phút. Trang Pages sẽ hiển thị link dạng:
    `https://TEN-GITHUB-CUA-BAN.github.io/nihongo-battle-3d-online/`

## Cách chơi online
1. Mở link website bằng Chrome hoặc Edge.
2. Người thứ nhất bấm **Tạo phòng**.
3. Gửi mã phòng 5 ký tự cho bạn bè.
4. Người thứ hai mở cùng link, nhập mã và bấm **Tham gia phòng**.
5. Host điều khiển Ninja bằng A/D/W/F/G/H; khách điều khiển Samurai bằng các nút trên màn hình hoặc bàn phím tương ứng (A/D/W/F/G/H).

## Lưu ý kỹ thuật
- GitHub Pages chỉ host website tĩnh. PeerJS Cloud dùng để trao đổi tín hiệu; dữ liệu trận đấu đi trực tiếp qua WebRTC giữa hai trình duyệt.
- PeerJS Cloud là dịch vụ miễn phí do PeerJS cung cấp nhưng không có cam kết SLA. Kết nối P2P có thể thất bại ở một số mạng/NAT; khi đó cần TURN relay hoặc server riêng.
- Đây là bản MVP thử nghiệm 1 host + 1 guest. Chưa có matchmaking công khai, tài khoản, lưu điểm, 2v2 thực sự hoặc chống gian lận.
- Thư viện Three.js và PeerJS được tải từ CDN, vì vậy người chơi cần Internet.
- Không đưa thông tin cá nhân hoặc bí mật vào repository public.
