---
name: mkt-outbound
description: Viết nháp tin outbound, không gửi.
version: 0.1.0
metadata:
  hermes:
    tags: [marketing, outbound]
---

# Viết kênh outbound

Dùng khi card ghim skill này.

1. `kanban_show`. `cd $HERMES_KANBAN_WORKSPACE`.
2. Đọc `brief.md` và file trong `book/` mà brief chỉ. Đọc `references/rulings.md` trước các reference khác của `company-brain`. Rồi đọc `audience.md`, `product-and-offer.md`, `positioning.md`, đoạn `outbound` trong `voice.md`, và `decisions.md` nếu brief đụng một lựa chọn đã khóa. Đọc `references/learnings.md` ngay sau rulings.
3. Số liệu, nếu body card đòi một con số: query đúng nguồn và trích một số kèm tên nguồn. Không có connector trong bản này thì ghi trong nháp là thiếu nguồn số, không bịa số.
4. Vòng đầu: viết vào `outputs/outbound/draft/` theo format dưới đây.
5. Vòng sửa: body card có một lỗi. Sửa đúng lỗi đó trong file nháp. Không viết lại các phần đang pass.
6. Nếu vòng này có một điều campaign sau cần tránh hoặc giữ: thêm một dòng vào `references/learnings.md`. Không sửa file não khác.
7. `kanban_complete`. Dòng đầu summary: `DRAFT outbound`.

## Format

Mỗi file trong `outputs/outbound/draft/` là một tin: người nhận mô tả bằng đoạn audience trong brief, không kèm danh sách contact, nội dung tin, lý do liên hệ lấy từ offer.

## Không làm

- Không `kanban_create`.
- Không sửa `book/`, `.hermes.md`, hay file não ngoài `learnings.md`.
- Không đăng, không gửi, không chi tiền.
