# FinAnalysis · 跨境支付业务风险研究

海外买家让关联公司代付样品费。手上只有一份授权书，先查什么？

这是一个中文 Codex 技能。它从一笔交易入手，理清谁买、谁交付、谁欠谁的钱，再找出最能区分几种解释的记录。以上面的代付为例，授权书可以解释为什么由关联公司付款。要判断这笔样品费是否已付清，还要把实际到账和卖方冲减的应收款对上。

[下载 V1 安装包](https://github.com/RaphanusL/FinAnalysis/releases/download/v1.0.0/cross-border-payment-risk-research-v1.zip) · [查看技能正文](cross-border-payment-risk-research/SKILL.md) · [证据辨别与小样本方法](cross-border-payment-risk-research/references/evidence.md) · [公开研究选读](cross-border-payment-risk-research/references/sources.md)

## 安装到 Codex

1. 下载上面的安装包，将它解压到项目的 `.agents/skills/` 下。如果已经下载了仓库源码，直接复制其中的 `cross-border-payment-risk-research` 文件夹即可。遇到同名目录时先核对版本。
2. 确认文件路径为 `.agents/skills/cross-border-payment-risk-research/SKILL.md`。若解压时多了一层带版本号的目录，将里面的技能文件夹移到 `skills` 下。
3. 在该项目新开对话，选择「跨境支付业务风险研究」，或输入下面的示例。找不到技能时，检查目录和读取权限，再重启 Codex。

```text
$cross-border-payment-risk-research 海外买家让关联公司代付样品费，只有一份授权书，先查什么？
```

如需在各项目中使用，可改装到个人目录 `$HOME/.agents/skills/`。两处选一处即可。无需另装脚本或数据库。查证最新公开资料时需要联网。

## 怎么问

| 你想了解什么 | 可以这样问 |
| --- | --- |
| 只有一句业务描述 | 我们给海外餐厅远程调试咖啡机，按解决故障收费。跨境收款有什么风险？ |
| 想比较两种收费方式 | 如果改成按月待命收费，最值得看的履约记录会有什么不同？ |
| 手头资料有限 | 只有经销商月结表，最多能抽两笔。先别追问，告诉我怎么选、能判断到哪一步。 |

遇到影响判断的缺口，技能会先问一到三个问题。可以直接回答“不知道”，也可以补充一笔实际业务的脱敏细节。例如“客户说修好才算，返工不另收费，售后主管每月发一张确认表”。新事实会用来重新判断先查哪一步。

## 使用边界

只提供脱敏事实，避免提交姓名、账号、完整原件或商业秘密。结果用于业务风险研究，不能代替法律意见、机构准入或交易放行决定。
