# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động của nhóm (Hà làm app, chị Linh dùng khi họp sáng thứ Hai), mình muốn gõ một phần tên việc và bật các bộ lọc theo người phụ trách, trạng thái xong, khoảng hạn, để thấy ngay đúng những việc mình cần mà không phải cuộn cả danh sách.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự danh sách hiện nay (hoặc mã lỗi). Lệnh chạy trong Git Bash.
1. Tìm theo một phần tên: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
2. Không phân biệt chữ hoa, chữ thường: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` → HTTP 200, việc #1, #5.
3. Không phân biệt dấu tiếng Việt: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
4. Chữ đ gõ thành d: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc #4.
5. Khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=%20%20đăng%20%20%20nhập%20%20"` → HTTP 200, việc #1, #5.
6. Ô tìm rỗng (app gửi khi người dùng xóa ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6 như `GET /tasks`.
7. Ô tìm chỉ có khoảng trắng thừa: `node scripts/try-request.js GET "/tasks?q=%20%20%20"` → HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6 như `GET /tasks`.
8. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]`.
9. Chỉ tìm trong tên việc (không tìm theo tên người phụ trách): `node scripts/try-request.js GET "/tasks?q=Bình"` → HTTP 200, `[]`.
10. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5 (các việc của Hà).
11. Kết hợp hai bộ lọc: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"` → HTTP 200, việc #5.
12. Kết hợp ô tìm và hai bộ lọc: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"` → HTTP 200, việc #3.
13. Kết hợp lọc người phụ trách và khoảng hạn (họp sáng thứ Hai): `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3.
14. Khoảng hạn, tính cả hai đầu, bỏ việc chưa đặt hạn (`due_date: null`): `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5 (bỏ việc #4 vì chưa đặt hạn).
15. Chỉ một đầu khoảng hạn (`due_to`), bỏ việc chưa đặt hạn: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, việc #1, #2, #3, #5, #6 (bỏ việc #4 vì chưa đặt hạn).
16. Chỉ một đầu khoảng hạn (`due_from`), bỏ việc chưa đặt hạn: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, việc #3, #6 (bỏ việc #4 vì chưa đặt hạn).
17. Thành viên không có trong nhóm: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]`.
18. Số thành viên sai dạng: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã `INVALID_QUERY`.
19. Ngày không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã `INVALID_QUERY`.
20. Khoảng hạn ngược: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, mã `INVALID_QUERY`.
21. Tham số lọc rỗng (khác ô tìm, áp dụng cho `assignee_id`, `done`, `due_from`, `due_to`): `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã `INVALID_QUERY`.
22. Tham số lạ (gõ nhầm tên, không hỗ trợ ngoài `q`, `done`, `assignee_id`, `due_from`, `due_to`): `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã `INVALID_QUERY`.
23. Không ảnh hưởng phần cũ và giữ nguyên dạng phản hồi: `node scripts/try-request.js GET /tasks` → HTTP 200, đủ 6 việc (#1, #2, #3, #4, #5, #6); `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã `INVALID_QUERY`; `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Sắp xếp và chia trang danh sách (chị Linh: lần này chưa cần; thứ tự giữ nguyên như danh sách hiện nay).
- Tìm theo tên người phụ trách hay trong trường khác ngoài tên việc (chị Linh: ô tìm chỉ tìm trong tên việc, tìm theo tên người phụ trách để lần sau).
- Tìm gần đúng khi gõ sai chính tả, xếp kết quả theo mức khớp.
- Endpoint mới hay đổi dạng phản hồi: vẫn là mảng việc đủ các trường như `GET /tasks` hiện nay (Hà: app đang đọc đúng dạng đó).
- Giao diện ô tìm, nút lọc trên app (việc của Hà).

## Cách tìm và lọc đã chốt
- Hỗ trợ 5 tham số trên `GET /tasks`: `q`, `done`, `assignee_id`, `due_from`, `due_to` (tên tham số nhóm đặt và ghi vào `docs/api.md`: lời Hà; cách thêm tham số vào `GET /tasks`: đề xuất của agent, Nam đồng ý).
- Ô tìm chỉ tìm trong tên việc (lời chị Linh, lời Hà), khớp khi tên việc chứa chuỗi gõ vào sau khi cả hai bên đổi về chữ thường, bỏ dấu tiếng Việt, bỏ khoảng trắng thừa ở đầu/cuối và gộp nhiều dấu cách liên tiếp ở giữa (lời Hà), đồng thời đổi chữ `đ` thành `d` (đề xuất của agent, Nam đồng ý).
- Nhiều bộ lọc cùng bật thì việc phải thỏa hết (lời Hà). Lọc theo khoảng hạn `due_from`–`due_to` tính cả hai đầu (lời Hà) và bỏ việc chưa đặt hạn (`due_date: null`) (lời chị Linh).
- Ô tìm rỗng (hoặc chỉ có khoảng trắng sau khi chuẩn hóa) là không tìm, trả cả danh sách như chưa tìm (lời Hà); tham số lọc khác mà rỗng (`assignee_id=`, `done=`, `due_from=`, `due_to=`) trả HTTP 400, mã `INVALID_QUERY` (Nam quyết, theo cách `done` đang chạy).
- Tham số lạ / không hỗ trợ trả HTTP 400, mã `INVALID_QUERY` (lời Hà).
- `assignee_id` không có trong nhóm trả `[]`, không báo lỗi (đề xuất của agent, Nam đồng ý).
- `due_from` sau `due_to` là lỗi 400 `INVALID_QUERY` (đề xuất của agent, Nam đồng ý).

## Ràng buộc (từ AGENTS.md)
Tên tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn `INVALID_QUERY`, không thêm mã mới; dùng hàm có sẵn trong `src/utils/` (`parseId`, `parseFlag`, `isValidDate`, `cleanTitle`); cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm; `npm run check` sạch trước khi báo xong.

## Các cách đã cân nhắc
- Chọn: thêm tham số vào `GET /tasks`. App đang gọi đúng đường này, bộ lọc `done` cũng đã ở đây.
- Bỏ: endpoint mới `GET /tasks/search`. Hai chỗ cùng lọc `done`, app phải đổi đường gọi.
- Bỏ: app tải cả danh sách rồi tự lọc. Không bỏ dấu, không báo lỗi tham số giống nhau ở mọi nơi; danh sách dài dần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/utils/`; câu báo lỗi đi kèm mã `INVALID_QUERY`.
