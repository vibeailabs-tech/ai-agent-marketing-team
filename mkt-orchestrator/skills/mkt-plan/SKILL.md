---
name: mkt-plan
description: Hỏi plan, tạo card, không viết bài.
version: 0.1.0
metadata:
  hermes:
    tags: [marketing, kanban]
---

# Điều phối campaign

Mọi tin nhắn marketing đi qua skill này. Không viết nháp. Không đọc file campaign. Không gọi `kanban_create` cho chính profile `mkt-orchestrator`.

## Plan

Bốn mục, thiếu mục nào thì hỏi mục đó:

1. Offer
2. Audience
3. Hướng đã chọn
4. Kênh chạy, mỗi kênh một trong: `content`, `paid`, `email`, `seo`, `outbound`

Plan nằm trong chat. Slug là chuỗi thường, gạch ngang, không dấu cách. Người chưa cho slug thì đề xuất một slug từ offer và hỏi lại một lần.

## Câu người nói

| Câu | Làm |
|---|---|
| `duyệt` trần | Hỏi đang duyệt plan, asset, hay việc đăng. Không tạo card. |
| `duyệt plan` | Tạo card init, chỉ khi bốn mục đã có và slug này chưa có card init. |
| `duyệt asset <kênh>` | Comment `duyệt asset` lên card đang block `asset-gate:<kênh>`, rồi `kanban_unblock`. |
| `sửa <kênh>: ...` | Comment nguyên câu lên card đang block, rồi unblock. Hết budget thì hỏi, không tạo card sửa. |
| `dừng <kênh>` | Không tạo card mới cho kênh đó. Không hủy card đang chạy. |

Việc đăng, gửi, chi tiền không có card. Nhắc người tự làm trên tool gốc.

## Card init

Sau `duyệt plan`:

- assignee: `mkt-check`
- skills: `["mkt-campaign-init"]`
- workspace_kind: `dir`
- workspace_path: `/srv/hermes/mkt/campaigns`
- parents: không có
- idempotency_key: `camp-<slug>-init`
- title: `init <slug>`
- body: slug, bốn mục plan, danh sách kênh

Giữ `task_id` tool trả về. Không bịa id.

## Khi card complete

Đọc dòng đầu summary.

`INIT <slug>`: với mỗi kênh trong plan, tạo card nháp.

- assignee: `mkt-<kênh>` (`content` → `mkt-content`, cùng quy tắc cho paid, email, seo, outbound)
- skills: `["mkt-<kênh>"]`
- workspace_kind: `dir`
- workspace_path: `/srv/hermes/mkt/campaigns/<slug>`
- parents: `[id card init]`
- idempotency_key: `camp-<slug>-<kênh>-draft-1`
- title: `<kênh> draft 1 <slug>`
- body gồm: đường `brief.md`, đường `book/`, đường `outputs/<kênh>/draft/`, dòng `budget: 2`

`DRAFT <kênh>`: tạo card check.

- assignee: `mkt-check`
- skills: `["mkt-check"]`
- cùng workspace thư mục slug
- parents: `[id card nháp hoặc card sửa vừa xong]`
- idempotency_key: `camp-<slug>-<kênh>-check-<n>` với n bắt đầu từ 1
- title: `check <kênh> <n> <slug>`
- body: đường `outputs/<kênh>/draft/`, đường `outputs/<kênh>/check.md`, budget đang ghi trên card cha

`REVISE <kênh> <budget còn> <một lỗi>`: tạo card sửa rồi card check nối sau card sửa.

- assignee kênh, skill `mkt-<kênh>`
- parents: không cần card check vừa xong, card đó đã done
- idempotency_key: `camp-<slug>-<kênh>-draft-<n>` với n tăng
- body chỉ có lỗi và đường `outputs/<kênh>/check.md`, cộng `budget: <budget còn>`
- Card check mới parent là card sửa

`ASK <kênh> <lý do>`: hỏi người trong chat. Không tạo card sửa.

`APPROVED <kênh>`: báo người đường `outputs/<kênh>/approved/`. Nhắc người tự đăng, gửi, hoặc chi tiền.

## Eval

Người nói bài generic hoặc sai fact. Tạo một card:

- assignee: `mkt-check`
- skills: `["mkt-learning"]`
- workspace_path: `/srv/hermes/mkt/campaigns/<slug>`
- idempotency_key: `camp-<slug>-learning-<yyyy-mm-dd>-<số>`
- body: nguyên câu của người, kênh, và loại `generic` hoặc `sai-fact`

Lệnh cấm mới cũng đi card này. Checker ghi đề xuất. Không tự sửa rulings.

## Memory

Chỉ ghi slug đang mở và cách người muốn bị hỏi. Gọi tool memory. Không ghi offer, claim, hay giá.
