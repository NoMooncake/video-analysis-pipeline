# Video Analysis Pipeline — 爆款视频拆解工作流

> **Hermes Agent Skill** — 给一个视频链接，自动完成下载、拆解分析、生成报告、发布到飞书云文档的全流程。

## ✨ 功能

- 支持 **B站、抖音、快手、小红书、微博、视频号** 等平台的视频链接
- 自动下载视频（yt-dlp + 平台 API 双引擎）
- Whisper 本地语音转写 + 多帧视觉分析
- 输出结构化 Markdown 报告：基本信息 → 结构拆解 → 内容归因 → 六维评分 → 可迁移结构 → 标签
- 自动发布到飞书云文档并插入封面图

## 📦 依赖 Skills

本 pipeline 编排以下 Hermes Skills：

| Skill | 用途 |
|-------|------|
| [video-parser](https://github.com/NoMooncake/video-parser) | 视频下载与解析 |
| [lingyi-wx-video-decomposer-exp](https://github.com/NoMooncake/lingyi-wx-video-decomposer-exp) | 视频号爆款拆解分析 |
| lark-cli（飞书 CLI） | 云文档创建与内容写入 |

## 🚀 安装

```bash
# 克隆到 Hermes skills 目录
cd ~/.hermes/skills/productivity
git clone https://github.com/NoMooncake/video-analysis-pipeline.git
```

确保依赖 skills 已安装：
```bash
# video-parser
git clone https://github.com/NoMooncake/video-parser.git ~/.hermes/skills/video-parser

# lingyi-wx-video-decomposer-exp
git clone https://github.com/NoMooncake/lingyi-wx-video-decomposer-exp.git ~/.hermes/skills/lingyi-wx-video-decomposer-exp
```

## 📖 使用方式

在 Hermes Agent 中直接说：

```
拆一下这个爆款视频，整理成飞书云文档发我：https://www.douyin.com/video/xxx
```

```
分析这个视频，写报告发飞书：https://b23.tv/xxxx
```

```
帮我拆解视频链接，输出飞书文档：https://www.xiaohongshu.com/explore/xxx
```

## 🔄 执行流程

```
视频链接 → 下载视频 → Whisper转写 + 抽帧 → 视觉分析 → 生成报告
→ 结构验证 → 远端完整性检查 → 创建飞书文档 → 插入图片 → 交付
```

1. **下载** — `url_to_local_video.py`，支持 yt-dlp + Bilibili API 双通道
2. **分析** — `analyze_local_video.py`，Whisper 转写 + ffprobe 元数据 + 多帧截图
3. **视觉分析** — 批量读取关键帧，交叉校正 ASR 误识别
4. **写报告** — 6 节结构化报告（基本信息/结构拆解/归因分析/六维评分/可迁移结构/标签）
5. **验证** — 本地结构门禁 + 远端完整性校验
6. **发布** — lark-cli 创建飞书云文档 + media-insert 插入封面
7. **清理** — 删除本地临时文件

## ⚠️ 注意事项

- Whisper 转写需本地安装 whisper-cpp（`/opt/homebrew/bin/whisper-cpp`）
- lark-cli 需要配置飞书 API token（`--as user`）
- Bilibili 412 错误会自动 fallback 到 bilibili_api_playurl，属正常行为
- 报告中的 ASR 误识别会静默修正，不会在报告中提及

## 📁 文件结构

```
video-analysis-pipeline/
├── SKILL.md                              # Skill 定义与执行流程
├── README.md                             # 本文件
└── references/
    └── lark-cli-doc-creation-quirks.md    # lark-cli 文档创建踩坑记录
```

## 📜 License

MIT
