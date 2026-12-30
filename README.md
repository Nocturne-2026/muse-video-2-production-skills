# Muse Video 2 Production Skills

Two agent skills that fill gaps we hit in real AI short-drama production with
**Muse Video 2** — and couldn't find anywhere on GitHub:

- Character consistency has hard-gate skills. **Scene consistency didn't.**
- Generation and QA have skills. **What happens after you publish didn't.**

Both skills are plain Markdown (no scripts, nothing runs on install), written
as hard rules and checklists rather than vague advice, and distilled from
actual production failures — a bedroom whose bedding changed color because
the *scene plate itself* was wrong, and a first release whose completion
rate nobody could explain because no data was ever pulled on schedule.

## Skills

### `scene-consistency`

Locked master plates and reverse-angle empty plates per location, a drift
registry (layout / light / prop colors / forbidden changes), a reference
contract (scene plate always passed, always last in the reference order,
one locked set across all episodes), plate-upgrade discipline, and
side-by-side cross-shot QA.

### `publishing-review`

Pre-publish version/spec verification (specs checked against the platform's
current creator page, never from memory), a publish log, backend data pulls
at 24h / 72h / 7d, retention-curve drop-point analysis mapped back to
timestamps, and a one-page review whose fixes (max 3) are carried into the
next episode's production checklist.

## Install

Copy the skill folder(s) into your agent's skills directory, e.g.:

```bash
cp -r skills/scene-consistency  <your-skills-dir>/
cp -r skills/publishing-review  <your-skills-dir>/
```

Works with any agent that reads `SKILL.md`-style skills (Muse, Claude Code,
and compatible runtimes). The rules assume a reference-image-driven video
workflow; they were built and tested against Muse Video 2 but the scene
contract applies to any reference-driven video model.

## 中文说明

为 Muse Video 2 的 AI 短剧生产补两个 GitHub 上找不到的缺口技能，纯 Markdown、
零脚本，全部是硬规矩和检查表，来自真实生产翻车经验：

- **scene-consistency（场景一致性）**：场景定稿母图 + 反打空镜、可漂移项登记
  （布局/光向/色温/道具颜色/禁改项）、生成引用合同（场景图必传、排参考序列
  最后、跨集只用同一套定稿图）、换版纪律、跨镜并排比对验收。
- **publishing-review（发布与数据复盘）**：发布前版本与规格核对（规格以发布
  当天平台页面为准）、发布登记、发布后 24h/72h/7d 三个节点拉后台数据、
  完播曲线流失点对回时间戳归因、一页复盘且改进项（≤3 条）必须落进下一条
  的制作清单。

安装：把 `skills/` 下的文件夹拷进你的 Agent 技能目录即可。

## License

MIT — see [LICENSE](LICENSE).
