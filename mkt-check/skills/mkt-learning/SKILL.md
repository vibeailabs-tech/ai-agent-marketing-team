---
name: mkt-learning
description: Ghi một dòng learning hoặc đề xuất cấm.
version: 0.1.0
metadata:
  hermes:
    tags: [marketing, kanban]
---

# Ghi điều người vừa nói

Dùng khi card ghim skill này.

1. `kanban_show`. Body có nguyên câu của người, kênh, và loại `generic` hoặc `sai-fact`.
2. Nếu người đưa một lệnh cấm mới: tạo `proposed-rulings.md` trong thư mục campaign nếu chưa có, thêm một dòng `YYYY-MM-DD · <câu cấm> · card <id>`. Không sửa `.hermes.md`. Không sửa `references/rulings.md`.
3. Nếu là generic hoặc sai fact: thêm một dòng vào `/srv/hermes/company/shared-skills/company-brain/references/learnings.md`:

```text
YYYY-MM-DD · <kênh> · <generic|sai-fact> · <một câu> · card <id>
```

Không ghi transcript. Không ghi key. Không bịa fact thay vào chỗ thiếu.

4. `kanban_complete`. Dòng đầu: `LEARN <kênh>`.
