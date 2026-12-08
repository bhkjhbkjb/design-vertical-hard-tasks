# 中文垂直领域 Agent 评测任务设计

把专家真实工作中有难度的任务整理成六字段评测题，给出可核验的附件、来源和后续交互思路。

![六字段评测任务卡片，展示从真实工作场景和证据到人工审核的流程](assets/readme/hero.svg)

## 怎样形成一份任务

先确认真实工作场景，再核验完成任务所需的证据和附件。按定义选择领域分类，填入六字段任务记录。根据证据和确认进度标记状态。

| 状态 | 含义 |
| --- | --- |
| `DRAFT` | 已有可讨论的设计，仍需确认场景或核验材料。 |
| `READY` | 专家确认了真实场景，材料通过核验，可以提交人工审核。 |
| `BLOCKED` | 缺少不可替代的材料，或场景真实性无法支撑题目。 |

[任务记录模板](design-vertical-hard-tasks/assets/task-record.template.json) · [任务记录字段](design-vertical-hard-tasks/references/task-record-schema.md) · [领域分类法](design-vertical-hard-tasks/references/taxonomy.md) · [来源核验](design-vertical-hard-tasks/references/source-verification.md)

## 使用方式

```sh
git clone https://github.com/bhkjhbkjb/design-vertical-hard-tasks.git
```

将仓库内含 [`SKILL.md`](design-vertical-hard-tasks/SKILL.md) 的 `design-vertical-hard-tasks/` 文件夹加入你的 Agent Skills 目录。

> 把这项专家工作整理成六字段评测任务初稿，列出交付物、需要核验的附件，以及仍待专家确认的问题。

---

由 **Hreed** 维护。
