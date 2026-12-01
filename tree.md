# Cây thư mục

Ký hiệu:

- **[B]** thiếu thì Hermes không cài hoặc lộ secret
- **[D]** Hermes vẫn chạy nếu thiếu, hệ thống này cần
- **[K]** chỉ khi bật tính năng đó
- **[H]** Hermes tự tạo, không viết tay, không commit
- **[C]** chép từ repo lúc deploy

Distribution chỉ mang `distribution.yaml`, `SOUL.md`, `config.yaml`, `skills/`, và `cron/jobs.json` nếu có. Bản này không có cron. Workspace, `.env`, não, và script dựng lúc deploy.

## Repo hệ thống

Không cài bằng `hermes profile install`.

```text
mkt-system/
├── README.md                              [D] trỏ về bộ thiết kế này
├── workspace-template/                    [D] card init chép vào campaigns/<slug>/
│   ├── .hermes.md                         [D]
│   ├── brief.md                           [D] file trống, init ghi đè
│   ├── book/.gitkeep                      [D]
│   └── outputs/
│       └── <kênh>/
│           ├── draft/                     [D]
│           ├── review/                    [D]
│           └── approved/                  [D]
├── shared-skills/company-brain/           [D] chép ra /srv. Cả não đọc được. Chỉ learnings.md ghi được
│   ├── SKILL.md                           [B] thứ tự đọc: rulings, learnings, rồi file việc cần
│   └── references/
│       ├── rulings.md                     [D]
│       ├── audience.md                    [D]
│       ├── product-and-offer.md           [D]
│       ├── positioning.md                 [D]
│       ├── voice.md                      [D]
│       ├── decisions.md                   [D]
│       └── learnings.md                   [D] file não duy nhất agent được ghi
└── deploy/
    ├── default-kanban.yaml                [D] mảnh merge vào config của default
    └── new-campaign-parent.sh             [D] tạo /srv/hermes/mkt/campaigns nếu chưa có
```

`learnings.md` nằm trong não, cùng sáu file kia, để mọi campaign đọc. Card check và card eval thêm một dòng. Mỗi campaign có `proposed-rulings.md` riêng khi người đưa lệnh cấm mới.

## Repo distribution

Bảy repo, cùng một khung. `mkt-check` có ba skill. Các repo kia có một skill.

```text
mkt-orchestrator/
├── distribution.yaml                      [B] name, version 0.1.0
├── .gitignore                             [B] loại .env, auth.json, memories, sessions, state.db*, logs, cron/*
├── SOUL.md                                [D]
├── config.yaml                            [D] toolset Telegram, memory.write_approval
├── README.md                              [D]
└── skills/mkt-plan/SKILL.md               [B]

mkt-check/
├── distribution.yaml                      [B]
├── .gitignore                             [B]
├── SOUL.md                                [D]
├── config.yaml                            [D] toolset cli, terminal.backend, external_dirs
├── README.md                              [D]
└── skills/
    ├── mkt-campaign-init/SKILL.md         [B]
    ├── mkt-check/SKILL.md                 [B]
    └── mkt-learning/SKILL.md              [B]

mkt-content/   mkt-paid/   mkt-email/   mkt-seo/   mkt-outbound/
├── distribution.yaml                      [B]
├── .gitignore                             [B]
├── SOUL.md                                [D]
├── config.yaml                            [D]
├── README.md                              [D]
└── skills/<tên-skill>/SKILL.md            [B]
```

`env_requires` của orchestrator: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USERS`, `TELEGRAM_HOME_CHANNEL`. Worker không yêu cầu biến Telegram. Key model điền trong `.env` trên server theo provider đang dùng, không ghim tên biến vào spec khi VPS chưa chốt provider.

## Server sau khi cài

```text
~/.hermes/                                          # default, gateway + dispatcher
├── config.yaml                                     [C] merge mảnh kanban, giữ model cũ
├── .env                                            [H] chmod 600
├── kanban.db                                       [H] một board
├── skills/                                         [H] bundled, opt-out lúc deploy
└── profiles/
    ├── mkt-orchestrator/                           # + .env bot Telegram [B]
    ├── mkt-check/
    ├── mkt-content/
    ├── mkt-paid/
    ├── mkt-email/
    ├── mkt-seo/
    └── mkt-outbound/

/srv/hermes/company/shared-skills/company-brain/    [C] đọc
└── references/learnings.md                         [C] ghi được
/srv/hermes/mkt/campaigns/                          [C] thư mục cha
└── <slug>/                                         [H] do card init tạo
    ├── .hermes.md                                  [C]
    ├── brief.md                                    [H]
    ├── book/                                       [C] người bỏ asset đã chốt
    ├── proposed-rulings.md                         [H] khi có lệnh cấm mới
    └── outputs/<kênh>/{draft,review,approved}/     [H]
```

Não và `/srv/hermes/mkt` nằm ngoài `~/.hermes`, nên backup Hermes home không gồm chúng. Backup riêng hai đường này.

Gateway dưới systemd cần `sudo loginctl enable-linger <user>`. Không có session bus thì dispatcher không spawn worker.

Trước khi giao campaign đầu: `hermes kanban list` và `hermes -p mkt-orchestrator kanban list` phải ra cùng một board.

## Trong folder này

Cây trên đã được viết thành file: `mkt-system/` và bảy thư mục distribution. Đó là bản để duyệt, chưa phải repo git, chưa cài.

Sau khi duyệt:

1. Đẩy GitHub.
2. Trên VPS: cài profile, opt-out bundled skill, merge khóa kanban vào `default`, chép não và mẫu workspace, tạo thư mục campaign cha, điền `.env`.
3. Chạy một campaign một kênh `content` đến `outputs/content/approved/` rồi mới mở khóa MCP.
