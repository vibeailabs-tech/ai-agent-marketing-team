# Luồng một campaign

Một campaign là một thư mục và một nhóm card trên board Kanban. Ticket không viết thêm thành file. Phụ thuộc là `parents` của card: card con chỉ chạy khi card cha đã `done`.

Người chỉ nhắn `mkt-orchestrator`. Card do orchestrator tạo trong chat Telegram thì chat đó nhận thông báo khi card `complete` hoặc `block`. Worker tạo card thì chat này không nhận. Vì vậy mọi card do orchestrator tạo.

## Trước khi có card

Orchestrator hỏi đến khi plan có đủ bốn mục: offer, audience, hướng đã chọn, và kênh nào chạy. Thiếu mục nào thì hỏi mục đó. Plan nằm trong cuộc chat. Chưa có thư mục campaign, chưa có card.

Người trả lời đúng câu `duyệt plan`. Câu `duyệt` trần thì orchestrator hỏi lại đang duyệt plan, asset, hay việc đăng.

## Card khởi tạo

Sau `duyệt plan`, orchestrator tạo một card:

| Mục | Giá trị |
|---|---|
| Assignee | `mkt-check` |
| Skill ghim | `mkt-campaign-init` |
| Workspace | `dir:/srv/hermes/mkt/campaigns` |
| Idempotency | `camp-<slug>-init` |
| Body | Slug, bốn mục của plan, danh sách kênh |

`mkt-check` tạo `/srv/hermes/mkt/campaigns/<slug>/` từ mẫu workspace, ghi `brief.md` đúng nội dung plan đã duyệt, rồi `kanban_complete`. Dòng đầu summary là `INIT <slug>`.

Thư mục cha phải có sẵn từ lúc deploy. Workspace `dir:` là đường dẫn tuyệt đối và được giữ lại sau khi card xong. Hermes xóa scratch workspace khi card hoàn tất, nên campaign không dùng scratch.

## Card kênh

Với mỗi kênh trong plan, orchestrator tạo một card con của card init:

| Mục | Giá trị |
|---|---|
| Assignee | profile của kênh |
| Skill ghim | skill workflow của kênh |
| Workspace | `dir:/srv/hermes/mkt/campaigns/<slug>` |
| Parent | card init |
| Idempotency | `camp-<slug>-<kênh>-draft-1` |
| Body | Đường dẫn `brief.md`, `book/`, `outputs/<kênh>/draft/`, budget sửa còn 2 |

Năm card cùng cha nên cùng được thả khi init xong, rồi chạy song song. Mỗi worker đọc `brief.md` và `book/`. `book/` do người bỏ vào trước hoặc trong lúc init. Agent đọc, không thay ảnh và layout đã chốt.

Worker ghi nháp vào `outputs/<kênh>/draft/` và `kanban_complete`. Dòng đầu summary là `DRAFT <kênh>`.

## Card check

Orchestrator nhận `DRAFT` thì tạo card check:

| Mục | Giá trị |
|---|---|
| Assignee | `mkt-check` |
| Skill ghim | `mkt-check` |
| Workspace | `dir:/srv/hermes/mkt/campaigns/<slug>` |
| Parent | card nháp hoặc card sửa vừa xong |
| Idempotency | `camp-<slug>-<kênh>-check-<n>` |

Checker chấm năm mục: claim, nguồn, offer, voice, format. Ghi `outputs/<kênh>/check.md`.

**Trượt, còn budget.** `kanban_complete`. Dòng đầu summary là `REVISE <kênh> <số vòng còn lại> <một lỗi>`. Orchestrator tạo card sửa cho đúng kênh đó, body chỉ chứa lỗi trong `check.md`, rồi một card check mới nối sau card sửa. Budget giảm một.

**Trượt, hết budget hoặc thiếu fact.** Checker vẫn complete với dòng đầu `ASK <kênh> <lý do>`. Orchestrator hỏi người trong chat. Không tạo card sửa.

**Đạt.** Checker chép nháp sang `outputs/<kênh>/review/` rồi `kanban_block` với `kind: needs_input` và reason `asset-gate:<kênh>`. Đây là cổng asset.

## Cổng asset

Người trả lời trong chat orchestrator.

**Duyệt asset.** Orchestrator comment `duyệt asset` lên card đang block, rồi `kanban_unblock`. Checker chạy lại trên cùng card. Thấy comment đó thì chuyển bản sang `outputs/<kênh>/approved/` và `kanban_complete`. Dòng đầu là `APPROVED <kênh>`.

**Sửa.** Orchestrator comment yêu cầu sửa, rồi unblock. Checker thấy comment sửa thì complete với dòng đầu `REVISE`, không chấm lại bản cũ như thể đã đạt. Orchestrator tạo card sửa và card check mới nếu còn budget. Hết budget thì hỏi người.

Card này chỉ block một lần cho cổng asset. Không block lại cùng reason `asset-gate:<kênh>`. Hermes đưa card sang triage khi cùng một lý do block lặp lại sau hai lần unblock.

## Cổng đăng

`outputs/<kênh>/approved/` là hết việc của agent. Người tự đăng, gửi, hoặc bật chi tiêu trên tool gốc. Không có card, không có MCP, không có skill nào làm bước này.

## Eval

Người nói bài generic hoặc sai fact. Orchestrator tạo một card cho `mkt-check`, skill `mkt-learning`, workspace là thư mục campaign. Card ghi một dòng vào `references/learnings.md` của não: ngày, kênh, `generic` hoặc `sai-fact`, một câu. Card không sửa `.hermes.md` và không sửa `rulings.md`.

Lệnh cấm mới được ghi vào `proposed-rulings.md` trong campaign. Người tự đưa vào `.hermes.md` nếu muốn mọi lượt sau đều thấy.

## Kênh không chạy

Plan chỉ tên kênh nào thì chỉ có card kênh đó. Năm profile vẫn cài trên VPS. Campaign không đụng profile của kênh vắng.

## Chữ người nói

| Câu | Việc của orchestrator |
|---|---|
| `duyệt plan` | Tạo card init. Chỉ hợp lệ khi chưa có card của slug này. |
| `duyệt asset <kênh>` | Unblock card `asset-gate` của kênh đó. |
| `sửa <kênh>: ...` | Unblock kèm comment, hoặc hỏi nếu hết budget. |
| `dừng <kênh>` | Không tạo card mới cho kênh đó. Card đang chạy để worker complete hoặc block, orchestrator không hủy giữa chừng. |
