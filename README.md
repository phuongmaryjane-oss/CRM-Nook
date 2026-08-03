# S Atelier CRM — Hướng dẫn setup

## ✅ Đã code xong
- **Phần 1 — Quản lý khách hàng**: bảng table, inline edit, thêm mới, drawer chi tiết
  - Hỗ trợ **2 trạng thái cùng lúc** (tình huống đặc biệt) với người phụ trách riêng cho từng bước
  - Tab **Ghi chú** riêng (text dài, không nhắc hẹn) tách biệt với **Note** (nhiều mục, có nhắc hẹn)
  - **Điểm khẩn cấp chăm sóc**: tự động tính theo số ngày chưa liên hệ, đóng băng vĩnh viễn khi khách
    chuyển vào bước "Trao đổi & cọc phí thiết kế", cơ chế snooze 1 ngày khi bấm "Đã liên hệ – chờ khách rep",
    tự sống lại nếu khách không phản hồi, gợi ý chuyển "Không phản hồi/Tạm ngưng" sau 5 lần im lặng
- **Phần 2 — Kanban**: 9 cột theo đúng quy trình + cột "Không phản hồi/Tạm ngưng", thẻ khách hàng
  hiện đồng thời ở nhiều cột nếu đang ở 2 trạng thái
- **Phần 5 — Dashboard báo cáo**: lọc theo khoảng ngày, 4 chỉ số tổng quan, bảng "Top khách cần chăm gấp"
- **Backend Apps Script** đầy đủ, gửi Telegram ở cả 3 tình huống: khách mới / đổi trạng thái / phân công (gộp 1 tin nếu trùng)

## ⏳ Chưa code — cần trao đổi thêm
- **Phần 3 — Nhân sự** (xem 1 người đang phụ trách những khách/bước nào)
- **Phần 4 — Calendar** (mốc hẹn đo đạc, cọc, nhắc hẹn + bộ lọc)
- **Phần 6 — Tài chính** (hợp đồng, cọc, công nợ — backend đã có hàm `saveFinance` nhưng chưa có giao diện)

## 🔧 Setup Google Sheet + Apps Script

1. Tạo 1 Google Sheet mới, tạo các tab đúng tên: `Customers`, `Notes`, `StatusHistory`, `Staff`, `Config`, `Finance`
   — cột theo đúng mô tả đầu file `backend/Code.gs` (đã cập nhật schema mới nhất, đọc kỹ comment đầu file).
   Lưu ý 2 cột đặc biệt trong `Customers`:
   - `Status`: có thể chứa nhiều bước, phân cách dấu phẩy
   - `AssignedTo`: lưu dạng JSON `{"Tên bước":"Tên nhân sự"}`
2. Vào **Extensions > Apps Script**, dán nội dung `backend/Code.gs`.
3. Sửa 3 dòng đầu:
   - `SHEET_ID`
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_GENERAL_CHAT_ID` — Chat ID group chung, nhận thông báo khách mới + đổi trạng thái
4. **Deploy > New deployment > Web app** — Execute as: Me, Access: Anyone with the link.
5. Copy URL `.../exec` → dán vào `js/config.js` ở `API_URL`.

## 🔧 Tạo bot & group Telegram
1. Chat **@BotFather** → `/newbot` → lấy Token.
2. Tạo 1 group chung, thêm bot vào, lấy Chat ID group qua **@userinfobot** hoặc `getUpdates` API.
3. Với từng nhân sự: lấy Chat ID cá nhân qua **@userinfobot**, điền vào tab `Staff` (cột Name, Department, TelegramChatID).

## 🚀 Deploy frontend
Đẩy toàn bộ thư mục lên GitHub Pages hoặc Vercel — file tĩnh, không cần build.

## Quy trình 9 bước đã áp dụng (`js/config.js`)
1. Tiếp nhận Lead, khảo sát nhu cầu, lên 2D — IC
2. Báo giá — IC
3. Trao đổi & cọc phí thiết kế — IC *(điểm khẩn cấp dừng tại đây)*
4. Thiết kế 3D — NV Thiết kế *(bắt buộc chọn người)*
5. Khảo sát, trình mẫu vật liệu — Kỹ thuật *(bắt buộc chọn người)*
6. Báo giá thi công & cọc 50% hợp đồng — IC
7. Gia công, lắp đặt tại xưởng — Kỹ thuật
8. Lắp đặt, bàn giao — Kỹ thuật
9. Quyết toán với khách hàng — IC

Muốn đổi quy trình: sửa mảng `STATUSES` trong `js/config.js` — mọi nơi khác (Kanban, Dashboard, urgency)
đều tự động đọc theo mảng này, không cần sửa code chỗ khác.
