# Paper Launch Narrative

一个面向学术论文写作、修改、压缩与实验组织的 Codex skill。它把论文视为一场“学术发布会”：识别最有发表价值且有证据支持的优势，并围绕该优势组织主张、叙事和实验。

> [!IMPORTANT]
> 本仓库维护者仅完成了 Codex skill 的整理与封装，不是底层原则或原始文字的作者，也不主张其原创性。现有材料由用户提供，原作者与原始出处尚未确认。详情见 [NOTICE.md](NOTICE.md)。

## 使用方式

将本仓库克隆到 Codex skills 目录：

```bash
git clone https://github.com/hutoar/paper-launch-narrative.git ~/.codex/skills/paper-launch-narrative
```

在 Codex 中显式调用：

```text
$paper-launch-narrative 请重构这篇论文的核心叙事和实验组织。
```

skill 也允许在相关论文写作、修改和实验设计任务中被自动发现。

## 核心能力

- 识别最强、最稳健且最具区分度的可发表价值；
- 让标题、摘要、引言、实验与结论围绕同一证据链组织；
- 缩小不受证据支持的主张，选择更准确且公平的比较维度；
- 将实验从“结果仓库”重构为承担明确职责的论证工具；
- 在避免无意义自我削弱的同时，保留学术诚信、复现和适用边界所需的信息。

## 文件

- `SKILL.md`：skill 的完整指令；
- `agents/openai.yaml`：Codex 界面元数据与默认调用提示。

## 权利说明

本仓库没有附加开源许可证。仓库的公开可见性不等于授予对底层文字或原则的版权许可。若你知道原作者或原始出处，或认为相关内容需要更正署名、补充许可或移除，请提交 issue。
