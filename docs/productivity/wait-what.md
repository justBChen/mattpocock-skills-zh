## 它做什么

你没看懂一条消息时，就输入 `wait-what`。[智能体](https://www.aihero.dev/ai-coding-dictionary/agent)（agent）随后把刚说过的话重新讲一遍：补上你缺的背景，用平实的语言写，用你项目 `GLOSSARY.md` 里的词汇。

这个技能只有三行。这是设计，不是没写完的草稿。针对啰嗦的技能通常败在自己写得太长。一个四百行的简洁技能，[模型](https://www.aihero.dev/ai-coding-dictionary/model)照样啰嗦，因为模型模仿的是技能的篇幅，不是它的要求。这一个只有一个精准的引导词，别的什么都没有。

## 什么时候用它

你输入 `/wait-what` 来调用。智能体不会自己去用它，也不应该。只有你知道自己是什么时候开始跟不上的。

一发现自己在扫读就用它。比如智能体开始用它自造的术语、一句话塞五个缩写、解释一个你从没见过前提的决定。它修的是你已经身处其中的对话。想让这些术语根本不出现，用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，它会提前建立共享语言。

## 名字就是机制

引导词是 **wait**（等一下）。"简洁点"是对智能体输出的指令，模型的服从方式是砍词，把你落得更远。**Wait** 说的是*你*的状态。它表示你在这里听不懂了。听到"简短点"的智能体会写出砍掉内容的碎句。听到"等等，我跟不上了"的智能体会退回去重新解释。

这个差别就是整个技能。流行的治啰嗦方案都在给*输出*起名：`/tldr`、`/no-fluff`、`/talk-normal`。模型会矫枉过正，写出的碎句更短，但没有更清楚。给*听的人*起名，是一次把两半都要了：更少的词，**加上**你缺的背景。

技能里写的是重讲**那个内容**，不是"上一条消息"。让你掉队的东西通常比一个段落大，所以往回退多远由智能体决定。

## 它接入你已有的语言

正文复用你全局 `CLAUDE.md` 和项目 `GLOSSARY.md` 里已有的引导词。语域按 ASD-STE100 简易技术英语来定。通用语言提供名词。技能、`CLAUDE.md` 和 `GLOSSARY.md` 用的是同一批[词元](https://www.aihero.dev/ai-coding-dictionary/token)（token），所以调用它不是一条新指令，而是提醒智能体一条它已经答应过的指令。

如果你没有 `GLOSSARY.md`（也没有一个 `GLOSSARY-MAP.md` 为当前语境指向一份），技能照样能用。你损失的只是领域词汇那一半。

## 它在起作用的信号

- 重讲的版本**更短也更清楚**，不是更短更生硬。
- 它补上了你缺的前提，而不是只删词。
- 项目名词替换掉了自造词。你 `GLOSSARY.md` 里的术语回来了。
- 你可以连着用两次，它不会退化成惜字如金。

## 它在整个体系里的位置

`wait-what` 可以在任何时点、任何对话、任何其他技能内部使用。它是事后修一条消息。真正的解法是提前商定一套共享语言，那就是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)：一场边跑 [domain-modeling](https://aihero.dev/skills-domain-modeling) 边进行的[盘问](https://www.aihero.dev/ai-coding-dictionary/grilling)会话，把你们双方用的词记进你的 `GLOSSARY.md`。拿不准当下该用哪个技能时，[ask-matt](https://aihero.dev/skills-ask-matt) 帮你分流。
