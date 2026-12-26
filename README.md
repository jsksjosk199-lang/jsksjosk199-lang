# Will the first command in your README work?

I build [Readme Replay](https://github.com/jsksjosk199-lang/readme-replay) to check documentation before a release. Pick an example, review the commands and compare the output at two Git commits.

[**Check your README in the browser**](https://jsksjosk199-lang.github.io/readme-replay/inspect/) · [**中文免安装试用**](https://jsksjosk199-lang.github.io/readme-replay/inspect/?lang=zh) · [Source](https://github.com/jsksjosk199-lang/readme-replay) · [Work with me](#work-with-me)

The browser finds blocks locally without executing code. In this example, a formatting hint hides `npm test` from the CLI selector. [Remove the hint](https://jsksjosk199-lang.github.io/readme-replay/inspect/?case=labels) and both commands become selectable.

[![Readme Replay shows a skipped npm test block and a selectable npm run docs block. The example opens in your browser.](https://raw.githubusercontent.com/jsksjosk199-lang/readme-replay/f9d301e35602396f739c31bc478553f24a9e8418/docs/inspect/preview-en.png)](https://jsksjosk199-lang.github.io/readme-replay/inspect/)

**为什么值得查？** [这条真实命令](https://github.com/jsksjosk199-lang/readme-replay/blob/main/docs/field-test.md#a-one-character-documentation-fix)修复前后都返回 0，但旧版只打印单词 `now`。加上 `$`，才输出当前时间。网页可以先定位示例，审核可信项目后再用命令行验证输出。

[Independent CLI test](https://github.com/jsksjosk199-lang/readme-replay/issues/1#issuecomment-7475410220) · [One real CI run](https://github.com/jsksjosk199-lang/runfilm/actions/runs/51595479585) · [Try two revisions](https://jsksjosk199-lang.github.io/readme-replay/inspect/?case=moved) · [Report a result](https://github.com/jsksjosk199-lang/readme-replay/issues/new?template=field-test.yml)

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

For a README pilot, bring one public example and the result you expect. A useful first deliverable is a proposed CI check with one passing run and one controlled failure. [See a sample handoff](https://github.com/jsksjosk199-lang/readme-replay/blob/main/docs/quickstart-ci-pilot.md).

**合作方向**　文档测试与 CI 接入、字幕质量检查、基于授权文本的写作 Skill、文件交付验收。先说哪一步容易出错、什么结果算通过，再商量范围、报价和时间。

[**Discuss a project · 提交合作需求**](https://github.com/jsksjosk199-lang/jsksjosk199-lang/issues/new?template=collaboration.yml)

This form is public. Please use a synthetic example or a public link. 请勿公开客户材料、联系方式、日志或密钥。
