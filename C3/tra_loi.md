# Kết quả bước 1

## So sánh báo cáo chung

Trước khi sửa, lệnh `node src/app.js 2026-12-11 | diff ban_luu.txt -` báo khác ở dòng 11:

```diff
11c11
< Sắp đến hạn (thứ Bảy – thứ Hai):
---
> Sắp đến hạn (thứ Bảy - thứ Hai):
```

Sau khi sửa, chạy lại lệnh trên không in gì; báo cáo chung giống `ban_luu.txt`.

## Dòng đã sửa

Trong `todo-c3/src/report.js`, sửa dòng `SOON_TITLE` để dùng dấu gạch ngang dài `–` như bản lưu:

```js
const SOON_TITLE = 'Sắp đến hạn (thứ Bảy – thứ Hai):';
```

Giữ nguyên dòng `line` và tiêu đề dùng chung cho báo cáo tuần và báo cáo riêng.

## Báo cáo riêng của Bình

Với lệnh `node src/app.js 2026-12-11 Bình`, báo cáo có `Quá hạn: 0` và việc `Chuẩn bị demo · Bình · 14/12`, cùng tiêu đề Sắp đến hạn đúng như trước khi sửa.
