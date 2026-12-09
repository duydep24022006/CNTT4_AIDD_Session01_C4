# Trả lời bài C4 – Quay lui mà giữ dòng của mình

## 1. Dựng repo luyện tập

```bash
cd C4/starter
node tao_repo.js
```

Kết quả:
```
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 2. Kiểm tra các tệp đã thay đổi

```bash
cd ../todo-c4
git status --short
```

Kết quả:
```
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Xem chi tiết thay đổi bằng `git diff`:
- `src/app.js`: chỉ thêm đúng 1 dòng của Nam (`console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));`).
- `src/tasks.js`: agent đổi tên trường `due` thành `dueDate` (gây lỗi test).
- `test/filters.test.js`: agent sửa assertion của test đầu tiên từ `'T1'` thành `''`.

## 3. Quay lui phần agent sửa và giữ lại dòng của Nam

Không dùng `git restore .` vì sẽ mất dòng của Nam trong `src/app.js`. Chỉ khôi phục 2 tệp do agent sửa:

```bash
git restore src/tasks.js test/filters.test.js
git status --short
```

Kết quả:
```
 M src/app.js
```

## 4. Commit dòng của Nam

```bash
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

Kết quả:
```
[main e6fcf77] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

## 5. Kiểm tra kết quả

- `git log --oneline`:
```
e6fcf77 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

- `git status --short`:
  *(không in gì — working tree clean)*

- `npm test`:
```
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
```
