---
name: giao-viec
description: Soạn một prompt giao việc bằng text thuần (không link) cho một task sửa lỗi hoặc thêm tính năng, đủ chi tiết để một AI agent khác chỉ đọc prompt là làm được từ đầu đến cuối, rồi sau đó chỉ cần nhờ Claude review. Dùng khi người dùng nói "giao việc", "/giao-viec", "viết prompt giao việc", "soạn prompt cho agent khác làm task này".
---

# Giao việc

Đầu vào: một task (link Asana, mô tả, hoặc lỗi vừa xác minh trong cuộc trò chuyện). Đầu ra: **một prompt text thuần**, in trong một khối ```` ```text ```` để người dùng copy cho AI agent khác, và lưu nguyên văn vào file `giao-viec.md` ở gốc repo.

Sau khi agent làm xong, dùng skill `review-giao-viec` để review và giao sửa tiếp.

Agent nhận prompt **không có quyền đọc Asana, Slack, GitHub hay cuộc trò chuyện này**. Nó chỉ có repo và prompt. Mọi thứ cần biết phải nằm trong prompt.

## Bước đầu tiên: Claude tạo branch

Ngay khi bắt đầu skill, trước khi đọc code, Claude tạo branch mới trong repo sẽ làm task, theo mục "Tạo branch mới" của skill commit (`~/.claude/skills/commit/SKILL.md`): fetch, cập nhật master, rồi `git switch -c <tên branch>`.

- Tên branch: `fix/<tên-ngắn>` cho lỗi, `feature/<tên-ngắn>` cho tính năng, tiếng Anh, kebab-case (ví dụ `fix/std-taxonomy`).
- Repo có thay đổi chưa commit, hoặc master không cập nhật được: dừng lại, báo người dùng. Không tự stash, reset.
- Đang ở sẵn branch của chính task này (ví dụ chạy lại skill): dùng luôn, không tạo branch mới.
- Đọc code và ghi `file:dòng` trên branch vừa tạo, để prompt khớp với code agent sẽ sửa.
- Ghi tên branch vào mục "Bối cảnh" của prompt.

## Quy tắc

- **Không có link nào trong prompt** (Asana, Slack, forum, PR). Chép nội dung cần thiết từ đó thành text. Ngoại lệ: đường dẫn tới file skill ở mục "Skill dùng khi làm".
- **Thông tin phải đúng với code hiện tại.** Trước khi viết:
  - Đọc task Asana (mô tả + comment) nếu có link, kể cả task liên quan được nhắc tới.
  - Đọc code liên quan trên branch vừa tạo, ghi `file:dòng` thật.
  - Với lỗi: nếu trong cuộc trò chuyện chưa xác minh thì tái hiện nhanh (WP-CLI, script trong scratchpad) để chắc lỗi còn và đúng gốc lỗi. Dọn dữ liệu tạm sau khi chạy.
  - Chỗ nào chưa chắc thì ghi rõ "chưa kiểm tra" trong prompt, không đoán.
- **Chỉ ra hướng sửa cụ thể**: sửa file nào, hàm nào, đổi gì, kèm đoạn code mẫu ngắn nếu giúp agent làm đúng. Chọn cách gọn nhất mà đúng (người review thường cắt PR về mức tối thiểu).
- **Ghi rõ phạm vi**: làm gì, không làm gì, luồng nào phải giữ nguyên.
- **Test phải chạy được**: lệnh cụ thể, dữ liệu cụ thể, kết quả mong đợi cụ thể (trước sửa ra gì, sau sửa ra gì).
- **Lệnh phpcs phải chạy được** (repo có `phpcs.xml` hoặc script `phpcs` trong `composer.json`):
  - Ghi lệnh chạy trên đúng các file PHP sẽ sửa: `<phpcs> --standard=phpcs.xml <file1> <file2>`. Không dùng `composer phpcs` vì nó quét cả repo, lẫn lỗi có sẵn.
  - `<phpcs>` là file chạy được đầu tiên trong: `vendor/bin/phpcs` của repo, `phpcs` trong PATH, `$HOME/.composer/vendor/bin/phpcs` (ghi đường dẫn tuyệt đối). `phpcbf` lấy cùng chỗ.
  - Claude chạy thử lệnh trên các file đó trước khi in prompt. Lệnh lỗi (ví dụ thiếu sniff, thiếu standard) thì ghi nguyên văn lỗi vào prompt và dặn agent: không sửa môi trường, ghi vào báo cáo là chưa chạy được.
- **Viết tiếng Việt**, câu ngắn, mỗi câu một ý. Tên hàm, biến, lệnh giữ nguyên trong backtick.
- **Agent chỉ làm việc**: sửa code, viết test, chạy kiểm tra. Branch (tạo trước khi giao), commit, push, PR (sau khi review) do Claude làm, nên prompt không giao những việc này và cấm agent tự làm.
- **Không ghi cứng đường dẫn máy** trong skill này. Khi in prompt, thay `<skills>` bằng đường dẫn tuyệt đối tới thư mục skill trên máy đang chạy (`$HOME/.claude/skills`, lấy `$HOME` bằng `echo $HOME`), vì agent có thể không hiểu `~`. Skill nào không có trong thư mục đó thì bỏ dòng tương ứng.
- **Không tự gửi prompt đi đâu, không tạo session/agent.** Chỉ in ra cho người dùng.
- **Lưu prompt vào `giao-viec.md`** ở gốc repo (ghi đè nếu đã có), đúng nội dung đã in. File này là yêu cầu gốc để skill `review-giao-viec` đối chiếu và để prompt sửa sau chỉ cần trỏ tới. Không commit file này.
- Thiếu thông tin quyết định phạm vi (ví dụ: sửa cả trường hợp X không?) thì hỏi người dùng một lần trước khi viết.

## Khung prompt

```text
# <Sửa lỗi | Thêm tính năng>: <tên ngắn>

