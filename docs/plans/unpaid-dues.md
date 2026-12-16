# Kế hoạch thêm lệnh nhắc nộp quỹ

Theo `docs/specs/unpaid-dues.md` ở commit `1bb4e13`. Chạy mọi lệnh tại `group-fund` với Node 22. Dùng CommonJS (`require`, `module.exports`), không cài thêm gói npm, không sửa `data/` kể cả khi thử. Dùng `node:test` và `node:assert/strict` cho các kiểm thử mới. Chỉ sang task tiếp theo sau khi `npm test` qua hết và Nam đã duyệt thay đổi.

### Task 1: Tính số còn thiếu của từng thành viên

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` từ `src/ledger.js` và `samePerson` từ `src/people.js`.
- Produces: `duesSummary(entries, members, month) -> { hasPayments, missing }`. Mỗi phần tử của `missing` gồm `name` và `amount` còn thiếu.

- [ ] Lọc theo tháng đã được `parseMonth` đọc, rồi chỉ giữ khoản dương. Đặt `hasPayments` theo việc có ít nhất một khoản như vậy trong tháng. Nếu không có, trả danh sách rỗng.
- [ ] Duyệt thành viên có `active: true` theo thứ tự gốc. Cộng mọi khoản khớp tên qua `samePerson`. Lấy `MONTHLY_DUES` trừ tổng đó và chỉ giữ số thiếu dương cùng tên trong danh sách thành viên.
- [ ] Kiểm thử với `loadEntries()`, `loadMembers()` và `parseMonth`. Tháng 11/2026 phải có khoản nộp và chỉ còn Nam thiếu 100000, Hà thiếu 50000 theo thứ tự đó. Tháng 10 và 12 đều trả danh sách rỗng, nhưng `hasPayments` lần lượt là true và false.

Run: `npm test`
Expected (mã thoát 0): qua hết các kiểm thử, không có kiểm thử thất bại

- [ ] Dừng để Nam đọc diff và commit. Agent không tự commit.

### Task 2: Định dạng báo cáo cho tháng hợp lệ

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `duesSummary` từ task 1, `monthLabel` từ `src/month.js`, `vnd` từ `src/format.js` và `MONTHLY_DUES`.
- Produces: `unpaidLines(entries, members, month) -> string[]` trong `src/dues.js`.

- [ ] Gọi `duesSummary`. Nếu không có khoản nộp, trả một dòng như tiêu chí 10. Nếu đã có khoản nộp và danh sách rỗng, trả một dòng như tiêu chí 9.
- [ ] Với danh sách có người thiếu, tạo dòng đầu từ `monthLabel(month)`, số người và `vnd(MONTHLY_DUES)`. Thêm một dòng mỗi người theo tiêu chí 1, dùng `vnd(amount)` cho số còn thiếu.
- [ ] Dùng `deepStrictEqual` so cả mảng dòng của tháng 11, 10 và 12 năm 2026 với tiêu chí 1, 9 và 10, kể cả dấu câu và thứ tự.

Run: `npm test`
Expected (mã thoát 0): qua hết các kiểm thử, không có kiểm thử thất bại

- [ ] Dừng để Nam đọc diff và commit. Agent không tự commit.

### Task 3: Nối lệnh unpaid và kiểm tra đối số tháng

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth`, `loadEntries`, `loadMembers` và `unpaidLines(entries, members, month)` từ task 2.
- Produces: `node src/app.js unpaid <YYYY-MM>` với kết quả trên stdout hoặc lỗi trên stderr và mã thoát tương ứng.

- [ ] Thêm nhánh `unpaid` trong `main`. Kiểm tra thiếu đối số trước, sau đó dùng `parseMonth`. Với mỗi lỗi, gọi `console.error` theo tiêu chí 11–13 và trả 1 ngay.
- [ ] Khi tháng hợp lệ, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log` rồi trả 0. Giữ cách đặt `process.exitCode` và nhánh `total`. Không tính quỹ trong `src/app.js`.
- [ ] Kiểm tra ba lỗi độc lập.

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js unpaid 2026-1`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-1 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `npm test`
Expected (mã thoát 0): qua hết các kiểm thử, không có kiểm thử thất bại

- [ ] Dừng để Nam đọc diff và commit. Agent không tự commit.

### Task 4: Kiểm thử báo cáo qua dòng lệnh trên sổ thật

**Files:**
- Create: `test/unpaid-cli.test.js`

**Interfaces:**
- Consumes: lệnh `unpaid` từ task 3 và lệnh `total` hiện có.
- Produces: kiểm thử tự động so stdout, stderr và mã thoát của tiến trình Node.

- [ ] Dùng `spawnSync` từ `node:child_process` với `process.execPath`, đường dẫn `src/app.js` và từng đối số riêng, đọc UTF-8. So từng dòng theo đúng thứ tự, chỉ chuẩn hóa xuống dòng. Kiểm tra kênh còn lại trống và mã thoát khớp spec cho cả lệnh hợp lệ, ba lỗi ở task 3 và lệnh total.
- [ ] Đối chiếu báo cáo tháng 11 với cả tám tiêu chí đầu, sau đó kiểm tra tháng đã đủ và tháng chưa ghi nhận khoản nộp.

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

- [ ] Kiểm tra lệnh cũ, bộ test và trạng thái sổ sau khi chạy.

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `npm test`
Expected (mã thoát 0): qua hết các kiểm thử, không có kiểm thử thất bại

Run: `git diff --exit-code -- data/`
Expected (mã thoát 0): không in dòng nào

Run: `git status --short -- data/`
Expected (mã thoát 0): không in dòng nào

- [ ] Dừng để Nam đọc diff và commit. Agent không tự commit.
