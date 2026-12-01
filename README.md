# Hệ thống marketing agent trên Hermes

Một repo git. `mkt-system/` và bảy thư mục profile nằm cùng gốc. Chưa cài lên VPS.

Đối chiếu với docs trong bản Hermes đang cài trên máy này, ngày 01/12/2026: Context Files, Skills, Persistent Memory, Kanban, MCP, Profile Distributions.

Mức tự chủ là L1. Agent soạn nháp và ghi file trong thư mục campaign. Agent không gửi email, không đăng bài, không trả lời khách, không chi tiền quảng cáo.

## Đọc theo thứ tự

| File | Nội dung |
|---|---|
| [flow.md](flow.md) | Một campaign đi từ plan đến bản chờ người đăng |
| [agents.md](agents.md) | Bảy profile marketing và vai của `default` |
| [brain.md](brain.md) | Não công ty, số liệu, cửa sổ ngữ cảnh |
| [tree.md](tree.md) | Cây repo nguồn và cây VPS sau khi cài |

## Hình dạng

Não là nội dung nội bộ. Mọi worker đọc nó trước khi viết, và ghi lại vào `learnings.md` sau vòng chạy.

```text
Não công ty
├── Knowledge    rulings, audience, offer, positioning, voice, decisions, learnings
└── Data         ads, web, CRM, test ở tool gốc · warehouse để query
        │ đọc trước
        ▼
Harness          skill, tool, connector, memory, budget, cửa sổ của card
        │
        ▼
mkt-orchestrator          hỏi, giữ plan, tạo card
        │ duyệt plan xong mới có card
        ▼
brief.md + campaign book
        │
        ├── content
        ├── paid
        ├── email / lifecycle
        ├── seo
        └── outbound          cùng một brief, mỗi kênh một workflow
        │
        ▼
loop                     tạo hoặc sửa → check → sửa đúng lỗi, hoặc hỏi, hoặc chờ người
        │
        ▼
outputs/                 nháp + báo cáo check
        │ ghi lại learnings
        ▼
Người                    duyệt plan · duyệt asset · tự đăng / gửi / chi tiền · eval
```

`default` không phải agent marketing. Gateway và dispatcher chạy ở đó. Board dùng chung là `~/.hermes/kanban.db`.

## Quyết định cần gật

1. Bảy profile marketing. Tách profile vì Hermes gắn tool và MCP vào profile, không gắn vào skill. Gộp một profile thì kênh nào cũng có tool của kênh kia.
2. `default` chỉ giữ gateway, dispatcher, và các khóa `kanban.*`. Cửa chat marketing là `mkt-orchestrator`.
3. Worker có `terminal` vì lifecycle Kanban bảo worker `cd` vào workspace bằng tool đó. `mkt-orchestrator` không có `terminal`, `file`, `web`.
4. Check là profile riêng, model khác profile vừa viết. `kanban.review_dispatch: false`, không dùng skill review code `sdlc-review`.
5. Budget sửa mặc định là 2 vòng cho mỗi kênh, sau bản nháp đầu. Hết vòng hoặc thiếu fact thì hỏi người. Vòng sửa là card mới, vì cùng một card block lại cùng một lý do hai lần sẽ bị đưa sang triage.
6. Ba cổng của người là ba câu khác nhau: duyệt plan, duyệt asset, và việc đăng / gửi / chi tiền. Cổng thứ ba không có card agent.
7. Bảy file Knowledge nằm trong skill `company-brain`. `rulings.md` rút gọn cũng nằm trong `.hermes.md` của campaign. `learnings.md` là file não duy nhất agent được ghi. `MEMORY.md` của Hermes chỉ bật ở orchestrator, không phải não.
8. Connector CRM, CMS, ads, email, analytics, warehouse là MCP đọc, cắm khi có credential. Bản này chưa khai server nào. Tool ghi hoặc tool chi tiền không cài.
9. Thư mục cha `/srv/hermes/mkt/campaigns` có sẵn lúc deploy. Card khởi tạo do `mkt-check` tạo thư mục `campaigns/<slug>/` rồi các card kênh mới trỏ `dir:` vào đó.

## File nguồn

| Thư mục | Việc |
|---|---|
| `mkt-system/` | Não, mẫu campaign, mảnh kanban của `default`, script tạo thư mục cha |
| `mkt-orchestrator/` | Skill `mkt-plan` |
| `mkt-check/` | `mkt-campaign-init`, `mkt-check`, `mkt-learning` |
| `mkt-content/`, `mkt-paid/`, `mkt-email/`, `mkt-seo/`, `mkt-outbound/` | Một skill workflow cho mỗi kênh |

## Repo

Hermes chỉ cài distribution khi `distribution.yaml` nằm ở gốc nguồn. Repo này có tám gốc như vậy, nên không cài bằng URL của cả repo.

Sau khi clone trên VPS:

```bash
hermes profile install ./mkt-orchestrator --name mkt-orchestrator
hermes profile install ./mkt-check --name mkt-check
hermes profile install ./mkt-content --name mkt-content
hermes profile install ./mkt-paid --name mkt-paid
hermes profile install ./mkt-email --name mkt-email
hermes profile install ./mkt-seo --name mkt-seo
hermes profile install ./mkt-outbound --name mkt-outbound
```

`mkt-system/` không cài bằng lệnh đó. Chép não và mẫu workspace theo `mkt-system/README.md`.

Không commit `.env`, `auth.json`, hay key. Mỗi profile đã có `.gitignore` riêng cho file Hermes sinh ra lúc chạy.

## Ngoài phạm vi của bản này

- Nội dung rubric viết bài, giọng thương hiệu, danh sách claim. Não là khung file trống, điền khi có khách.
- Đo token và chọn tên model. Spec chỉ ghi slot: orchestrator mạnh, specialist trung bình, checker khác model của người viết.
- Cron định kỳ. Chưa có lịch social tuần hay audit tháng. Thêm sau khi một campaign tay chạy đến `outputs/<kênh>/approved/`.
- Cài lên VPS. Làm sau khi repo đã có trên git.
