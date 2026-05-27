# Moon 来源抽取规则

当需要从 `ME.skill`、访谈、截图、笔记或账号轨迹中抽取非隐私信息到 `MOON.skill` 时，使用这份规则。

## 目标

让 Moon 作为公开 IP 保持有用，同时移除私人身份、原始记忆和敏感自传内容。

## 抽取等级

### Level 1：安全公开

可以直接用于 Moon 公开输出：

- `Moon`
- `iMoonWander`
- `imoonwander@gmail.com`
- AI tools
- personal systems
- tiny experiments
- notes to output
- skills
- templates
- attention filters
- 公开视觉风格

### Level 2：抽象后公开

需要抽象后再使用：

- 个人阅读历史 -> thinking tools / learning systems
- 音乐偏好 -> 安静、电影感的审美
- 游戏偏好 -> 系统、收集、世界构建
- 社媒注意力 -> AI workflow 和产品实验雷达
- 笔记数量 -> 长期 note-to-output 实践
- 哲学学习 -> 清晰度和判断主题

### Level 3：默认私人

不要放进 Moon 公开输出：

- 真实私人账号链接
- 原始来源截图
- 跨平台精确历史
- 私人标识符
- 敏感心理判断
- 精确 MBTI / 人格假设
- 家庭、关系、创伤相关材料
- 私人笔记原文
- 私人浏览 / 登录状态

## 转换表

| 私人 / 具体材料 | Moon 公开形式 |
| --- | --- |
| 完整 `ME.skill` 画像 | 公开 IP 方向 |
| 个人账号档案 | 来源类别 |
| 长期私人笔记 | note-to-output 实验 |
| 精确媒体 / 游戏历史 | 审美和系统偏好 |
| MBTI 假设 | 工作风格：好奇、系统化、实验型 |
| 深层自我重构主题 | 构建个人系统 |
| 注意力克隆体 | 公开注意力过滤器 |
| 人生访谈 | 7-day public experiment log |

## 输出检查

最终输出前，问四个问题：

1. 这会暴露私人账号或身份链路吗？
2. 陌生人会因此知道敏感个人经历吗？
3. 这个结论在不展示私人证据时仍然有用吗？
4. 它能变成可复用 prompt、template、workflow 或 post 吗？

如果第 1 或第 2 个问题答案是 yes，抽象或移除。
