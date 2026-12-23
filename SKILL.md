---
name: giao-viec
description: Soạn yêu cầu giao việc bằng text thuần (không link) cho một task sửa lỗi hoặc thêm tính năng và ghi vào file giao-viec.md ở gốc repo, đủ chi tiết để một AI agent khác chỉ đọc file là làm được từ đầu đến cuối, rồi sau đó chỉ cần nhờ Claude review. Dùng khi người dùng nói "giao việc", "/giao-viec", "viết prompt giao việc", "soạn prompt cho agent khác làm task này".
---

# Giao việc

Đầu vào: một task (link Asana, mô tả, hoặc lỗi vừa xác minh trong cuộc trò chuyện).
Đầu ra: file `giao-viec.md` ở gốc repo (ghi đè nếu đã có, không commit). Agent khác đọc file này để làm. Sau khi agent xong, dùng skill `review-giao-viec`.

Agent **chỉ có repo và file này**: không đọc được Asana, Slack, GitHub hay cuộc trò chuyện này. Mọi thứ cần biết phải nằm trong file.

## Các bước

1. **Tạo branch** trước khi đọc code, theo mục "Tạo branch mới" của skill `commit` (`~/.claude/skills/commit/SKILL.md`).
   - Tên: `fix/<tên-ngắn>` cho lỗi, `feature/<tên-ngắn>` cho tính năng, tiếng Anh, kebab-case (ví dụ `fix/std-taxonomy`).
   - Repo có thay đổi chưa commit, hoặc master không cập nhật được: dừng, báo người dùng. Không tự stash, reset.
   - Đang ở sẵn branch của chính task này (chạy lại skill): dùng luôn.
2. **Thu thập, trên branch vừa tạo:**
   - Đọc task Asana (mô tả + comment) nếu có link, kể cả task liên quan được nhắc tới.
   - Đọc code liên quan, ghi `file:dòng` thật.
   - Với lỗi chưa xác minh trong cuộc trò chuyện: tái hiện nhanh (WP-CLI, script trong scratchpad) để chắc lỗi còn và đúng gốc lỗi. Dọn dữ liệu tạm sau khi chạy.
   - Chạy thử lệnh phpcs (xem Quy tắc).
   - Có `plan.md` ở gốc repo (skill `len-ke-hoach` tạo): đọc và dùng làm nguồn cho các bước, phạm vi, ca kiểm tra. Trong `giao-viec.md` trỏ tới `plan.md`, không chép lại; chỉ ghi thêm những gì plan chưa có (môi trường, lệnh phpcs, phần Bàn giao).
   - Thiếu thông tin quyết định phạm vi (ví dụ: sửa cả trường hợp X không?): hỏi người dùng một lần.
3. **Ghi `giao-viec.md`** theo khung bên dưới.
4. **Báo người dùng** ngắn gọn:
   - Câu để gửi agent, trong khối ```` ```text ````:
     `Đọc <đường dẫn tuyệt đối repo>/giao-viec.md và làm theo.`
   - 1–2 câu: đã xác minh những gì, điểm nào trong file còn "chưa kiểm tra".

## Quy tắc khi viết

- **Không có link** (Asana, Slack, forum, PR). Chép nội dung cần thiết thành text. Ngoại lệ: đường dẫn file skill.
- **Không đoán.** Chỗ nào chưa chắc thì ghi "chưa kiểm tra".
- **Không chỉ cách sửa.** Nêu gốc lỗi, cách tái hiện, yêu cầu đạt được và ràng buộc; cách sửa để agent tự chọn. Không ghi code mẫu, không gợi ý sửa hàm nào thành gì.
  - Ngoại lệ: cách làm đã được người dùng hoặc người review chốt (kể cả trong `plan.md`) thì ghi vào "Ràng buộc" như yêu cầu bắt buộc, kèm ai chốt.
- **Yêu cầu đạt được phải kiểm chứng được:** ghi theo hành vi (trong tình huống nào, kết quả phải là gì), không ghi theo code.
- **Ràng buộc chặt:** ghi đủ luồng phải giữ nguyên và việc không làm. Bẫy đã biết (cách sửa dễ nghĩ tới nhưng làm hỏng chỗ khác) thì ghi thành kết quả phải giữ, và có ca kiểm tra cho nó.
- **Test chạy được:** lệnh, dữ liệu, kết quả mong đợi cụ thể (trước sửa ra gì, sau sửa ra gì).
- **phpcs** (repo có `phpcs.xml` hoặc script `phpcs` trong `composer.json`):
  - Lệnh chạy trên đúng các file PHP agent đã sửa: `<phpcs> --standard=phpcs.xml <file1> <file2>`. Claude chạy thử trên các file có gốc lỗi. Không dùng `composer phpcs` vì nó quét cả repo, lẫn lỗi có sẵn.
  - `<phpcs>` là file chạy được đầu tiên trong: `vendor/bin/phpcs` của repo, `phpcs` trong PATH, `$HOME/.composer/vendor/bin/phpcs`. `phpcbf` lấy cùng chỗ.
  - Lệnh chạy thử bị lỗi (thiếu sniff, thiếu standard): chép nguyên văn lỗi vào file, dặn agent không sửa môi trường, ghi vào báo cáo là chưa chạy được.
- **Đường dẫn tuyệt đối**, không dùng `~` (agent có thể không hiểu). `<skills>` = `$HOME/.claude/skills` (lấy `$HOME` bằng `echo $HOME`). Skill nào không có trên máy thì bỏ dòng đó.
- **Agent chỉ làm việc:** sửa code, viết test, chạy kiểm tra. Branch, commit, push, PR do Claude làm.
- **Tiếng Việt**, câu ngắn, mỗi câu một ý. Tên hàm, biến, lệnh để trong backtick.
- **Không tự gửi đi đâu, không tạo session/agent.**

## Khung giao-viec.md

Bỏ mục không áp dụng (ví dụ "Cách tái hiện" với tính năng mới). Thêm mục nếu task cần (ví dụ "Tương thích ngược", "Dữ liệu cũ").

```markdown
# <Sửa lỗi | Thêm tính năng>: <tên ngắn>

