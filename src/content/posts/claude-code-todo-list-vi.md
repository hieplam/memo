---
title: "Vì sao Claude Code tắt danh sách việc cần làm, và vì sao tôi cũng để nó tắt"
description: "Tôi xem lại 992 bản ghi, lần theo từng dòng của một yêu cầu rồi tìm xem phần việc còn dang dở nằm đâu sau khi Claude Code tóm tắt cuộc trò chuyện."
pubDatetime: 2026-12-29T01:00:00Z
lang: vi
tags:
  - claude-code
  - llm-agents
  - context-engineering
  - vietnamese
multiLangKey: "claude-code-todo-list"
---

## Danh sách đâu rồi?

Mở Claude Code trong ứng dụng desktop, tôi có thể nhìn ngay dưới tin nhắn mới nhất để theo dõi Claude đánh dấu từng việc đã xong. Mở từ terminal thì có khi ngồi chờ hết cả phiên chẳng thấy danh sách nào.

Nếu ai hỏi, chắc tôi đã bảo trên desktop _lúc nào_ cũng có. Rồi tôi thử đếm.

|                                | Desktop | CLI |
| ------------------------------ | ------: | --: |
| Số phiên                       |       8 | 116 |
| Có gọi công cụ                 |       7 | 111 |
| Cập nhật kế hoạch của desktop  |       4 |   0 |
| Gọi TaskCreate hoặc TaskUpdate |       0 |  11 |
| Gọi Agent                      |       2 |  35 |

Tôi đếm **phiên**, nên cả 84 lần cập nhật trên desktop nằm gọn trong cái ô ghi số 4 kia. Tháng 12/2026, tôi dùng Claude Code v2.1.358 và đọc qua 992 transcript trên máy mình. Transcript là file ghi lại cuộc trò chuyện. Tôi chia nhóm theo trường `entrypoint`, tức phiên được mở từ đâu. Bảng trên chỉ lấy hai nhóm tôi muốn so. CLI là giao diện dòng lệnh tôi dùng trong terminal.

Công cụ ở đây là thứ Claude có thể gọi để nhờ ứng dụng làm một việc. Tôi đặt lời dặn ứng dụng gửi cho Claude cạnh công cụ Claude thực sự gọi.

```text
Desktop   "Task list (this app)"    mcp__ccd_turn__update_plan
CLI       "consider using ..."     TaskCreate / TaskUpdate
```

Desktop gắn thêm một nơi cung cấp công cụ (`ccd_turn`). Trong bốn phiên, ứng dụng còn dặn Claude dùng danh sách riêng của nó thay cho danh sách của Claude Code. Hễ sửa file hoặc chạy hơn một lệnh thì phải gửi kế hoạch ngay cùng lần gọi công cụ đầu tiên. Cả bốn phiên đều làm đúng như vậy. Bốn phiên còn lại thiếu đoạn dặn đó và cũng chẳng gọi công cụ ấy lần nào. Tôi chưa biết vì sao lại thiếu.

CLI không có `ccd_turn`. Khi có sẵn công cụ quản lý danh sách, CLI chỉ nhắc Claude cân nhắc dùng, thấy không cần thì bỏ qua. Chừng đó đã đủ giải thích điều tôi thấy. Hoá ra tôi đang so hai danh sách khác nhau.

## TL;DR

1. Theo Anthropic, các model mới tự theo dõi được công việc gồm nhiều bước. Mô tả công cụ và lời nhắc dùng chúng lại chiếm chỗ trong cuộc trò chuyện.
2. Tôi bật lại bộ công cụ. Claude làm xong bài thử nhỏ của tôi mà chẳng đụng đến chúng.
3. Danh sách vẫn có thể còn trên đĩa dù Claude chưa thấy nó ngay sau khi cuộc trò chuyện dài được tóm tắt.

## Rốt cuộc họ tắt cái gì?

Giả sử việc thứ hai phải chờ việc thứ nhất. Giờ đánh dấu việc thứ nhất đã xong. Phải gửi lại bao nhiêu phần của danh sách?

```text
TodoWrite    [#1 completed, #2 pending]
TaskUpdate   #1 → completed
```

