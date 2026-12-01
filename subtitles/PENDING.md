# 字幕下载进度与待下载清单

- **已下载（5 个）**：总序号 `#1` – `#5`（详见 [state.json](./state.json)）
- **待下载（15 个）**：总序号 `#6` – `#20`

## 待下载视频列表（按总序号正序）

| 总序号 | 视频 ID | 视频标题 | 时长 | 发布时间 (UTC) | 视频链接 |
|---:|---|---|---:|---|---|
| 6 | `eGc_kvfyzPM` | 韦东奕卖教辅塌房，为什么大众总急着造神，又迫不及待地毁神？ | 33:26 | 2026-08-29 10:00:06 UTC | https://www.youtube.com/watch?v=eGc_kvfyzPM |
| 7 | `0QG5_WNMwzc` | 正确君万字解析中美机器人大战 ,机器人这一局，中国的赢面真挺大.. | 36:47 | 2026-09-06 11:00:06 UTC | https://www.youtube.com/watch?v=0QG5_WNMwzc |
| 8 | `zKtI6m-zDZ4` | AI开始自己造AI，中美差距可能彻底失控 | 33:04 | 2026-09-20 10:00:05 UTC | https://www.youtube.com/watch?v=zKtI6m-zDZ4 |
| 9 | `ncls0I1eKxw` | 中美稀土战争大转向 | 33:34 | 2026-09-27 11:00:23 UTC | https://www.youtube.com/watch?v=ncls0I1eKxw |
| 10 | `FtzrmeaoRK4` | 中国人为什么不消费？答案可能不是“没钱”那么简单 | 35:56 | 2026-10-04 09:43:12 UTC | https://www.youtube.com/watch?v=FtzrmeaoRK4 |
| 11 | `sIgnnD4Sb4E` | 国家资本主义：赚了算谁的，亏了谁买单？ | 32:48 | 2026-10-11 09:30:11 UTC | https://www.youtube.com/watch?v=sIgnnD4Sb4E |
| 12 | `c3XRTFcEBLE` | 为什么中国的富人，总在找退路？ | 34:24 | 2026-10-18 08:00:13 UTC | https://www.youtube.com/watch?v=c3XRTFcEBLE |
| 13 | `RRrW29ADZzY` | 东升西降，美国这次真的危险了？ | 34:31 | 2026-10-24 12:07:38 UTC | https://www.youtube.com/watch?v=RRrW29ADZzY |
| 14 | `q9E70MCSeuQ` | 中国抛美债，美国就完了？美国真正的债务危机在哪里 | 37:24 | 2026-11-01 09:00:27 UTC | https://www.youtube.com/watch?v=q9E70MCSeuQ |
| 15 | `aQLi9OuLd8U` | 钱都去哪了？中国金融系统的空转游戏 | 35:42 | 2026-11-07 10:00:29 UTC | https://www.youtube.com/watch?v=aQLi9OuLd8U |
| 16 | `WUDGdVei2GY` | 中国不缺钱，为什么风投却消失了？ | 38:08 | 2026-11-15 10:00:04 UTC | https://www.youtube.com/watch?v=WUDGdVei2GY |
| 17 | `kE5fQeNVEk8` | A股最深的问题，不是三千点 | 35:30 | 2026-11-21 08:30:40 UTC | https://www.youtube.com/watch?v=kE5fQeNVEk8 |
| 18 | `3p99wNA07Qw` | 黄仁勋下台又回归的背后，华盛顿的芯片路线大清洗 【正确君】 | 31:26 | 2026-11-22 09:44:00 UTC | https://www.youtube.com/watch?v=3p99wNA07Qw |
| 19 | `3fnROnJZPxE` | 邓小平为什么开放，习近平为什么收紧？看懂中国开倒车背后的权力账本 | 50:56 | 2026-11-28 11:00:26 UTC | https://www.youtube.com/watch?v=3fnROnJZPxE |
| 20 | `W7Q796aPHnQ` | 顺差不是成绩，顺差是国家白拿你的钱 | 40:44 | 2026-11-29 09:57:11 UTC | https://www.youtube.com/watch?v=W7Q796aPHnQ |

## 后续继续下载命令（自动跳过已完成项）

分批下载下一批（例如 `#6` – `#10`）：
```bash
python3 /Users/czhao6/.gemini/config/skills/youtube-channel-archiver/scripts/download_subtitles.py \
  --data "/Users/czhao6/record_docs/zhengquejun/channel_data.json" \
  --idx-range "6:10" \
  --batch-size 5 \
  --delay 8
```

或一次性下载全部剩余 15 个（带间隔）：
```bash
python3 /Users/czhao6/.gemini/config/skills/youtube-channel-archiver/scripts/download_subtitles.py \
  --data "/Users/czhao6/record_docs/zhengquejun/channel_data.json" \
  --idx-range "6:20" \
  --batch-size 15 \
  --delay 8
```