## Bối cảnh
- Repo: <tên plugin/dự án>, đường dẫn <path tuyệt đối>. Branch chính: <master>.
- Môi trường: <site local, URL admin, có WP-CLI không, PHP/WP version>.
- Branch: `<fix|feature>/<tên>` đã được tạo sẵn và đang checkout. Làm việc trên branch này.
- Đọc trước: AGENTS.md (hoặc CLAUDE.md) trong repo để biết quy chuẩn code, lệnh test, lint.

## Skill dùng khi làm
Đọc file và làm theo hướng dẫn trong đó:
- <skills>/coding-conventions/SKILL.md: quy chuẩn code PHP. Bắt buộc theo khi viết hoặc sửa PHP.
- <skills>/giai-thich/SKILL.md: cách đọc và hiểu một luồng code theo đúng thứ tự chạy. Dùng khi cần hiểu code trước khi sửa.
- <skills>/code-review/SKILL.md: review thay đổi. Tự review các file đã sửa (chưa commit) trước khi báo cáo, sửa các lỗi tìm thấy. Kết quả ghi vào `review.md` theo skill đó; giữ nguyên file này để Claude đọc.

## Vấn đề / Yêu cầu
<Mô tả cho người chưa biết gì: tính năng là gì, người dùng gặp gì, mong muốn gì.>

## Cách tái hiện (với lỗi)
1. <Bước cụ thể, kèm code đăng ký meta box/field nếu cần>
2. ...
- Kết quả hiện tại: ...
- Kết quả đúng: ...

## Gốc lỗi / Chỗ cần sửa
- `<file:dòng>` `<Class::method()>`: <vì sao sai, giải thích luồng chạy>.
- ...

## Cách sửa
1. <Thay đổi cụ thể ở file/hàm nào>
   <đoạn code mẫu nếu cần>
2. ...

## Phạm vi
- Làm: ...
- Không làm: ... (lỗi khác phát hiện thì ghi lại trong báo cáo, không sửa)
- Phải giữ nguyên: ...

## Kiểm tra
- Test tự động: <lệnh, file test cần thêm/sửa, ca test>.
- Test tay/WP-CLI: <thao tác → kết quả mong đợi> cho từng ca, gồm cả ca phải giữ nguyên.
- phpcs: chạy trên các file PHP đã sửa:
  <phpcs> --standard=phpcs.xml <các file đã sửa>
  Có lỗi tự sửa được thì chạy `<phpcbf> --standard=phpcs.xml <các file đã sửa>`, rồi chạy lại phpcs. Chỉ sửa lỗi ở những dòng mình thay đổi; lỗi có sẵn thì ghi vào báo cáo.
- Lint khác: <composer phpstan, ...>.

## Bàn giao
- Chỉ sửa code và chạy kiểm tra trên branch đang checkout. Không dùng git để thay đổi gì: không tạo/đổi branch, không commit, không push, không stash, không tạo PR. Chỉ được đọc (git status, git diff, git log).
- Khi xong, báo cáo: các file đã sửa và lý do, kết quả từng ca kiểm tra (đã chạy thật hay chưa), điểm còn chưa chắc.
```

Bỏ mục không áp dụng (ví dụ "Cách tái hiện" với tính năng mới). Thêm mục nếu task cần (ví dụ "Tương thích ngược", "Dữ liệu cũ").

## Sau khi in prompt

Nói ngắn gọn 1–2 câu: đã xác minh những gì, điểm nào trong prompt còn "chưa kiểm tra". Nhắc đã lưu prompt vào `giao-viec.md`.
