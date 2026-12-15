# 管理后台页面设计

## 工作方式

1. 确定任务、使用角色、业务对象、权限、数据来源、操作后果和交付范围。按需求决定提供设计建议、交互方案、可运行示例或代码改动。仅在缺失信息会改变关键行为时追问。
2. 对照[网页设计基础](../foundations/guide.md)和当前项目同类页面。先确定内容顺序、主动作、组件来源、视觉取值和关键状态，再开始实现。
3. 选一篇页面参考，再按需要补充交互模式。已接入组件库时，用[组件索引](../components/map.md)核对项目已有实现。没有合适组件时参考[原生控件指南](../foundations/native-forms.md)。
4. 保留本次明确需求和项目已采用的规范。局部例外只在适用页面生效。仅在没有明确约束时使用文档里的示例方案。
5. 实现后按[交付检查](delivery-checklist.md)验证。只报告实际完成的检查，说明模拟数据、真实接入及未验证的部分。

## 输出可复查的判断

涉及编辑时，明确进入方式、保存时机、退出路径和重开后的数据。标出哪些行为来自需求、哪些是设计建议。若请求交付实现，再按可执行条件复查。仅有页面截图时，不能把推测的后台保存行为当作设计前提。

## 页面类型

| 主要任务 | 参考 |
| --- | --- |
| 查找、比较、批量处理一组记录 | [列表页](pages/list-page.md) |
| 填写后统一创建或更新一条记录 | [新建和编辑](pages/form-page.md) |
| 单独维护已存在对象的设置 | [配置表单](pages/configuration-form.md) |
| 查看对象属性及关联记录 | [详情页](pages/detail-page.md) |
| 判断整体情况，定位异常 | [概览和看板](pages/dashboard-home.md) |
| 在同一对象下切换多个业务模块 | [工作区导航](pages/workspace-navigation.md) |
| 调整内容或配置并观察效果 | [编辑与预览](pages/preview-settings.md) |

## 常用交互

- [导航与页面容器](patterns/page-shell.md)
- [筛选与工具栏](patterns/filter-toolbar.md)
- [加载、空结果、错误和权限](patterns/page-states.md)
- [弹窗、抽屉与确认](patterns/overlay-dialogs.md)
- [导入、导出、上传和下载](patterns/file-io.md)
- [指标卡和图表](patterns/metric-cards.md)
