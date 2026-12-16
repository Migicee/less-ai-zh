# less-ai-zh

简体中文去 AI 感的写作 skill，不限领域。公众号长文、X 短帖、口播脚本、教程测评、工作邮件、科普叙事，都用同一套规则：保住信息，按说话的顺序讲。

它管的是正文：少一点套话、机械排比和翻译腔，把压缩的表达展开，把话按说话的顺序讲。数字、条件、作者的犹豫和立场都得留住，不许为了显得具体去编经历和数据。

爆款标题不在它的管辖范围。悬念、反问、数字、情绪，该用就用，不因为正文要自然，就把标题改成平淡的摘要。

## 实测：朱雀检测对比

作者自己测的一次。2026-12-15，同一篇公众号文章，按这套规则改写了一次，改前改后各测一遍朱雀 AI 检测。

改前：人工特征 0%，疑似 AI 70.25%，AI 特征 29.75%。

![改前：朱雀检测人工特征 0%](assets/zhuque-before.png)

改后：人工特征 100%，疑似 AI 0%，AI 特征 0%。

![改后：朱雀检测人工特征 100%](assets/zhuque-after.png)

两张截图下方有检测次数：今日剩余 15 次变成 14 次，中间就测了这两次，没有反复改到过为止。

这只是一次自测，不代表每篇文章改完都这样，检测工具的判断也会随版本更新变化。改完对不对，自己测一下就知道。

## 里面有什么

- `skills/less-ai-zh/SKILL.md`：主规则。什么时候改、改到什么程度、哪些信息不能丢。
- `skills/less-ai-zh/references/human-rewrite-patterns.md`：真人改写实例里提炼的讲法。
- `skills/less-ai-zh/references/medical-voice-notes.md`：领域经验示例，面向普通读者的医疗科普口吻。其他领域照此格式单独补充。
- `skills/less-ai-zh/references/eval-cases.md`：回归测试案例，改规则后拿它验一遍有没有越界。
- `skills/less-ai-zh/references/real-voice-calibration.md`：用户指出某段有 AI 味时，怎么局部改，不动已经认可的部分。
- `skills/less-ai-zh/references/chinese-expression.md`：句长、否定、主动表达和“的、地、得”的细则。
- `skills/less-ai-zh/references/examples.md`：对照示例，只演示措辞取舍。

## 怎么用

一行命令装：

```bash
npx skills add Migicee/less-ai-zh
```

装完对 AI 说“去 AI 味”“说人话”“自然一点”，或者指出哪段太工整，它就会按这套规则处理。也可以只标问题不改，或者要求深度重写。默认是直接给一版完整成稿。

不想用命令的话，手动也行：把 `skills/less-ai-zh` 整个文件夹放进你的 skills 目录，效果一样。

## 一句提醒

skill 用久了也会变成限制。规则写的是昨天的判断，文章是今天的。读原文在前，对清单在后；已经自然的段落，就别为了展示修改量再动它。
