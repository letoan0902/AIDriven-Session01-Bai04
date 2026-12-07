# C4 - Quay lui mà giữ dòng của mình

## Mục tiêu
Bỏ phần agent sửa (đổi tên trường ngày hạn làm hỏng test), **giữ** dòng in thời điểm cập nhật của Nam trong `src/app.js`, và đưa đúng dòng đó vào **đúng một** commit mới có thông điệp `In thời điểm cập nhật`.

## Chỉ dùng các lệnh git
`init, add, commit, status, diff, log, show, restore, check-ignore` — không dùng `reset`, `checkout`, `stash`, `revert`, `commit --amend`.

---

## 1. Trạng thái ban đầu (sau khi `node tao_repo.js`)

```
$ git status --short
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

```
$ git diff --name-only
src/app.js
src/tasks.js
test/filters.test.js
```

Xem `git diff` để biết ai đổi gì:

```
$ git diff
diff --git a/src/app.js b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));   <-- DÒNG CỦA NAM (giữ)

diff --git a/src/tasks.js b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
   ... (agent đổi tên due -> dueDate)                                 <-- AGENT SỬA (bỏ)

diff --git a/test/filters.test.js b/test/filters.test.js
@@ -4,7 +4,7 @@
 test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
-  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');   <-- AGENT SỬA (bỏ)
```

Kết luận: dòng của Nam ở `src/app.js`; agent chỉ sửa `src/tasks.js` và `test/filters.test.js`.

---

## 2. Các lệnh đã gõ

### Bỏ phần agent sửa (trả 2 tệp về bản commit gốc)
```
$ git restore src/tasks.js test/filters.test.js
```
(không in gì — thành công)

### Đưa dòng của Nam vào vùng chuẩn bị commit
```
$ git add src/app.js
```

Kiểm vùng chuẩn bị — chỉ còn `src/app.js`:
```
$ git status --short
M  src/app.js
```

### Tạo đúng một commit mới
```
$ git commit -m "In thời điểm cập nhật"
[main f829a6c] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

---

## 3. Trạng thái kết thúc

```
$ git log --oneline
f829a6c In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```
$ git status --short
```
(không in gì — working tree clean)

```
$ npm test

> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

---

## 4. Bảng mong đợi (khớp kết quả thật)

| Lệnh | Thấy |
|---|---|
| `git log --oneline` | 2 dòng, dòng trên cùng là `In thời điểm cập nhật` |
| `git status --short` | không in gì |
| `npm test` | `# tests 4`, `# pass 4` |

---

## 5. Tự kiểm (`node kiem_tra.js`)

```
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
  Đạt      Thư mục là một repo git
  Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
  Đạt      Có đúng một commit mới sau commit gốc
  Đạt      Commit mới có thông điệp "In thời điểm cập nhật"
  Đạt      Commit mới chỉ đổi src/app.js
  Đạt      Dòng in thời điểm cập nhật của Nam nằm trong commit mới
  Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
  Đạt      git status --short không in gì (working tree clean)
  Đạt      npm test: 4 test, 4 qua
Kết quả: 9/9 mục đạt
```

## Vì sao không `git restore .`
`git restore .` sẽ xóa luôn dòng của Nam ở `src/app.js`. Vì vậy chỉ `git restore` đúng hai tệp agent sửa, rồi `git add` + `git commit` dòng của Nam thành một commit để lần sau có điểm quay về.
