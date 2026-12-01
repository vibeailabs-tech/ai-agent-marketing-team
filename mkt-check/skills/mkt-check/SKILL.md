---
name: mkt-check
description: Chấm claim, nguồn, offer, voice, format.
version: 0.1.0
metadata:
  hermes:
    tags: [marketing, kanban]
---

# Chấm một kênh

Dùng khi card ghim skill này. Không viết lại bài.

## Lượt chạy lại sau unblock

`kanban_show` rồi đọc comment mới nhất.

- Comment là `duyệt asset`: chép file trong `outputs/<kênh>/review/` sang `outputs/<kênh>/approved/`. `kanban_complete`. Dòng đầu: `APPROVED <kênh>`.
- Comment bắt đầu bằng `sửa`: không chấm lại. `kanban_complete`. Dòng đầu: `REVISE <kênh> <budget trên card> <một câu từ comment>`.
- Chưa có hai comment đó: đây là lượt chấm.

## Lượt chấm

1. `cd $HERMES_KANBAN_WORKSPACE`.
2. Đọc `brief.md`, nháp trong `outputs/<kênh>/draft/`, `references/rulings.md`, `references/learnings.md`, và đoạn voice của đúng kênh.
3. Mở URL mà nháp trích. URL không mở được thì mục nguồn trượt.
4. Ghi `outputs/<kênh>/check.md` với năm dòng, mỗi dòng `pass` hoặc `fail` và một câu:

- claim: mọi câu hứa có trong `brief.md` hoặc trong não. Câu không có nguồn là fail.
- nguồn: mỗi claim có đường file não hoặc URL đã mở được.
- offer: đúng offer trong brief, không thêm điều kiện.
- voice: đúng đoạn voice của kênh. File voice còn trống thì bỏ qua mục này và ghi `pass` với chú `voice chưa điền`.
- format: file nằm đúng `outputs/<kênh>/draft/`, đúng loại file skill kênh yêu cầu.

5. Thêm một dòng vào `references/learnings.md`: thắng nếu năm mục pass, trượt nếu có fail. Một câu, không transcript.
6. Kết thúc.

Thiếu fact trong não hoặc brief, không phải lỗi viết: `kanban_complete`, dòng đầu `ASK <kênh> <fact thiếu>`.

Có ít nhất một `fail` và body card ghi `budget:` lớn hơn 0: `kanban_complete`, dòng đầu `REVISE <kênh> <budget trừ 1> <một lỗi>`. Các lỗi còn lại nằm trong `check.md`.

Có `fail` và budget bằng 0: `kanban_complete`, dòng đầu `ASK <kênh> hết budget`.

Năm mục đều pass: chép nháp sang `outputs/<kênh>/review/`, rồi `kanban_block` với `kind` `needs_input` và reason `asset-gate:<kênh>`. Không complete ở lượt này.

## Không làm

- Không `kanban_create`.
- Không block lần hai với cùng reason `asset-gate:<kênh>`.
- Không sửa nháp trong `draft/`.
