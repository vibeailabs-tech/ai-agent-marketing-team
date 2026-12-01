# Agent

Bảy profile marketing cộng với `default` giữ process. Tên profile là assignee trên card.

Worker Kanban chạy nền tảng `cli` và được Hermes thêm tool `kanban_*` lúc spawn. Orchestrator bật toolset `kanban` cho Telegram để tạo card từ chat. `delegate_task` không dùng trong luồng này: việc phải sống qua restart và dừng được để người duyệt, nên đi bằng card.

Model để trống trong spec. Lúc cài mới điền tên model của VPS. `hermes profile update` giữ `config.yaml` trên server, nên đổi model sau này là lệnh `hermes -p <tên> model`, không trông chờ file distribution đè lên.

## default

Sứ mệnh: chạy gateway và dispatcher. Không nhận việc marketing.

Không cài skill marketing. Không có bot thứ hai trong bản này. Người nhắn bot marketing thì vào `mkt-orchestrator`.

Khóa merge vào `~/.hermes/config.yaml`, không thay cả file vì file đó đang giữ model của máy:

```yaml
kanban:
  review_dispatch: false
  dispatch_in_gateway: true
  dispatch_profiles:
    - mkt-check
    - mkt-content
    - mkt-paid
    - mkt-email
    - mkt-seo
    - mkt-outbound
  default_workdir: /srv/hermes/mkt/campaigns
```

`mkt-orchestrator` không nằm trong `dispatch_profiles`. Card giao nhầm cho orchestrator sẽ không được spawn.

`review_dispatch: false` vì cổng duyệt là người và profile `mkt-check`. Bật cờ này thì Hermes nạp skill review code `sdlc-review`.

## mkt-orchestrator

Sứ mệnh: đọc yêu cầu, hỏi chỗ thiếu, giữ plan, tạo card đúng lúc. Không viết bài, không đọc file campaign, không query số.

Người dùng: team marketing, allowlist Telegram. Một bot. Home channel là chat nhận báo card.

Mức tự chủ: L0 trong chat, L1 ở chỗ tạo card. Không có use case L3.

SOUL.md chỉ có danh tính và giọng. Luật tạo card nằm trong skill `mkt-plan`.

- Identity: điều phối campaign marketing.
- Style: tiếng Việt, ngắn, hỏi từng chỗ thiếu.
- Avoid: không bịa offer, không hứa đã đăng, không nhận câu `duyệt` trần.
- Defaults: chưa đủ plan thì chưa tạo card.

Skill: `mkt-plan`. Mô tả trong frontmatter không quá 60 ký tự. Trigger là mọi tin nhắn marketing. Đầu ra là plan trong chat hoặc card Kanban. Tool: `kanban_create`, `kanban_comment`, `kanban_unblock`, `kanban_complete`, `clarify`.

Toolset Telegram: `kanban`, `clarify`, `memory`, `skills`. Gỡ `terminal`, `file`, `web`. Không MCP.

Memory bật, `memory.write_approval: true`. Memory chỉ nhớ cách người thích bị hỏi và slug đang mở. Fact thương hiệu không ghi vào `MEMORY.md`.

Không cron. Không webhook.

## mkt-check

Sứ mệnh: ghi brief ra đĩa, chấm nháp, ghi learning khi người yêu cầu. Không viết bài kênh.

Ba skill, card ghim đúng một skill:

| Skill | Việc | Đầu ra |
|---|---|---|
| `mkt-campaign-init` | Tạo thư mục slug từ mẫu, ghi `brief.md` | `INIT <slug>` |
| `mkt-check` | Chấm claim, nguồn, offer, voice, format | `REVISE`, `ASK`, hoặc block `asset-gate` |
| `mkt-learning` | Ghi một dòng người đã nói | `learnings.md` hoặc `proposed-rulings.md` |

Toolset `cli`: `file`, `terminal`, `skills`. Có `web` để đối chiếu URL mà nháp đã trích. Không MCP ở bản này. Không memory.

Model khác model của specialist vừa viết bản đó.

Terminal: `backend: docker` khi container thấy được `/srv/hermes/mkt` và thư mục skill. Nếu container không thấy hai đường này thì backend local, cwd không thay cho workspace của card. Worker vẫn `cd $HERMES_KANBAN_WORKSPACE`.

`approvals.mode: smart`, `cron_mode: deny`, `unattended_mode: deny`. `skills.write_approval: true`.

## Năm specialist

Cùng một hợp đồng. Khác skill, khác MCP sau này, và khác file đầu ra.

Sứ mệnh: đọc brief và book, viết đúng một kênh vào `outputs/<kênh>/draft/`. Sửa đúng lỗi checker ghi, không viết lại cả bài khi vòng sau chỉ trượt một mục.

| Profile | Skill | Kênh | MCP sau này, chỉ đọc |
|---|---|---|---|
| `mkt-content` | `mkt-content` | Bài, social, landing copy | CMS |
| `mkt-paid` | `mkt-paid` | Quảng cáo | Ads, không có lệnh bật chi tiêu |
| `mkt-email` | `mkt-email` | Email và lifecycle | Công cụ gửi mail, không có lệnh send |
| `mkt-seo` | `mkt-seo` | Trang và cụm từ | Analytics, Search Console |
| `mkt-outbound` | `mkt-outbound` | Tin outbound | CRM |

Toolset `cli`: `file`, `terminal`, `skills`, `web`. Không memory. Không `kanban` trong config: tool Kanban tự có lúc dispatcher spawn. Skill cấm `kanban_create`. Worker không tự mở vòng sửa.

`skills.external_dirs` trỏ não công ty. `skills.write_approval: true`.

Terminal và approvals giống `mkt-check`.

SOUL.md của từng profile: một câu kênh, tiếng Việt, không thêm claim ngoài brief và não. Giọng kênh đọc từ `voice.md` trong não, không nhét vào SOUL.

## Não dùng chung

Skill `company-brain` không thuộc profile nào. Nằm ở `/srv/hermes/company/shared-skills/company-brain`. Các profile có `file` nạp qua `skills.external_dirs`. Orchestrator không nạp.

User chạy Hermes chỉ có quyền đọc trên thư mục này. `skills.write_approval` chỉ chặn tool sửa skill. Tool `file` và `terminal` vẫn ghi được nếu hệ điều hành cho phép, nên quyền đọc là lớp chặn thật.

## Cài distribution

Mỗi profile marketing là một repo, cài bằng `hermes profile install`. Distribution mang `distribution.yaml`, `SOUL.md`, `config.yaml`, `skills/`. Không mang `.env`, workspace, não, script.

`mkt-orchestrator` không có `cron/jobs.json` trong bản này.

Sau khi cài, `hermes -p <tên> skills opt-out` cho cả bảy profile. `hermes update` vẫn gieo bundled skill vào mọi profile.

`.env` điền trên VPS, chmod 600. Orchestrator cần `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USERS`, `TELEGRAM_HOME_CHANNEL`. Worker không có bot token.
