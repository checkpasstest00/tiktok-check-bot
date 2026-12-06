# Bot Telegram check kênh TikTok

Gửi username/link TikTok → bot trả về báo cáo: thống kê kênh (follow, đang follow,
lượt thích, video, bạn bè) + chi tiết (nickname, mã người dùng, riêng tư, ngày tạo,
quốc gia, liên kết) kèm các nút: Thu Gọn Lại, Gỡ Liên Kết Ngoài, Định Giá Kênh,
Nhóm Chat Tiktok.

## Dữ liệu lấy từ đâu?

Bot đọc trực tiếp trang profile TikTok công khai (`tiktok.com/@username`) và bóc
dữ liệu JSON nhúng trong HTML — cách này không qua API trung gian nên không bị
chặn IP máy chủ. Tất cả đều là thông tin public của kênh (không cần đăng nhập
TikTok). Lưu ý: nếu TikTok đổi cấu trúc trang, bot có thể cần cập nhật lại.

## 1. Lấy token bot

1. Mở Telegram, chat với **@BotFather** → `/newbot` → đặt tên → nhận **token**.
2. (Tuỳ chọn) Gửi link nhóm chat TikTok của sếp cho bot qua biến `GROUP_URL`.

## 2. Host trên Botkeep (botkeep.cloud)

1. Đăng ký tài khoản (đang có Founder Free: đăng ký trước 15/10 17:00 giờ Italy).
2. Tạo workload mới → chọn profile **Python**.
3. Đưa code lên: import từ GitHub, upload ZIP (2 file `bot.py` + `requirements.txt`),
   hoặc tạo workspace trống rồi paste code vào.
4. Cài thư viện: `pip install -r requirements.txt`
5. Vào phần **secrets / environment** của workload, thêm biến:
   - `BOT_TOKEN` = token lấy từ @BotFather (bắt buộc)
   - `GROUP_URL` = link nhóm chat TikTok (tuỳ chọn, nút "Nhóm Chat Tiktok")
6. Start command: `python bot.py`
7. Bấm **Start**, xem console — thấy dòng "Bot đang chạy, chờ tin nhắn..." là xong.

## 3. Dùng thử

- Mở Telegram, chat với bot → `/start`. Gõ `/` là hiện menu lệnh; `/help` xem
  danh sách lệnh + cách dùng
- Gửi `phucduynguyen497` hoặc `@phucduynguyen497` hoặc link
  `https://www.tiktok.com/@phucduynguyen497`
- Lệnh nhanh: `/check phucduynguyen497`
- Check LIVE/DIE nhiều acc cùng lúc: `/livedie user1 user2 user3` (tối đa 20 acc/lần;
  kết quả: ✅ LIVE / ❌ DIE / ❓ chưa chắc chắn nếu lỗi tạm thời)
- Check LIVE/DIE 1 acc + tự theo dõi luôn: `/checklive user` (LIVE → trả đủ thông tin
  kênh, DIE → báo DIE; acc được đưa vào danh sách theo dõi, đổi trạng thái là bot báo)
- Theo dõi acc, đổi trạng thái LIVE↔DIE là bot báo ngay (kèm thông tin kênh khi LIVE):
  `/watch user1 user2` · bỏ theo dõi: `/unwatch user1` · xem danh sách: `/watchlist`
  (bot check lại mỗi 30 phút, đổi bằng biến môi trường `WATCH_INTERVAL_MIN`;
  danh sách lưu ở `watchlist.json` cạnh bot.py — trên Render free tier file này
  mất khi redeploy/restart)

## Facebook LIVE/DIE (theo ID số) — mới từ v2.5

- Check nhiều ID cùng lúc: `/fblivedie 100064389392372 1000999999999999` (tối đa 20 ID/lần;
  kết quả: ✅ TỒN TẠI / ❌ KHÔNG TỒN TẠI (DIE) / ❓ chưa chắc chắn nếu lỗi tạm thời)
- Theo dõi ID, đổi trạng thái là bot báo ngay: `/fbwatch <id>` · bỏ theo dõi: `/fbunwatch <id>` ·
  xem danh sách: `/fbwatchlist` (check lại mỗi 30 phút, chung lịch với watchlist TikTok)
- Chấp nhận ID trần hoặc link `facebook.com/profile.php?id=...`,
  `facebook.com/people/.../ID`, `facebook.com/ID`.
- **Giới hạn (quan trọng):** chỉ check được bằng **ID số** — check bằng tên/username không làm
  được vì Facebook chặn tra cứu profile khi không đăng nhập (mọi request từ IP máy chủ
  đều bị đẩy về trang đăng nhập; cả Graph API cũng từ chối tra cứu theo username từ 2014).
  Lấy ID số: mở profile trên Facebook, xem link (dạng `profile.php?id=...` hoặc
  `people/.../ID`). Kỹ thuật check: Graph picture endpoint không cần token —
  ID tồn tại trả 200 + ảnh, ID không tồn tại trả 400 "nonexisting field".
- **"TỒN TẠI" chỉ nghĩa là ID còn tồn tại trên hệ thống** — tài khoản đang bị đình chỉ/khóa
  vẫn trả 200 (Facebook không gỡ ảnh khi khóa), nên check này không phân biệt được
  đang hoạt động hay đang bị khóa. Muốn biết acc bị khóa đã mở lại chưa thì phải
  đăng nhập Facebook rồi mở profile xem trực tiếp.

## Tuỳ biến

- Sửa công thức định giá trong hàm `estimate_price()` (mặc định chỉ là ước tính
  tham khảo).
- Đổi text/giao diện báo cáo trong hàm `build_report()`.
