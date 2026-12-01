# mkt-system

Repo hệ thống. Không cài bằng `hermes profile install`.

Não công ty là `shared-skills/company-brain/`: bảy file Knowledge. Lúc deploy, chép cả thư mục sang `/srv/hermes/company/shared-skills/company-brain/`.

Quyền: user Hermes đọc được cả não. Chỉ `references/learnings.md` ghi được. Năm file knowledge kia và `rulings.md` để chỉ đọc.

Chép `workspace-template/` sang `/srv/hermes/mkt/workspace-template/`.

`deploy/default-kanban.yaml` là mảnh merge vào `~/.hermes/config.yaml` của profile `default`. Không thay cả file.

Rồi chạy `deploy/new-campaign-parent.sh`.
