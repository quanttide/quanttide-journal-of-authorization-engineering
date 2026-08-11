# ADR-0001：密码哈希升级 Argon2id

- 状态：已接受（2026-08-11 部署至生产，qtcloud-auth provider/v0.1.0-alpha.10）
- 决策者：果总（指令："升级 argon2，趁着没大规模上线用最新方案"）
- 实施：黎想 / 对话D

## 背景

qtcloud-auth 原使用 bcrypt（DefaultCost=10）做密码哈希。果总提出两条根本原则：

1. **尽可能选最安全的**：新系统没有历史包袱，所有技术选型都应选最新、最安全的方案（OWASP 密码存储指南首选为 Argon2id）。
2. **减少兼容历史包袱**：能承受的副作用（不影响现有部署选型）都可以接受。

## 决策

密码哈希从 bcrypt 升级为 **Argon2id**：

- 参数：m=64MiB / t=3 / p=2（OWASP 推荐），密钥 32 字节，盐 16 字节随机
- 编码：PHC 字符串 `$argon2id$v=19$m=65536,t=3,p=2$<salt>$<hash>`
- 校验：常数时间比较（`crypto/subtle.ConstantTimeCompare`）

实现：`qtcloud-auth/src/provider/internal/api/password.go`（golang.org/x/crypto/argon2，零新依赖）。

## 副作用评估（果总要求 AI 评估）

| 副作用 | 影响 | 处置 |
|--------|------|------|
| bcrypt 哈希不兼容（旧用户无法登录） | 仅 2 个存量用户（admin + 果总账号） | 生产删除重建（admin 由 EnsureAdmin 冷启动重建，果总账号重新注册） |
| 计算成本高于 bcrypt | 登录延迟约 +100ms（可接受） | 无 |
| 数据库/部署结构 | 无影响（哈希仅存于 users.PasswordHash 字段） | 无 |

结论：副作用极小，符合"减少兼容历史包袱"原则。

## 相关

- qtcloud-auth ROADMAP：P3 安全加固（与本 ADR 同批：JWT RS256 待升级）
- 果总原则首次以 ADR 形式沉淀："尽可能选最安全的"、"减少兼容历史包袱"
