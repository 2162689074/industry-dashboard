# 行业数据大屏 · Industry Dashboard

把 Excel、CSV、JSON 或表格数据交给 Codex，生成一张适合其业务的单页 HTML 大屏。技能根据实际字段选择构图、指标、配色和交互，并让主要业务主题在宽屏上一览可见。生成的 HTML 可以离线打开。

## 安装到 Codex

在 Codex 中发送以下消息。

```text
$skill-installer 安装 https://github.com/2162689074/industry-dashboard/tree/main/industry-dashboard
```

也可以在 GitHub 点击 **Code → Download ZIP**，解压后把里面的 `industry-dashboard` 技能文件夹放到个人技能目录。保留文件夹内的 `SKILL.md`、`agents/` 和 `references/`。

| 系统 | 个人技能目录 |
| --- | --- |
| macOS / Linux | `~/.agents/skills/` |
| Windows | `%USERPROFILE%\.agents\skills\` |

如果 Codex 没显示技能，重启后再试。[Codex 技能文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 生成大屏

附上数据文件，再发送下面这条消息。

```text
$industry-dashboard 把这份数据做成一张可离线打开的 HTML 大屏。
```

如需主屏覆盖每一列，可补充「主屏覆盖全部字段，在同一页保留可搜索的原始明细」。也可以附参考图或指定目标分辨率。

零售数据可以用渠道贡献图，制造数据可以用产线状态矩阵，物流数据可以用运单流向。具体构图取决于数据中实际存在的关系。
