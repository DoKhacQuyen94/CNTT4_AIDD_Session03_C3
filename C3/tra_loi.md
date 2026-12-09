# Bài C3 - So với bản lưu trước khi commit bước 1

## 1. Kết quả lệnh so trước khi sửa

Chạy lệnh trong `todo-c3`:

```bash
node src/app.js 2026-12-11 | diff ban_luu.txt -
```

Kết quả:

```diff
11c11
< Sắp đến hạn (thứ Bảy – thứ Hai):
---
> Sắp đến hạn (thứ Bảy - thứ Hai):
```

Dòng 11 bị đổi dấu gạch ngang dài `–` (en-dash) thành dấu gạch nối ngắn `-` (hyphen).

## 2. Dòng đã sửa

Trong `todo-c3/src/report.js` (dòng 24), sửa hằng `SOON_TITLE` về đúng dấu gạch ngang dài `–`, vẫn giữ nguyên phần dùng chung (`line` và `SOON_TITLE`) cho cả báo cáo chung và báo cáo riêng:

- Trước khi sửa:
  ```js
  const SOON_TITLE = 'Sắp đến hạn (thứ Bảy - thứ Hai):';
  ```
- Sau khi sửa:
  ```js
  const SOON_TITLE = 'Sắp đến hạn (thứ Bảy – thứ Hai):';
  ```

## 3. Kết quả lệnh so sau khi sửa

Chạy lại lệnh:

```bash
node src/app.js 2026-12-11 | diff ban_luu.txt -
```

Kết quả: không in gì (báo cáo chung khớp từng dòng với `ban_luu.txt`).

## 4. Kiểm tra thêm báo cáo riêng của Bình

Chạy lệnh:

```bash
node src/app.js 2026-12-11 Bình
```

Kết quả:

```text
Báo cáo tuần của Bình đến 11/12/2026
Quá hạn: 0
Sắp đến hạn (thứ Bảy – thứ Hai):
- Chuẩn bị demo · Bình · 14/12
```

Tiêu đề `Sắp đến hạn (thứ Bảy – thứ Hai):` và dòng việc khớp đúng như trước khi giao bước 1.

## 5. Log kiểm chứng lịch sử Git và tự kiểm

### `git log --oneline` (trong `todo-c3`)

```text
340dfa7 Bước 1: gom dòng việc và tiêu đề Sắp đến hạn dùng chung
73f5642 Báo cáo riêng: quá hạn và sắp đến hạn (4/4 test)
```

### `git show --stat HEAD` (trong `todo-c3`)

```text
commit 340dfa7597aae2281a3cdcfb4f41b9f12f801e76
Author: DoKhacQuyen94 <quyendk.b24dtcn380@stu.ptit.edu.vn>
Date:   Wed Dec 9 21:16:55 2026 +0700

    Bước 1: gom dòng việc và tiêu đề Sắp đến hạn dùng chung

 src/report.js | 10 ++++++----
 1 file changed, 6 insertions(+), 4 deletions(-)
```

### `git status --short` (trong `todo-c3`)

```text
(không in gì)
```

### `npm test` (trong `todo-c3`)

```text
# tests 4
# pass 4
# fail 0
```

### `node kiem_tra.js` (trong `C3`)

```text
Bài C3 - So với bản lưu trước khi commit bước 1 - kiểm repo todo-c3
  Đạt      Thư mục là một repo git
  Đạt      Commit gốc "Báo cáo riêng: quá hạn và sắp đến hạn (4/4 test)" còn ở đầu lịch sử, có đúng một commit mới
  Đạt      Commit mới có thông điệp bắt đầu bằng "Bước 1:"
  Đạt      Commit mới chỉ đổi src/report.js
  Đạt      Báo cáo chung ở commit mới giống bản lưu từng dòng
  Đạt      Báo cáo riêng của Bình và Nam ở commit mới giống trước khi giao việc
  Đạt      Phần dùng chung còn: dòng việc và tiêu đề "Sắp đến hạn" mỗi thứ chỉ viết một lần trong src/report.js
  Đạt      ban_luu.txt còn nguyên như lúc Nam lưu, không nằm trong commit
  Đạt      npm test: 4 test, 4 qua
  Đạt      git status --short không in gì
Kết quả: 10/10 mục đạt
```

