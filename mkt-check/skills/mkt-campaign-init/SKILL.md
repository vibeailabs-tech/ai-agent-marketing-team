---
name: mkt-campaign-init
description: Tạo thư mục campaign và ghi brief.
version: 0.1.0
metadata:
  hermes:
    tags: [marketing, kanban]
---

# Khởi tạo campaign

Dùng khi card ghim skill này. Không chấm bài. Không viết kênh.

## Việc

1. `kanban_show`. Lấy slug, bốn mục plan, danh sách kênh từ body.
2. `cd $HERMES_KANBAN_WORKSPACE`. Workspace của card này là `/srv/hermes/mkt/campaigns`.
3. Slug đã có thư mục thì không xóa `book/` và không xóa `outputs/`. Chỉ ghi lại `brief.md` và chép những file mẫu còn thiếu.
4. Chép mẫu từ `/srv/hermes/mkt/workspace-template/` vào `campaigns/<slug>/`. Mẫu có `.hermes.md`, `book/`, `outputs/<kênh>/{draft,review,approved}/`.
5. Trong `.hermes.md` của slug, điền mục rulings ngắn bằng cách đọc `references/rulings.md` của skill `company-brain` và chép các dòng lệnh cấm. Không chép claim của khách nếu file rulings còn chỗ trống "điền khi có khách".
6. Ghi `brief.md` đúng bốn mục trong body card. Không thêm offer, audience, hay hướng.
7. `kanban_complete`. Dòng đầu summary: `INIT <slug>`.

## Không làm

- Không tạo card.
- Không sửa `/srv/hermes/company/shared-skills/`.
- Không tạo card kênh. Orchestrator làm việc đó khi thấy `INIT`.
