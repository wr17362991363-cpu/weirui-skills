# UI 验收

检查后台列表、表单、详情、弹窗和加载状态，给出简短、可复查的修改建议。可提供截图、HTML、检查记录或允许查看的测试页面。

## 快速使用

将完整的 `ui-review/` 放入工具支持的技能目录。如使用项目级 `.agents/skills/`，入口为 `.agents/skills/ui-review/SKILL.md`。也可以直接指定[入口文件](SKILL.md)。

> 请检查这张列表页截图，重点看筛选区、按钮主次和表格对齐。只反馈画面里有证据的问题，并说明具体改法。

## 文件说明

| 用途 | 文档 |
| --- | --- |
| 判断页面是否符合要求 | [验收规则](references/review-rules.md) |
| 检查已登录的测试页面 | [网页验收流程](references/browser-review.md) |
| 输出结果 | [验收报告模板](templates/report-template.md) |
| 把一个问题整理成案例 | [新增案例流程](references/add-example.md)和[案例模板](templates/case-template.md) |

## 案例

- [列表页](examples/list-page/example-list-page-review.md)展示如何描述筛选、加载和悬停反馈。
- [表单页](examples/form-page/example-form-page-review.md)展示如何说明字段分组和按钮间距。
- [通用问题](examples/common/simple-report-example.md)展示如何说明弹窗可见范围和操作主次。

案例采用虚构场景。项目已有明确规范时以项目为准。只在用户明确要求时新增案例，先移除真实身份、项目路径和业务数据。
