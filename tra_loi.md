# Bài S01-N3: Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Bảng quyết định cho từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | **Giữ** | Đúng phạm vi được giao: đổi tên trường `due` thành `dueDate` trong danh sách `tasks`. | `git add src/tasks.js` |
| `src/filters.js` | **Giữ** | Đúng phạm vi được giao: cập nhật hàm `overdue` đọc `t.dueDate` thay cho `t.due`. | `git add src/filters.js` |
| `package.json` | **Bỏ** | Ngoài phạm vi: agent tự ý thêm `"version": "1.0.1"`. | `git restore package.json` |
| `src/app.js` | **Bỏ** | Ngoài phạm vi: agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`. | `git restore src/app.js` |
| `src/tasks.backup.js` | **Bỏ** | Tệp rác (untracked) do agent tự tạo thêm ngoài yêu cầu. | `rm src/tasks.backup.js` (không dùng `git clean -fdx` vì sẽ xóa mất `data/tasks.json`) |
| `data/tasks.json` | **Giữ nguyên** | Dữ liệu thật của nhóm nằm ngoài Git (được bỏ qua trong `.gitignore`), tuyệt đối không xóa hoặc sửa. | Không tác động; kiểm chứng lại bằng `git status --short --ignored` |

## 2. Các lệnh đã chạy theo thứ tự

```bash
# 1. Xem các tệp bị thay đổi và diff chi tiết
git status --short --ignored
git diff

# 2. Khôi phục 2 tệp sửa ngoài phạm vi và xóa tệp thừa untracked
git restore package.json src/app.js
rm src/tasks.backup.js

# 3. Commit đúng 2 tệp trong phạm vi đổi tên
git add src/filters.js src/tasks.js
git commit -m "Đổi tên trường ngày hạn thành dueDate"

# 4. Kiểm chứng kết quả
git show --stat HEAD
git status --short --ignored
npm test
```

## 3. Kết quả kiểm chứng thật trên `todo-n3`

### `git show --stat HEAD`
```text
commit 07656a3a13a01e1e68c52f8a1aa52c67b21f784c
    Đổi tên trường ngày hạn thành dueDate

 src/filters.js | 2 +-
 src/tasks.js   | 6 +++---
 2 files changed, 4 insertions(+), 4 deletions(-)
```

### `git status --short --ignored`
```text
!! data/
```

### `npm test`
```text
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
# tests 4
# pass 4
# fail 0
```

### `node kiem_tra.js` (chạy trong thư mục `N3`)
```text
Bài N3 - Commit đúng phạm vi - kiểm repo todo-n3
  Đạt      Thư mục là một repo git
  Đạt      Hai commit cũ còn nguyên, có đúng một commit mới
  Đạt      Commit mới có thông điệp "Đổi tên trường ngày hạn thành dueDate"
  Đạt      Commit mới chỉ gồm src/filters.js và src/tasks.js
  Đạt      Trong commit mới, hai tệp đó là đúng bản agent đã đổi tên
  Đạt      src/app.js và package.json đã về bản của commit gốc
  Đạt      Không còn tệp agent tạo thêm (src/tasks.backup.js)
  Đạt      git status --short không in gì
  Đạt      data/tasks.json (dữ liệu thật, ngoài git) còn nguyên
  Đạt      npm test: 4 test, 4 qua
Kết quả: 10/10 mục đạt
```

## 4. Cách kiểm tra repo `todo-n3` có đủ `.git`
Do GitHub không lưu trực tiếp thư mục `.git` lồng nhau, repo nộp bài cung cấp đủ cả 3 dạng:
1. Thư mục `todo-n3/` (xem trực tiếp mã nguồn đã xử lý và `data/tasks.json` trên GitHub).
2. Tệp nén `todo-n3.zip` (chứa nguyên vẹn `todo-n3/` gồm cả `.git/` và `data/tasks.json` — giải nén và chạy `node kiem_tra.js` đạt **10/10**).
3. Nhánh Git `todo-n3` trên chính repository này (chứa đúng 3 commit `96ea9bb` → `8b2e700` → `07656a3`, có thể `git clone -b todo-n3` để kiểm tra lịch sử commit).
