# Lệnh in người chưa nộp đủ quỹ tháng

## User story

Là người giữ quỹ nhóm, mình muốn xem trên màn hình danh sách người chưa nộp đủ quỹ tháng và số tiền mỗi người còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận

Chạy tại `group-fund` với `data/ledger.json` và `data/members.json` hiện có. Lệnh `node src/app.js unpaid <YYYY-MM>` chỉ đọc dữ liệu. Dùng `parseMonth` như lệnh `total`. Mỗi cụm kết quả trong dấu nháy ngược là một dòng, theo đúng thứ tự. Các tiêu chí 1–8 kiểm tra từng quy tắc trên cùng báo cáo tháng 11.

1. Lệnh riêng in số người thiếu và tên gốc theo thứ tự trong data/members.json, dùng monthLabel và vnd — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Nam chưa nộp nên thiếu toàn bộ MONTHLY_DUES (100.000 đ) — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
3. Hà đã nộp 50.000 đ nên vẫn phải hiện số còn thiếu — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
4. Cộng dồn hai lần nộp 50.000 đ trong tháng của Bình — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
5. Dùng samePerson để nhận ra “bình ” và “Bình” là một người — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
6. Linh nộp dư nên không có tên trong danh sách — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
7. Khoản chi 120.000 đ của Linh không làm giảm số đã nộp — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
8. Chỉ xét active: true lúc chạy nên bỏ qua An — `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
9. Mọi người đang trong nhóm đều nộp đủ — `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
10. Tháng chưa có khoản nộp dương, chỉ in thông báo — `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
11. Thiếu tháng, in lỗi ra stderr — `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
12. Tháng sai dạng, in lỗi ra stderr — `node src/app.js unpaid 2026-1` → `Tháng không hợp lệ: 2026-1 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
13. Tháng ngoài khoảng 01–12, in lỗi ra stderr — `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
14. Giữ nguyên báo cáo thu chi và bảo đảm toàn bộ kiểm thử đều qua — `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0. `npm test` → qua hết các kiểm thử, không có kiểm thử thất bại → mã thoát 0.
15. Sau các lệnh trên, dữ liệu trong data/ không đổi — `git diff --exit-code -- data/` → không in dòng nào → mã thoát 0.
16. Không thêm, sửa hoặc xóa tệp trong data/ kể cả thay đổi đã stage — `git status --short -- data/` → không in dòng nào → mã thoát 0.

## Ngoài phạm vi

- Tự gửi tin nhắn nhắc nộp quỹ.
- Ghi hoặc sửa sổ quỹ và các tệp trong `data/`.
- Chuyển tiền nộp dư sang tháng sau.
- Tính theo ngày vào hoặc rời nhóm.
- Xây dựng giao diện web.
