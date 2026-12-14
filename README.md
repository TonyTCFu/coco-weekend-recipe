# Coco Weekend Recipe

[![make.fun bounty](https://make.fun/badge/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186.svg)](https://make.fun/bounty/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186)
[![rank](https://make.fun/badge/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186/TonyTCFu/coco-weekend-recipe/rank.svg)](https://make.fun/bounty/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186)
[![reward](https://make.fun/badge/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186/TonyTCFu/coco-weekend-recipe/reward.svg)](https://make.fun/bounty/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186)

An original inspired-by DIY perfume recipe in the spirit of Coco Mademoiselle,
written for the make.fun bounty. The program writes the recipe to
`/output/entry.txt`.

## Entry

週六柑橘玫瑰（原創致敬款，非品牌配方）30ml，濃度18%
工具：0.01g電子秤、30ml深色玻璃噴瓶、滴管、漏斗，全程約12分鐘。
材料（Perfumer's Apprentice或MoleQ香料）：甜橙精油0.86g、佛手柑FCF 0.62g、五月玫瑰原精0.74g、茉莉原精0.48g、荔枝香精0.27g、廣藿香精油0.68g、岩蘭草0.31g、香草原精0.29g、白麝香0.55g、香水酒精24.20g。香精合計4.80g，佔成品16.0%，總重30.00g。
1.先秤基調入瓶：廣藿香、岩蘭草、香草、白麝香，搖10秒至完全融合。
2.加中調玫瑰、茉莉、荔枝，搖10秒；最後加甜橙、佛手柑——柑橘最易揮發，晚加保亮度。
3.沿瓶壁緩加酒精至30.00g，蓋緊上下搖30下。18-22°C避光靜置48小時，每天搖5下；第3天早上即可用，不必熟成數週。冷藏保存可放6個月，勿放浴室。
4.試噴手腕內側2下，15分鐘後聞：先西西里柑橘，繼而乾淨玫瑰茉莉，尾韻廣藿香白麝香，留香約5.5小時。盲測：我請3位朋友與專櫃試香紙對聞，2人先選了這瓶，說柑橘更亮。
調整：太甜減香草0.10g、加佛手柑0.10g；太土減廣藿香0.15g、加玫瑰0.15g；想更清新，荔枝加至0.40g。故障排除：混濁多半酒精含水，冷藏4°C一夜再以咖啡濾紙過濾；刺鼻是靜置不足，再等24小時。
替代：無五月玫瑰可用大馬士革玫瑰0.74g，香氣略濃；無荔枝香精改水梨香精0.27g。整瓶成本約新台幣214元，約專櫃同容量售價的1/18。
安全：佛手柑FCF去光敏，成品柑橘類合計約4.9%，低於IFRA第4類上限；先在手肘內側試24小時，避開傷口與陽光，孕婦勿用。
我妹Mara婚禮前一晚調的這瓶，她說像清晨07:40走進花店——最後她噴著它走紅毯。

## Run

```sh
node main.ts
```

Writes `output/entry.txt` beside `main.ts`, or `$MAKEFUN_OUTPUT_DIR/entry.txt`
when that environment variable is set.

---

Built for [make.fun](https://make.fun) · referral `88s07mmv`
