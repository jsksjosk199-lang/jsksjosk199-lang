# Open-source tools for subtitles and developer docs

I build tools for video editors, translators and people who maintain software documentation.

## Try two examples in your browser · 两个免安装示例

- **[Caption Pace · 整理自动字幕](https://jsksjosk199-lang.github.io/caption-pace/zh/youtube-subtitle-cleaner/)**  「等云散开。」只说了一遍，却在字幕里出现三次。看 6 行变成 3 行，再恢复 `00:00:04.000` 那一行，展开「检查时间轴和读速」，看看只停留 10 毫秒的字幕会怎样。[English demo](https://jsksjosk199-lang.github.io/caption-pace/youtube-subtitle-cleaner/)
- **[Readme Replay · Check a command’s output](https://jsksjosk199-lang.github.io/readme-replay/#try-output)**  The sample prints `ready`, but the count is missing. Add `total=3` on the next line to make both checks pass. The preview compares text locally without running any command. [中文试用](https://jsksjosk199-lang.github.io/readme-replay/?lang=zh#try-output)

## [Caption Pace](https://github.com/jsksjosk199-lang/caption-pace)

YouTube auto-captions often carry the previous line into the next cue. [Try the six-line example](https://jsksjosk199-lang.github.io/caption-pace/youtube-subtitle-cleaner/) to turn it into three lines of dialogue, review each cut and download a transcript. Everything runs in your browser.

[**Clean subtitles**](https://jsksjosk199-lang.github.io/caption-pace/youtube-subtitle-cleaner/) · [**Check timing**](https://jsksjosk199-lang.github.io/caption-pace/?example=video) · [**中文去重工具**](https://jsksjosk199-lang.github.io/caption-pace/zh/youtube-subtitle-cleaner/) · [Source code](https://github.com/jsksjosk199-lang/caption-pace)

[![Rolling captions before and after cleanup](https://raw.githubusercontent.com/jsksjosk199-lang/caption-pace/main/site/cleaner-card.png)](https://jsksjosk199-lang.github.io/caption-pace/youtube-subtitle-cleaner/)

[Discuss a project / 提交合作需求](https://github.com/jsksjosk199-lang/jsksjosk199-lang/issues/new?template=collaboration.yml) · [中文介绍](#中文介绍)

## More tools

| Project | What it helps you do | Start here |
| --- | --- | --- |
| **[Readme Replay](https://github.com/jsksjosk199-lang/readme-replay)** | Replay a reviewed quickstart at pinned Git commits. In Bash Handbook, `echo now` and `echo $now` both exited 0. Only the second printed the time. | [Real example](https://github.com/jsksjosk199-lang/readme-replay/blob/main/docs/field-test.md#a-one-character-documentation-fix) · [Installation report](https://github.com/jsksjosk199-lang/readme-replay/issues/1#issuecomment-7475410220) |
| **[Artifact Acceptance](https://github.com/jsksjosk199-lang/artifact-acceptance)** | Verify promised deliverables, file contents and transfer integrity against a repeatable contract. | [Interactive demo](https://jsksjosk199-lang.github.io/artifact-acceptance/) · [Starter contract](https://jsksjosk199-lang.github.io/artifact-acceptance/contract.html) |
| **[Voiceprint to Skill](https://github.com/jsksjosk199-lang/voiceprint-to-skill)** | Turn your own or authorized writing samples into reusable writing rules and Agent Skills. | [Synthetic sample](https://github.com/jsksjosk199-lang/voiceprint-to-skill/blob/main/examples/authorized-sample.md) · [Customization services](https://github.com/jsksjosk199-lang/voiceprint-to-skill#代做服务) |
| **[HoldTalk](https://github.com/jsksjosk199-lang/holdtalk)** | Windows push-to-talk input using the upstream SenseVoice model; local recognition by default. | [English guide](https://github.com/jsksjosk199-lang/holdtalk/blob/main/README.en.md) · [Model and license notices](https://github.com/jsksjosk199-lang/holdtalk/blob/main/NOTICE.md) |

I also maintain [Subtitle Bridge](https://github.com/jsksjosk199-lang/subtitle-bridge) for localized subtitle alignment, [Image Review Packet](https://github.com/jsksjosk199-lang/image-review-packet) for offline image review and [Release Docs Check](https://github.com/jsksjosk199-lang/release-docs-check) for local documentation links. [Browse ten handoff and review skills by task](https://jsksjosk199-lang.github.io/artifact-acceptance/skills.html).

## Work with me

| A problem you have | A small pilot we can discuss |
| --- | --- |
| Repetitive writing or content work | A reusable Skill based on authorized samples, with evaluation examples and usage notes |
| Subtitle delivery needs a second review | A local audit, configurable check thresholds, and a readable report |
| AI deliverables are difficult to verify | File acceptance criteria, automated checks, and a rerunnable handoff receipt |
| README instructions fail after changes | One reviewed quickstart check, passing/failing evidence, and a proposed CI integration |

[Describe your use case](https://github.com/jsksjosk199-lang/jsksjosk199-lang/issues/new?template=collaboration.yml). An inquiry is not an order or a promise of availability, price or timeline. Share only a public or synthetic example; keep credentials, unpublished client files and personal information out of GitHub Issues. Each open-source project remains available under its own license.

---

## 中文介绍

我做了 [Caption Pace](https://github.com/jsksjosk199-lang/caption-pace)，让做视频的人在本机整理字幕。可以先[用三句台词试试自动去重](https://jsksjosk199-lang.github.io/caption-pace/zh/youtube-subtitle-cleaner/)，再[对照视频检查字幕重叠](https://jsksjosk199-lang.github.io/caption-pace/zh/?example=video)。

如果你常给别人交文件，可以[按任务查找 10 个开源验收工具](https://jsksjosk199-lang.github.io/artifact-acceptance/skills-zh.html)，比如检查 PPT 的可编辑对象、Word 里遗留的批注，或两份字幕的时间偏移。另有 [Word / WPS 月报分页修复](https://github.com/jsksjosk199-lang/docx-pagebreak-skill) 和 [EOVS 比赛复盘](https://github.com/jsksjosk199-lang/eovs-retro-skill)，两个项目都附带合成案例。

- **写作 Skill 定制**　 从自有或已授权的语料提炼写作规则，提供 Skill、使用说明及独立试写。
- **视频字幕处理**　 检查 SRT/WebVTT 的读速、重叠和时间结构，生成可审阅的报告。可直接[试用中文检查器](https://jsksjosk199-lang.github.io/caption-pace/zh/)。
- **文件交付验收**　 自定义文件和数据交付标准，用自动检查与凭证确认交付。
- **技术文档与自动化**　 将可信 README 示例变成可复现的测试和持续检查。

欢迎[提交项目合作需求](https://github.com/jsksjosk199-lang/jsksjosk199-lang/issues/new?template=collaboration.yml)，请简述现有流程和期望交付。公开 Issue 里只放可公开的示例，具体范围、报价和时间另行沟通。
