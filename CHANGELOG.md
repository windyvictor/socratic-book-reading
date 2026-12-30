# 修订记录

日常使用不需要读这个文件。

## 2.0.0（2026-12-30）

- 技能由 `socratic-reading` 改名为 `socratic-book-reading`，从名字就能看出是读书用的。
- 适用范围限定为书籍，包括章节、段落和教材。不再处理其他长篇材料。
- 相邻技能的旧名 `paper-deep-reading` 改为 `research-paper-reading`。
- 改正主文件里两处错误的章节指引：精读一本书对应 `adler-model.md` 的 §三、§四，主题阅读对应 §五。
- 维护说明从主文件移到这里。阅读流程、追问模板和参考附件没有改动。

## 1.0.0

首个独立版本。

## 维护说明

修改本技能时使用 `evals/round2-cases.json` 和 `evals/trigger_queries.json`，检查正常任务、材料不足和相邻任务的边界。案例设计不等于实测通过；评测时记录实际输出与失败项。