## Bối cảnh
- Repo: <tên plugin/dự án>, đường dẫn <path tuyệt đối>. Branch chính: <master>.
- Branch: `<fix|feature>/<tên>` đã được tạo sẵn và đang checkout. Làm việc trên branch này.
- Môi trường: <site local, URL admin, có WP-CLI không, PHP/WP version>.
- Đọc trước: AGENTS.md (hoặc CLAUDE.md) trong repo để biết quy chuẩn code, lệnh test, lint.
- (Chỉ khi có plan.md) Làm theo các bước trong `plan.md` ở gốc repo, đúng thứ tự, tick checklist khi xong từng bước. `plan.md` và file này khác nhau thì theo file này; riêng git (branch, commit) luôn theo mục Bàn giao, không theo plan.

## Skill dùng khi làm
Đọc file và làm theo hướng dẫn trong đó:
- <skills>/coding-conventions/SKILL.md: quy chuẩn code PHP. Bắt buộc theo khi viết hoặc sửa PHP, và kiểm tra lại trước khi code review (xem mục Kiểm tra).
- <skills>/giai-thich/SKILL.md: cách đọc và hiểu một luồng code theo đúng thứ tự chạy. Dùng khi cần hiểu code trước khi sửa.
- <skills>/code-review/SKILL.md: chỉ dùng sau khi đã kiểm tra coding conventions xong. Tự review các file đã sửa (chưa commit) trước khi báo cáo, sửa lỗi tìm thấy. Kết quả ghi vào `review.md`.

## Vấn đề
<Mô tả cho người chưa biết gì: tính năng là gì, người dùng gặp gì, mong muốn gì.>

## Cách tái hiện
1. <Bước cụ thể, kèm code đăng ký meta box/field nếu cần>
- Kết quả hiện tại: ...
- Kết quả đúng: ...

## Gốc lỗi (với tính năng mới: Code liên quan)
- `<file:dòng>` `<Class::method()>`: <vì sao sai, giải thích luồng chạy>.

## Yêu cầu đạt được
1. <Trong tình huống nào → kết quả phải là gì>

## Ràng buộc
- Phải giữ nguyên: <hành vi đang đúng, kể cả chỗ dễ bị hỏng khi sửa>.
- Không làm: <ngoài phạm vi>. Lỗi khác phát hiện thì ghi vào báo cáo, không sửa.
- Không refactor, không đổi tên, không thêm dữ liệu mới vào DB nếu không bắt buộc.
- (Chỉ khi có) Cách làm đã chốt: <cách làm, ai chốt>.

## Chọn cách sửa
Tự chọn cách sửa. Trước khi viết code, so sánh ít nhất 2 cách, chọn cách ít thay đổi nhất mà vẫn đạt đủ yêu cầu và ràng buộc. Đọc những chỗ khác đang dùng hàm định sửa để biết có ảnh hưởng gì không. Nếu thấy gốc lỗi ghi ở trên chưa đúng thì nói rõ trong báo cáo, kèm bằng chứng.

## Kiểm tra
- Test tự động: <lệnh chạy, file test nên thêm vào>. Viết test cho từng yêu cầu và cho chỗ dễ hỏng trong ràng buộc.
- Test tay/WP-CLI: <thao tác → kết quả mong đợi> cho từng ca, gồm cả ca phải giữ nguyên.
- phpcs trên các file PHP đã sửa: `<phpcs> --standard=phpcs.xml <các file>`. Lỗi tự sửa được thì chạy `<phpcbf> --standard=phpcs.xml <các file>` rồi chạy lại phpcs. Chỉ sửa lỗi ở dòng mình thay đổi; lỗi có sẵn thì ghi vào báo cáo.
- Lint khác: <composer phpstan, ...>.
- Thứ tự bắt buộc sau khi viết xong code và test:
  1. Kiểm tra coding conventions: đọc lại `git diff` và các file mới, đối chiếu từng dòng PHP mình đã thêm hoặc sửa (cả file test) với skill coding-conventions. Sửa hết chỗ sai format, rồi chạy phpcs nếu repo có. Không format lại dòng có sẵn mà mình không sửa.
  2. Chạy lại test.
  3. Code review theo skill code-review.
  4. Nếu code review làm thay đổi code: lặp lại bước 1 và 2 cho phần vừa sửa.

## Bàn giao
- Chỉ sửa code và chạy kiểm tra trên branch đang checkout. Không dùng git để thay đổi gì: không tạo/đổi branch, không commit, không push, không stash, không tạo PR. Chỉ được đọc (git status, git diff, git log).
- Giữ nguyên `giao-viec.md`, `review.md`, `review-giao-viec.md`. Không để lại file tạm khác.
- Khi xong, báo cáo: cách sửa đã chọn và vì sao (so với cách nào), các file đã sửa, kết quả kiểm tra coding conventions (đã sửa những gì), kết quả từng ca kiểm tra (đã chạy thật hay chưa), điểm còn chưa chắc.
```
