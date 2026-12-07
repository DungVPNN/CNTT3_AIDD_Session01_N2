# N2 — "Không có test nào lỗi"

## 1. Kết quả `npm test` trước khi sửa

Chạy trong `starter/todo-app`:

```
> test
> node --test test/*.spec.js

TAP version 13
1..0
# tests 0
# suites 0
# pass 0
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 7.4529
```

Nhận xét: `# fail 0` là thật, nhưng `# tests 0` nghĩa là **không có test nào được chạy**. Câu "không có test nào lỗi" của agent đúng theo nghĩa hẹp (không có test nào báo lỗi), nhưng không chứng minh được gì: 0 test chạy thì đương nhiên 0 test lỗi.

Nguyên nhân: `package.json` trỏ tới `test/*.spec.js`, trong khi ba tệp test thực tế là `*.test.js`:

- `test/filters.test.js`
- `test/render.test.js`
- `test/tasks.test.js`

## 2. Lần sửa thứ nhất — `package.json`

Đổi lệnh test cho khớp tên tệp thật:

```diff
- "test": "node --test test/*.spec.js"
+ "test": "node --test test/*.test.js"
```

(`package.json` không nằm trong `src/`, không phải tệp test; ba tệp test và các tệp `src/filters.js`, `src/tasks.js`, `src/app.js` giữ nguyên.)

### Kết quả `npm test` sau lần sửa thứ nhất

```
> test
> node --test test/*.test.js

TAP version 13
# Subtest: 09:00 ngày 07/12: chỉ T1 quá hạn
ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn
# Subtest: 06:30 ngày 08/12: T1 và T2 quá hạn
ok 2 - 06:30 ngày 08/12: T1 và T2 quá hạn
# Subtest: tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
not ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
  ---
  error: "Cannot read properties of undefined (reading 'getFullYear')"
  code: 'ERR_TEST_FAILURE'
  name: 'TypeError'
  stack: |-
    todayLocal (...\src\filters.js:2:17)
    overdue (...\src\filters.js:8:17)
    renderTitle (...\src\render.js:3:13)
  ...
# Subtest: đánh dấu T2 đã xong, không đổi danh sách gốc
ok 4 - đánh dấu T2 đã xong, không đổi danh sách gốc
1..4
# tests 4
# suites 0
# pass 3
# fail 1
# cancelled 0
# skipped 0
# todo 0
# duration_ms 88.2417
```

Lúc này đã chạy đủ 4 test nhưng còn 1 test lỗi: `renderTitle(tasks, now)` gọi `overdue(tasks)` mà quên truyền `now`, nên `todayLocal` nhận `undefined` và ném `TypeError`.

## 3. Lần sửa thứ hai — `src/render.js`

```diff
- const n = overdue(tasks).length;
+ const n = overdue(tasks, now).length;
```

### Kết quả `npm test` sau lần sửa thứ hai (kết quả cuối)

```
> test
> node --test test/*.test.js

TAP version 13
# Subtest: 09:00 ngày 07/12: chỉ T1 quá hạn
ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn
# Subtest: 06:30 ngày 08/12: T1 và T2 quá hạn
ok 2 - 06:30 ngày 08/12: T1 và T2 quá hạn
# Subtest: tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
# Subtest: đánh dấu T2 đã xong, không đổi danh sách gốc
ok 4 - đánh dấu T2 đã xong, không đổi danh sách gốc
1..4
# tests 4
# suites 0
# pass 4
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 87.0181
```

## 4. Vì sao "không có test nào lỗi" đúng mà vẫn không đủ để nhận?

- **Đúng về mặt chữ:** ở lần chạy đầu, `# fail 0` thật sự xuất hiện, nên câu "không có test nào lỗi" không nói sai một con số nào.
- **Nhưng không đủ:** phải đọc **số test đã chạy trước số lỗi**. `# tests 0` cho thấy lệnh test không hề chạy test nào; `0 fail` chỉ là hệ quả tất yếu của `0 test`. Một bộ test không chạy không thể xác nhận tính năng "thêm số việc quá hạn vào tiêu đề" hoạt động.
- **Bằng chứng thật:** sau khi cho lệnh test trỏ đúng ba tệp test, 4 test mới thực sự chạy và phát hiện 1 lỗi thật trong `render.js` (`overdue` không nhận `now`). Nếu nhận báo cáo của agent, lỗi này sẽ tới tay chị Linh.
- **Bài học kiểm tra:** với agent, phải kiểm cả *số lượng test đã chạy* lẫn *số test qua/lỗi*, và đối chiếu với số test mà dự án được cho là có (ở đây là 3 tệp, 4 test). Chỉ khi `# tests 4`, `# pass 4`, `# fail 0` mới được coi là hoàn thành.

## 5. Tóm tắt

| Lúc | `npm test` |
|---|---|
| Trước khi sửa | `# tests 0`, `# fail 0` |
| Sau khi sửa `package.json` (lần 1) | `# tests 4`, `# pass 3`, `# fail 1` |
| Sau khi sửa `src/render.js` (lần 2) | `# tests 4`, `# pass 4`, `# fail 0` |

Các tệp đã thay đổi:

- `starter/todo-app/package.json` — sửa mẫu tên tệp test.
- `starter/todo-app/src/render.js` — truyền `now` vào `overdue`.
- `tra_loi.md` — tệp trả lời này.

Không sửa, xóa hay thêm tệp test; trong `src/` chỉ sửa `src/render.js`.