|                            | TodoWrite                   | Tasks                                                     |
| -------------------------- | --------------------------- | --------------------------------------------------------- |
| Ghi                        | Thay cả danh sách           | Tạo từng việc hoặc sửa theo ID                            |
| Đọc                        | Không có công cụ riêng      | TaskGet, TaskList                                         |
| Các trường                 | content, status, activeForm | subject, description, activeForm, status, owner, metadata |
| Việc nào phải chờ việc nào | Không có                    | addBlocks, addBlockedBy                                   |

Tôi xem trực tiếp đầu vào của bộ công cụ mới. Cột cũ dựa vào tài liệu và trí nhớ vì tôi không còn TodoWrite để kiểm tra. Số thứ tự ở ví dụ trên chỉ để minh hoạ. Với Tasks, bạn ghi được hẳn quan hệ việc #2 chờ việc #1, giao cho người phụ trách và [dùng chung danh sách trên đĩa giữa nhiều phiên](https://x.com/trq212/status/2014480496013803643).

Có một cái tên dễ gây nhầm ở dòng cuối bảng đầu tiên. `Agent`, trước kia tên là `Task`, dùng để nhờ một agent khác làm việc. Còn `TaskStop` dừng công việc chạy nền. Cả hai đều không đánh dấu việc trên danh sách.

Tôi lần lại [nhật ký thay đổi](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) theo thứ tự phiên bản.

| Phiên bản | Thay đổi                                                                                                                                                           |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0.2.93    | Claude có danh sách việc cần làm.                                                                                                                                  |
| 2.1.16    | Tasks cho phép ghi việc nào phụ thuộc việc nào.                                                                                                                    |
| 2.1.19    | `CLAUDE_CODE_ENABLE_TASKS=0` chuyển về TodoWrite.                                                                                                                  |
| 2.1.20    | Có thể xoá việc.                                                                                                                                                   |
| 2.1.84    | TaskCreated cho phép chạy mã khi tạo việc.                                                                                                                         |
| 2.1.233   | Mặc định tắt cả hai trên Opus 4.8, Sonnet 5, Fable 5, Mythos 5 trở đi.                                                                                             |
| 2.1.268   | Mặc định bật trên Claude 3.x, Opus 4.0 đến 4.7, Sonnet 4.0 đến 4.6 và Haiku 4.5.                                                                                   |
| 2.1.354   | Ngày 21/12, hai tên sonnet và opusplan chuyển sang trỏ tới Sonnet 5.6 ở phần lớn khu vực Bedrock và trên Claude Platform on AWS. Danh sách cũng mặc định tắt theo. |

## Hai lần thay đổi, hai lý do

