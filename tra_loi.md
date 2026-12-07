# Trả lời bài tập S01-N1: Sắp xếp việc theo hạn, đọc kế hoạch trước

## 1. Bước nào phải chọn `No, keep planning` và vì sao?

### Bước 1: "Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi."
Phải chọn **No, keep planning** vì hai lý do:
- **Làm thay đổi danh sách gốc (in-place mutation):** Phương thức `Array.prototype.sort()` sắp xếp trực tiếp trên mảng gốc. Nếu gọi `sort` trực tiếp trên `list`, thứ tự của mảng `tasks` gốc sẽ bị đổi, vi phạm yêu cầu *"Danh sách gốc phải giữ nguyên cho màn hình lịch sử"*. Phải sao chép sang mảng mới (ví dụ `[...list]`) trước khi sắp xếp.
- **So sánh `due` trực tiếp bằng chuỗi sẽ sai hoặc lỗi khi gặp `due: null`:** Nếu dùng `a.due.localeCompare(b.due)` sẽ ném lỗi `TypeError` khi `due` là `null`. Nếu so sánh `<` / `>` trực tiếp với `null` thì `null` không được đặt sau mọi việc có hạn theo đúng yêu cầu.

### Bước 2: "Đưa các việc đã xong xuống cuối."
Cần làm rõ thêm ở bước lập kế hoạch (**No, keep planning** trước khi chấp nhận):
- Mô tả này quá chung chung, chưa nêu rõ là **bên trong nhóm việc đã xong** cũng phải sắp xếp theo hạn tăng dần (hạn sớm trước, `due: null` sau cùng) và giữ nguyên thứ tự gốc khi cùng hạn.

---

## 2. Những trường hợp kế hoạch chưa nói tới

1. **Việc chưa có hạn (`due: null`):** Kế hoạch không đề cập cách xử lý giá trị `null` — cả ở nhóm chưa xong (phải đứng sau mọi việc chưa xong có hạn) lẫn nhóm đã xong (phải đứng sau mọi việc đã xong có hạn).
2. **Các việc có cùng hạn (hoặc cùng `due: null`):** Kế hoạch chưa nêu yêu cầu giữ nguyên thứ tự ban đầu giữa các việc cùng hạn (tính ổn định của phép sắp xếp).
3. **Thứ tự bên trong nhóm việc đã xong:** Chưa xác định rõ nhóm đã xong vẫn phải được sắp xếp theo hạn từ sớm đến muộn, sau đó mới tới việc đã xong chưa có hạn.
4. **Tính bất biến của dữ liệu đầu vào:** Chưa nêu việc phải trả về một mảng mới (`result !== list`) và giữ nguyên toàn bộ phần tử cũng như thứ tự của danh sách gốc (kể cả khi đầu vào là mảng rỗng `[]`).
5. **Phạm vi kiểm thử ở bước 3 (`npm test`):** Nếu bộ test hiện tại chưa có các ca thử cho `due: null`, cùng hạn, việc đã xong và tính bất biến của mảng gốc, thì chỉ chạy `npm test` sẽ không phát hiện được các lỗi trên.
