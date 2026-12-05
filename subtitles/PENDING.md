# 字幕下载进度与待下载清单

- **已下载（20 / 21）**：总序号 `#1` – `#20`（详见 [state.json](./state.json)）
- **待下载（1）**：总序号 `#21`

## 待下载视频列表

| 总序号 | 视频 ID | 视频标题 | 时长 | 发布时间 (UTC) | 视频链接 |
|---:|---|---|---:|---|---|
| 21 | `rIJeUOfQt8Y` | 强推数字人民币，国家到底图什么？ | 37:47 | 2026-12-05 09:00:30 UTC | https://www.youtube.com/watch?v=rIJeUOfQt8Y |

## 下载新视频字幕命令

```bash
python3 /Users/czhao6/.gemini/config/skills/youtube-channel-archiver/scripts/download_subtitles.py \
  --data "/Users/czhao6/record_docs/zhengquejun/channel_data.json" \
  --idx-range "21:21" \
  --batch-size 5 \
  --delay 8
```
