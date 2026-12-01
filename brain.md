# Não công ty

Mọi worker đọc não trước khi viết. Ghi lại sau vòng chạy. Đây là nội dung nội bộ: chỉ công ty có, không lấy từ web.

Skill `company-brain` nằm ở `/srv/hermes/company/shared-skills/company-brain`. Profile có `file` nạp qua `skills.external_dirs`. Orchestrator không nạp, vì profile đó không đọc file.

## Knowledge

| File | Việc | Ai ghi |
|---|---|---|
| `references/rulings.md` | Lệnh cấm. Đọc trước mọi file khác | Người. Agent chỉ đề xuất ở `proposed-rulings.md` của campaign |
| `references/audience.md` | Ai là khách, ai không phải | Người |
| `references/product-and-offer.md` | Offer, lời hứa, điều không làm | Người |
| `references/positioning.md` | Khác đối thủ ở đâu | Người |
| `references/voice.md` | Giọng của từng kênh | Người |
| `references/decisions.md` | Lựa chọn đã khóa, ngày và lý do | Người |
| `references/learnings.md` | Cái đã chạy, thắng hoặc trượt | Agent thêm một dòng sau vòng check, và khi người eval |

Thứ tự đọc: rulings, learnings, rồi chỉ file việc này cần.

`rulings.md` còn một bản rút trong `.hermes.md` của campaign, nên lệnh cấm có mặt mọi lượt dù worker quên mở skill.

Năm file đầu chỉ người sửa. Quyền trên đĩa: thư mục references chỉ đọc, riêng `learnings.md` user Hermes ghi được. `skills.write_approval` không chặn tool `file`.

Một dòng learning:

```text
YYYY-MM-DD · <kênh> · <thắng|trượt|generic|sai-fact> · <một câu> · card <id>
```

## Data

Số không chép vào Knowledge. Số nằm ở tool gốc.

| Nguồn | Chỗ ở | Agent làm gì |
|---|---|---|
| ads | tài khoản quảng cáo | `mkt-paid` đọc qua MCP khi có credential. Không bật, không sửa ngân sách |
| web | analytics | `mkt-seo` và `mkt-content` đọc. Không publish |
| CRM | hệ CRM | `mkt-outbound` đọc contact. Không gửi tin |
| test | kết quả test ở tool gốc | trích một số kèm tên nguồn khi card đòi |
| warehouse | một MCP query | mọi worker cần số thì query ở đây, không mở từng tool |

Connector là `mcp_servers` trong `config.yaml` của đúng profile, chỉ tool đọc, có `spend_limit` nếu server tính phí. Bản 0.1.0 chưa khai server nào.

## Harness

Harness là cấu hình Hermes bọc model, không phải một chương trình riêng.

| Lớp | Chỗ trong Hermes |
|---|---|
| skills | Workflow ghim trên card. Não là skill `company-brain`, mở khi cần |
| tools | Worker: `file`, `terminal`, `skills`, `web` trên nền tảng `cli`. Orchestrator trên Telegram: `kanban`, `clarify`, `memory`, `skills` |
| connectors | MCP đọc, để trống đến khi có credential |
| memory | `MEMORY.md` của orchestrator, log giữa các lần chat. Não không để ở đây |
| control | Budget sửa 2 vòng. Cổng plan, cổng asset. Không có tool đăng, gửi, chi tiền. `kanban.review_dispatch: false` |
| window | `.hermes.md` của campaign, body card, handoff card cha, skill đã ghim, và file não skill vừa mở |

## Cửa sổ một card

Worker không thấy cả công ty. Lượt này thấy:

1. Lệnh cấm ngắn trong `.hermes.md`.
2. Body card: đường ra, budget, lỗi cần sửa nếu là vòng sửa.
3. Handoff card cha.
4. Skill kênh đã ghim, và các file não skill đó mở.
