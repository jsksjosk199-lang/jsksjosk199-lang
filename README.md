# Does your README still work?

I build [Readme Replay](https://github.com/jsksjosk199-lang/readme-replay) to test documentation at two Git commits. A program can report success while printing the wrong answer.

[**Try an output check →**](https://jsksjosk199-lang.github.io/readme-replay/try/) · [**中文免安装体验**](https://jsksjosk199-lang.github.io/readme-replay/try/?lang=zh) · [Check your README](https://jsksjosk199-lang.github.io/readme-replay/inspect/?case=blank) · [Work with me](#work-with-me)

A search for `ready` matches `already`. The browser preview shows the difference between finding a word inside a line and matching the complete line. No commands run and nothing is uploaded.

[![A check for ready accepts already when it only looks for a substring. The complete line check fails.](https://raw.githubusercontent.com/jsksjosk199-lang/jsksjosk199-lang/main/assets/readme-replay-output.png)](https://jsksjosk199-lang.github.io/readme-replay/try/)

**[Download the stable CLI](https://github.com/jsksjosk199-lang/readme-replay/releases/latest)** · [Find a skipped command](https://jsksjosk199-lang.github.io/readme-replay/inspect/?case=labels) · [检查自己的 README](https://jsksjosk199-lang.github.io/readme-replay/inspect/?lang=zh&case=blank)

**[Stashpad v0.9.1](https://github.com/laaielichter/Stashpad/releases/tag/v0.9.1)** shipped the updated Chinese quick start. Both guides had three commands. Step 2 said `stashpad connect` in English and `stashpad setup` in Chinese. [Compare the two versions](https://jsksjosk199-lang.github.io/readme-replay/#translations) · [粘贴两份命令，找出第一处差异](https://jsksjosk199-lang.github.io/readme-replay/?lang=zh#translations). The [release notes](https://github.com/laaielichter/Stashpad/blob/1503842f93ab4137de0ad7aae6c5dea19d54f047/CHANGELOG.md#L10-L11) credit my Codex-assisted translation and client test notes.

**Three passes, one missing test.** [Compare two reports](https://jsksjosk199-lang.github.io/readme-replay/node-test-summary/?case=pilot). An unrelated test hid a skipped inventory check. The [NEXUS SDK guide](https://github.com/zorsimovic/nexusagent-sdk/blob/9a571fc2a902c142bd3f97b3a5d5fd572dc39843/examples/stock-watch/PILOT.md#L19-L29) credits the experiment and shows how its own local verifier checks each required case.

**在 README 里选不到命令？** [试试这个例子](https://jsksjosk199-lang.github.io/readme-replay/inspect/?lang=zh&case=inline)，把行内命令改成代码块，就能选中第 4 行。RepoReady 维护者用自己的文档提出建议，随后[复试并确认改动有效](https://github.com/jsksjosk199-lang/readme-replay/issues/2#issuecomment-8194658274)。两次网页试用都有 AI 辅助。

[Independent CLI test](https://github.com/jsksjosk199-lang/readme-replay/issues/1#issuecomment-7475410220) · [CI in action](https://github.com/jsksjosk199-lang/runfilm/actions/runs/51595479585) · [Report a result](https://github.com/jsksjosk199-lang/readme-replay/issues/new?template=field-test.yml) · [Star Readme Replay if it helped](https://github.com/jsksjosk199-lang/readme-replay)

## More tools · 其他作品

| Project | Try it in your browser | 中文入口 |
| --- | --- | --- |
| [Caption Pace](https://github.com/jsksjosk199-lang/caption-pace) | [Clean rolling captions and keep intentional repeats](https://jsksjosk199-lang.github.io/caption-pace/youtube-subtitle-cleaner/?example=batch) | [字幕去重与对照](https://jsksjosk199-lang.github.io/caption-pace/zh/youtube-subtitle-cleaner/?example=batch) |
| [Runfilm](https://github.com/jsksjosk199-lang/runfilm) | [Find the edit made after the last test](https://jsksjosk199-lang.github.io/runfilm/challenge.html?lang=en) | [从操作记录找出漏测改动](https://jsksjosk199-lang.github.io/runfilm/challenge.html?lang=zh) |
| [DeckSieve](https://github.com/jsksjosk199-lang/pptx-sieve) | [Find large images by slide](https://jsksjosk199-lang.github.io/pptx-sieve/?lang=en) | [定位让 PPT 变大的图片](https://jsksjosk199-lang.github.io/pptx-sieve/?lang=zh) |

<details>
<summary>Writing, file checks and experiments · 写作、交付与实验</summary>

- [Voiceprint to Skill](https://github.com/jsksjosk199-lang/voiceprint-to-skill) turns authorized writing samples into editing rules. [Try a fictional brief · 虚构试写](https://github.com/jsksjosk199-lang/voiceprint-to-skill/blob/main/examples/print-studio.md) · [Free on Agensi · 免费版](https://www.agensi.io/skills/writing-style-guide-from-your-own-samples)
- [Artifact Acceptance](https://jsksjosk199-lang.github.io/artifact-acceptance/) checks deliverables against a file contract. [按任务找验收工具](https://jsksjosk199-lang.github.io/artifact-acceptance/skills-zh.html)
- [Tapspool](https://jsksjosk199-lang.github.io/tapspool/) makes clickable walkthroughs from screenshots.
- [HoldTalk](https://github.com/jsksjosk199-lang/holdtalk) · [中文月报分页](https://github.com/jsksjosk199-lang/docx-pagebreak-skill) · [EOVS 复盘](https://github.com/jsksjosk199-lang/eovs-retro-skill)
- [开机日 · 园区漫游](https://jsksjosk199-lang.github.io/mediastorm-campus/) 是非官方的影视飓风同人游戏。

</details>

## Work with me

For a README pilot, share one public command, the platform and the result you expect. We can start with a proposed CI check, a passing run and a controlled failure. [See a sample handoff](https://github.com/jsksjosk199-lang/readme-replay/blob/main/docs/quickstart-ci-pilot.md).

**合作方向**　文档测试与 CI 接入、字幕质量检查、基于授权文本的写作 Skill、文件交付验收。先说哪一步容易出错、什么结果算通过，再商量范围、报价和时间。

[**Discuss a project · 提交合作需求**](https://github.com/jsksjosk199-lang/jsksjosk199-lang/issues/new?template=collaboration.yml)

This form is public. Please use a synthetic example or a public link. 请勿公开客户材料、联系方式、日志或密钥。

### Merged contributions · 已合并的贡献

I used OpenAI Codex to prepare and test these changes.

- **Package versions** · [Celerity’s install command](https://github.com/marius-bughiu/Celerity/issues/768) worked on .NET 10 and failed on .NET 8 and 9 with `NU1202`. [The maintainer merged the fix](https://github.com/marius-bughiu/Celerity/pull/775). 按项目目标版本选包后，分别在 .NET 8、9、10 上复测 README、入门指南和网页里的安装命令，9 组离线构建全部通过。
- **Environment settings** · [Compose Env Trace](https://github.com/gamail767yo-a11y/compose-env-trace/pull/15) now isolates its quickstart test from four shell variables. [变量设为空也曾触发失败，修复后 81 种组合都通过](https://github.com/gamail767yo-a11y/compose-env-trace/pull/15#issuecomment-8218511610)。
- **Expected output** · [RTK](https://github.com/prozak/rtk/commit/4415ade81c124aeaacb4f136fe5db90d2a093f9c) shows a Java rewrite from `name == null` to `null == name`. The example query finds two matches before the rewrite and zero after. [我用 Readme Replay 复跑了示例](https://github.com/prozak/rtk/pull/316)，逐条核对 5 条断言和最后的成功提示。
