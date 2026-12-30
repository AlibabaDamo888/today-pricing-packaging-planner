# today-pricing-packaging-planner

```yaml
skill: pricing-packaging-planner
repo: https://github.com/AlibabaDamo888/today-pricing-packaging-planner
for: Today (todayai.cn) local skill
category: marketing
what: "发布定价与打包：档位结构与命名、价值-价格对应、早鸟/发布优惠阶梯（要有真实截止理由）、测试价到正式价的升级路径、保证与退款条款。"
use_when:
  - "新品要定档位和价格"
  - "设计早鸟价/发布优惠"
  - "想清楚免费版和付费版的边界"
not_for:
  - "纯算成本毛利（用财务技能）"
  - "写销售页文案"
triggers:
  - "帮我设计定价档位"
  - "早鸟价怎么定"
  - "免费版给多少"
  - "发布优惠怎么做"
skill_path: ~/.today/skills/user/pricing-packaging-planner/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-pricing-packaging-planner.git ~/.today/skills/user/pricing-packaging-planner
commands:
  - "读 references/upstream-skill.md 的完整流程（aaron-he-zhu/aaron-marketing-skills）"
input: "产品、成本、目标人群与竞品价格"
output: "定价打包方案（档位、优惠阶梯、条款）"
runtime: "纯提示词"
upstream: https://github.com/aaron-he-zhu/aaron-marketing-skills
upstream_stars: "3330"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)（2026-12-28：3330 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-pricing-packaging-planner.git ~/.today/skills/user/pricing-packaging-planner
```

「帮我设计三档定价和早鸟优惠」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/ramp-benchmark.md
references/skill-contract.md
references/upstream-skill.md
```

## 致谢

- 上游：[aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
