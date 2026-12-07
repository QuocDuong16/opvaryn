# 0038 — CI gọn theo mô hình các project anh em

- **Ngày**: 2026-12-07
- **Trạng thái**: Accepted
- **Liên quan**: [0009](0009-deployment-topology-and-backup.md) (build ảnh trong CI, không push),
  `AGENTS.md` (quy ước CI và chính sách dependency)

## Bối cảnh

Các project `nian-*` trong cùng workspace (`nian-base`, `nian-home`, `nian-work`, `nian-id`,
`nian-observability`, `nian-vision`) đều dùng đúng một file `.github/workflows/ci.yml` với hai job:
`quality` chạy một lệnh `make quality-check`, và `compose` chỉ validate cấu hình rồi build ảnh —
không chạy dịch vụ, không push ảnh, không có workflow bảo mật riêng, không có Dependabot.

OPVARYN thì ngược lại: ba file workflow (`ci.yml`, `codeql.yml`, `dependency-review.yml`) cộng
`dependabot.yml`. Job integration vừa cài lại dependencies, vừa migrate, vừa chạy ba script smoke,
vừa build cả hai ảnh deploy; ngân sách đã phải nâng từ 20 lên 40 phút. Web được build hai lần
trong một PR (một lần ở `web-check`, một lần ở `smoke-demo-flows`). Bốn required check của ruleset
khớp đúng tên bốn job, nên mỗi lần đổi tên job còn phải đổi cả cấu hình GitHub.

## Quyết định

1. **Một file CI, hai job.** `quality` chạy `make quality-check`; `compose` chạy `make docker-config`
   và `make images-build` (build-only). Cả hai dùng chung action pin theo SHA như trước. Xóa job
   integration khỏi workflow; giữ nguyên các target smoke trong Makefile để người dùng chạy local.
2. **Xóa `codeql.yml`, `dependency-review.yml` và `dependabot.yml`.** Không còn quét CodeQL tự động,
   không còn chặn dependency/license tự động trên PR, không còn PR cập nhật dependency hằng tuần.
   Chính sách dependency permissive và báo lỗi bảo mật qua advisory vẫn giữ nguyên, nhưng được thực
   hiện bằng review của người có quyền commit. Các pin trong `mise.toml`, digest ảnh và action pin
   được cập nhật thủ công.
3. **Pin `shellcheck` trong `mise.toml`** để `actionlint` (nằm trong `quality-check`) có công cụ phụ
   thuộc ngay cả khi chạy qua mise shim.
4. **Đổi required check của ruleset `main protection` xuống còn tên của hai job mới**, trong cùng đợt
   với thay đổi workflow.

## Hệ quả

- CI nhẹ hơn và khớp với quy ước chung của workspace; một PR chỉ build web và ảnh deploy một lượt.
- Smoke test (kể cả bằng chứng crash/không áp dụng lại decision) không còn tự động chạy trên PR.
  Người tạo PR chạy `make smoke-api`, `make smoke-demo-flows`, `make smoke-restart` local khi thay
  đổi hành vi, và ghi rõ check nào đã chạy — các target này không bị xóa.
- Không còn cảnh báo tự động về lỗ hổng/license của dependency mới; rủi ro này được chấp nhận và
  cần review tay. Nếu sau này muốn khôi phục, thêm job/workflow riêng và cập nhật ruleset trong
  cùng một change — không hồi sinh nguyên job integration cũ.
- Required check cũ biến mất: nếu ruleset không được cập nhật cùng lúc, mọi PR bị kẹt ở trạng thái
  "Expected — waiting for status to be reported".
