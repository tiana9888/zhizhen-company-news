# 智诊科技企业动态 Skill

版本：0.1.1（2026-12-16）

面向智诊科技官方公众号和官网的企业动态写作技能，支持企业新闻、荣誉认证、签约合作、融资、模型评测、产品发布、展会活动、项目成果等内容。

## 安装（Codex，macOS/Linux）

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/tiana9888/zhizhen-company-news.git ~/.codex/skills/zhizhen-company-news
```

如目标目录已有本地版本，请先备份并核对差异，不要直接覆盖未提交的本地修改。若目录已经是本仓库的 Git 克隆，可在确认工作区干净后运行 `git -C ~/.codex/skills/zhizhen-company-news pull --ff-only` 更新。重新打开 Codex 后，可尝试使用 `$zhizhen-company-news` 调用。

## 使用示例

> 请用 $zhizhen-company-news，根据我提供的可公开材料写一篇智诊科技企业荣誉新闻稿，突出具体成果、权威背书和重点句。

本技能只负责写作及送审建议，不自动发布文章。涉及企业数据、证书、评测及客户案例时，应核实最新事实及公开权限。如可用，可联动智诊对外审核 Skill；未安装该技能时按现有证据自查并说明限制。

## 文件结构

- `SKILL.md`：核心写作规则。
- `agents/openai.yaml`：技能展示和调用配置。
- `CHANGELOG.md`：版本记录。

公开仓库仅提供技能规则及安装说明，不包含内部证据材料或账号凭据。使用者须自行取得必要的品牌资料和发布授权。
