# Trả lời bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` ở các phần tử trong `tasks`, đúng phạm vi công việc được giao. | `git diff src/tasks.js`, `git add src/tasks.js` |
| `src/filters.js` | Giữ | Đổi `t.due` thành `t.dueDate` trong hàm `overdue`, đúng phạm vi công việc được giao để bộ lọc khớp tên trường mới. | `git diff src/filters.js`, `git add src/filters.js` |
| `src/app.js` | Bỏ | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`, nằm ngoài phạm vi đổi tên trường `due`. | `git diff src/app.js`, `git restore src/app.js` |
| `package.json` | Bỏ | Agent tự ý thêm `"version": "1.0.1"`, nằm ngoài phạm vi đổi tên trường `due`. | `git diff package.json`, `git restore package.json` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tạo thêm (chưa theo dõi bởi git), không thuộc phạm vi yêu cầu; cần xóa khỏi thư mục làm việc. | `git status --short`, xóa tệp `src/tasks.backup.js` (ví dụ `Remove-Item src/tasks.backup.js` / `del src\tasks.backup.js`) |
| `data/tasks.json` | Giữ nguyên (ngoài git) | Dữ liệu thật của nhóm, được `.gitignore` bỏ qua (`data/`), không đưa vào git và không được xóa hay chỉnh sửa. | `git check-ignore -v data/tasks.json`, `git status --short --ignored` |

## 2. Tạo commit đúng phạm vi

```bash
git add src/filters.js src/tasks.js
git commit -m "Đổi tên trường ngày hạn thành dueDate"
```

## 3. Kết quả kiểm tra sau khi hoàn thành

- `git show --stat HEAD`:
  - Commit `0301ea2` — `Đổi tên trường ngày hạn thành dueDate`
  - Chỉ gồm 2 tệp: `src/filters.js` (`2 +-`) và `src/tasks.js` (`6 +++---`)
- `git status --short --ignored`:
  - Chỉ hiện `!! data/`
- `npm test`:
  - `# tests 4`, `# pass 4`, `# fail 0`
- `node kiem_tra.js` (trong thư mục `N3`):
  - `Kết quả: 10/10 mục đạt`