Thử hình dung phải sửa cùng một chỗ gọi hàm ở 20 nơi, sửa được năm nơi thì dừng. Cat Wu lấy ví dụ đó để giải thích vì sao ban đầu cần danh sách. Tôi đọc [bản chép lời của bên thứ ba](https://podcastshelf.com/en/podcasts/lennys-podcast/how-anthropics-product-team-moves/transcript), chưa đối chiếu với bản thu.

```text
5 / 20          → cứ năm lượt lại nhắc
#2 phải chờ #1  → agent khác cũng biết để chờ
```

[Thariq Shihipar kể lại](https://claude.com/blog/seeing-like-an-agent) rằng về sau lời nhắc khiến Claude cứ bám lấy danh sách ngay cả khi đáng lẽ nên đổi hướng. Ghi được quan hệ phụ thuộc thì các agent có cách phối hợp với nhau. Đó là câu chuyện chuyển từ TodoWrite sang Tasks.

Còn vì sao về sau lại mặc định tắt **cả hai**? [Tài liệu công cụ](https://code.claude.com/docs/en/tools-reference#task-tool-availability) giải thích rằng model mới tự theo được công việc nhiều bước. Mô tả công cụ và lời nhắc chiếm chỗ trong context, tức phần thông tin có giới hạn mà model nhìn thấy cùng một lúc. Phiên chạy nền và phiên trên đám mây vẫn có bộ công cụ này với mọi model.

Còn người ngồi xem thì sao? [Một người dùng](https://github.com/anthropics/claude-code/issues/93675) nêu đúng điều tôi cứ nghĩ mãi. Claude biết nó làm tới đâu rồi, còn **tôi** thì biết bằng cách nào?

## Một yêu cầu, hai bước, bao nhiêu dòng?

Tôi mở một transcript của mình. File có định dạng JSONL, mỗi dòng là một bản ghi JSON. Tôi giữ số dòng, bỏ nội dung và lược đi những dòng ghi chép nội bộ.

```text
11     user       prompt               promptId
40     assistant  thinking             tool_use
41     assistant  Bash                 tool_use
42     user       tool_result          same promptId
53-55             ↳ repeat 40-42
58     assistant  thinking             end_turn
59     assistant  text                 end_turn
60     system     turn_duration        durationMs 22104
```

Dòng 42 ghi `user`. Tôi có gõ gì ở đó đâu. Claude Code đang trả lại kết quả của lệnh mà Claude nhờ chạy qua Bash ở dòng 41. Dòng 40 và 41 còn chung một mã tin nhắn. Quyết định làm gì, gọi công cụ, nhận lại kết quả. Tôi đếm vòng đó là một **bước** (step).

Một **lượt** (turn) ở đây bắt đầu khi tôi gõ ở dòng 11 và kéo dài tới khi Claude dừng. Bước thứ hai vẫn nằm trong lượt đó. Cứ lần theo `promptId` của yêu cầu ban đầu trên các dòng trả kết quả. Không có trường trạng thái chung cho mọi dòng. Hãy xem `stop_reason` ở dòng của assistant. Gặp `tool_use` thì vòng lặp còn tiếp, tới `end_turn` thì hết lượt. Dòng 60 ghi thời gian đã chạy.

Trong các file CLI của mình, tôi đếm được 56.241 bản ghi assistant mang dấu `tool_use`, 1.028 bản ghi `end_turn` và 583 bản ghi thời lượng. Chỉ cần tính dòng 58 và 59 thành hai lượt là đã đếm gấp đôi ngay trong ví dụ này.

## Nếu tôi chủ động bật lại thì sao?

Tôi cho Fable 5.2 làm cùng một việc nhỏ hai lần, không mở giao diện tương tác. Đây là phần đầu của hai lệnh. Tôi bỏ nội dung yêu cầu và loại cấu hình cá nhân ra khỏi cả hai lần chạy.

```sh
claude -p --setting-sources project,local
CLAUDE_CODE_ENABLE_TODO_TOOLS=1 claude -p --setting-sources project,local
```

| Tôi chạy trên v2.1.358               | A, không đặt biến | B, bật |
| ------------------------------------ | ----------------- | ------ |
| Số công cụ Tasks có sẵn              | 0                 | 4      |
| Có TodoWrite                         | Không             | Không  |
| Số lần gọi công cụ quản lý danh sách | 0                 | 0      |
| Số lần gọi Bash                      | 1                 | 1      |
| Số bài kiểm thử đạt                  | 13                | 13     |

Lần A báo hai lượt. Tôi ghi riêng con số chương trình báo với cách nhóm dòng transcript ở trên. Điều làm tôi ngạc nhiên là ở lần B cũng chẳng có mấy thứ để theo dõi. Claude lại làm trọn việc trong một lần gọi Bash.

Trong một phiên CLI đã bật biến này, phần chỉ dẫn ban đầu chỉ liệt kê tên công cụ. Lời khuyên chủ động dùng khi có từ ba bước trở lên nằm trong mô tả TaskCreate. Thi thoảng còn có [lời nhắc](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts). **Bật lên thì Claude có thêm công cụ để chọn.** Hai lần chạy một việc nhỏ chưa cho tôi biết Claude sẽ chọn chúng thường xuyên đến đâu. [Hướng dẫn Agent SDK](https://code.claude.com/docs/en/agent-sdk/todo-tracking) khuyên bật khi ứng dụng của bạn đọc những lần gọi ấy, chẳng hạn để hiển thị tiến độ.

## Khi cuộc trò chuyện đầy lên, việc dở dang đi đâu?

Đến lúc cuộc trò chuyện chiếm quá nhiều chỗ, Claude Code tóm tắt lại cho model dựa vào đó mà làm tiếp. Thao tác này gọi là compaction. Tôi tìm trong bản Claude Code trên máy mình và thấy đoạn sau trong mẫu tóm tắt.

```text
7. Pending Tasks
8. Current Work
9. Optional Next Step
```

Tôi tìm thấy 67 bản tóm tắt theo mẫu này. Còn việc gì, đang làm gì, tiếp theo có thể làm gì. Mục 9 còn yêu cầu trích nguyên văn đoạn trò chuyện gần nhất để bước tiếp theo khỏi chệch hướng. Có bản ghi cả mã việc ở tiêu đề mục 7.

Khi bật Tasks, danh sách còn một đường nữa để quay lại. Đây là thứ tự tôi quan sát được.

```text
compact  →  summary  →  ...  →  task_reminder
                                id, subject, description, status, blocks
```

[Tài liệu chế độ tương tác](https://code.claude.com/docs/en/interactive-mode#task-list) nói danh sách vẫn còn sau khi tóm tắt. [Bảng liệt kê những gì được nạp lại](https://code.claude.com/docs/en/context-window#what-survives-compaction) ghi rõ kế hoạch viết trong chế độ lập kế hoạch được đọc lại từ đĩa. Tôi không thấy danh sách Tasks trong bảng ấy.

Tôi quan tâm đến sự khác biệt này vì dấu `...` nhỏ xíu kia. Trong 59 lần tóm tắt, tôi thấy **đúng 0** lời nhắc việc ngay sau mốc chuyển sang bản tóm tắt. Phải một lúc sau lời nhắc mới quay lại theo lịch thường lệ. Trong 1.231 lời nhắc ở các transcript CLI của tôi, 435 lần có kèm toàn bộ danh sách. Claude Code có thể đưa thẳng danh sách cho model mà chẳng cần chờ nó tự tìm trên đĩa.

Có người kể [Claude bảo danh sách trống dù file vẫn còn](https://github.com/anthropics/claude-code/issues/25298), người khác lại gặp [lời nhắc mang cả 609 việc quay về](https://github.com/anthropics/claude-code/issues/103442). Đây là ghi nhận của người dùng. Những con số tôi đếm được chưa giải thích được hai trường hợp ấy.

**Tôi suy đoán** khi không có bộ công cụ này và cũng chẳng có file kế hoạch riêng, mục 7 đến 9 đảm nhiệm phần việc của danh sách. Cứ tóm tắt lại bản tóm tắt thì có thể rơi mất chi tiết. Tôi chưa đo mức hao hụt đó. [Một người dùng kể đã mất các quyết định sau 22 lần tóm tắt](https://github.com/anthropics/claude-code/issues/115728).

## Những gì tôi chưa tìm thấy

Tôi chưa tìm thấy bài đánh giá công khai nào của Anthropic làm cơ sở cho thay đổi ở 2.1.233, số liệu về tần suất model mới chọn dùng Tasks sau khi bật, hay lời giải thích từ đội ngũ Anthropic về cách đưa danh sách trở lại hoặc mức độ chệch hướng sau nhiều lần tóm tắt.

## Vì sao tôi tắt lại

Sau mỗi lần tóm tắt, tôi muốn Claude trả lời được hai câu. _Mình đã chốt những gì rồi?_ Và _còn việc gì chưa xong?_ Đây là cách tôi lo cho câu đầu.

```text
[decision]   ...
[dead-end]   ...
[constraint] ...
```

Tôi nhờ Claude ghi mỗi quyết định, mỗi hướng đã thử mà đi vào ngõ cụt, mỗi ràng buộc thành một dòng. File transcript vẫn nguyên sau khi tóm tắt. Tôi cho chạy một đoạn mã nhỏ mỗi khi phiên bắt đầu lại sau lần tóm tắt ấy (hook `SessionStart` khớp với `compact`). Nó đọc những dòng kia từ transcript rồi in vào context mới. Tôi còn có mục `Compact instructions` trong `CLAUDE.md` cá nhân để dặn lúc tóm tắt cần giữ những gì.

Cả hai cách đều chạy được khi không có danh sách. Trong 111 phiên CLI có gọi công cụ, chỉ 11 phiên gọi TaskCreate hoặc TaskUpdate, khoảng 10%. Mẫu của tôi gộp cả những phiên có thể chẳng có sẵn công cụ ấy. Với cách làm việc của mình, tôi tắt `CLAUDE_CODE_ENABLE_TODO_TOOLS` để dành chỗ cho những quyết định kia.

Câu thứ hai vẫn làm tôi băn khoăn. Đọc một dòng ghi mình đã chốt việc gì, tôi đâu biết việc ấy đã làm xong chưa. Chỗ này tôi vẫn trông vào bản tóm tắt. Với công việc kéo dài, [trong thử nghiệm của Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), họ lưu cả ghi chú tiến độ lẫn danh sách tính năng trên đĩa, mỗi tính năng có một trường ghi đã kiểm thử đạt hay chưa.

Sáng mai mở lại, đó mới là cái ô tôi muốn nhìn.
