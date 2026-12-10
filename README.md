# EviM 评测结果同步

本仓库用于两台服务器交换评测结果，并保留统一汇总报告的版本记录。

- [当前 B1 汇总 Word](docs/EviM_三组底座实验与统一资源开销_手动调整基础版_补充B1实时视觉.docx)
- [上一版 PDF（未包含 2026 年 12 月 10 日 B1 文档更新）](docs/EviM_三组底座实验与统一资源开销_封尾计时修订版_新增评测数据_20261123.pdf)
- [报告日期与文件校验值](docs/report_manifest.json)
- [已安排评测及状态定义](docs/evaluation_status.json)
- [服务器1本次结果快照](results/server1/latest.json)

## 本次更新：2026年12月10日

C5、C6 的全量 StreamingBench 非 PO 评测已同步到当前 B1 Word 报告。两组均使用 4250 题固定题单、729→365→183 对齐前端，仅使用物理 GPU3。

- C5 尝试 4250/4250 题，成功 4248 题，答对 2678 题，固定分母准确率 63.01%，17 任务宏平均 62.42%。实时视觉、多源理解、上下文理解宏平均分别为 78.28%、39.90%、42.93%。
- C6 尝试 4250/4250 题，成功 4248 题，答对 2687 题，固定分母准确率 63.22%，17 任务宏平均 62.63%。实时视觉、多源理解、上下文理解宏平均分别为 79.16%、39.60%、41.60%。
- 两组失败题均为 `sample_332_4` 和 `sample_332_5`，原因是官方视频 DECORD 解码失败，按固定分母计错。
- C5 平均总耗时 50.947 秒、成功题平均问后耗时 1.861 秒、TTFT 1.786 秒，allocated/reserved 峰值为 17.626/18.789 GiB。
- C6 平均总耗时 54.802 秒、成功题平均问后耗时 1.947 秒、TTFT 1.878 秒，allocated/reserved 峰值为 17.955/19.504 GiB。

C3(新提示词)的全量 OVOBench 文字摘要提示词消融也已记录，完成 3035/3035 题，答对 1659 题，微平均准确率 54.662%，12 任务等权宏平均 58.114%，平均总耗时 27.915 秒，峰值 allocated 显存约 17.77 GiB。

当前 S1 只包含 B1 实时视觉 2500 题，已尝试 59/2500 题。S2 没有待完成评测。B3、C1、C4 未安排 StreamingBench。C5、C6、C7 的全量 StreamingBench 非 PO 结果已完成并记录在状态文件中。

准确率先算各子任务，再对任务等权平均。固定分母中的失败题按错计入。耗时按成功问题逐问平均，StreamingBench 全量结果包含题后清理。

## 两台服务器如何同步

首次获取：

```bash
git clone git@github.com:Camellia-zsc/evaluation-handoff.git
cd evaluation-handoff
```

每次更新前执行 `git pull --rebase`。服务器1维护 `results/server1/`，服务器2维护 `results/server2/`。结果至少记录实验编号、底座或配置、数据集、固定题单与分母、已完成或排队状态、分任务正确数、准确率与资源统计口径。

```bash
git pull --rebase
# 服务器1写入自己的结果；服务器2将 server1 改为 server2。
git add results/server1/
git commit -m "Update server1 evaluation results"
git push origin main
```

汇总报告统一放在 `docs/`。先拉取两台服务器的最新结果，再由一台服务器更新 Word、PDF 及 `report_manifest.json` 并提交。Word 是二进制文件，不同时编辑后自动合并。服务器2后续成绩按现有 C5/C6 等编号填写，不复用或重命名其他实验编号。

S1/S2 只表示明确安排且尚未完成的评测，不是成绩，也不参与平均。缺数据不代表已经安排。A 组未安排的任务标为未安排，范围不完整的总分标为未覆盖全量，未开展的独立资源测量标为未测，未支持和未采集分别保留其含义。`latest.json` 是本次提交的核验快照，B1 的排队配置另见 `results/server1/pending_b1_streamingbench_rt_20261127.json`。
