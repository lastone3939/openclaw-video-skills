# OpenClaw Video Skills 🎬

OpenClaw エージェント向け **動画・音声** スキル集です。

## 📦 収録スキル

| スキル | 説明 |
|---|---|
| `ai-video-edit` | AI動画編集（無音カット・テロップ・BGM自動追加）Mac専用 |
| `subtitles` | 字幕・テロップ自動生成・挿入 |
| `speech-to-text` | 音声→テキスト変換（Whisper対応） |
| `text-to-speech` | テキスト→音声変換（ElevenLabs対応） |
| `veo` | Google Veo AI動画生成 |
| `video-agent` | AI動画エージェント（生成・管理） |
| `video-pro` | プロ品質動画制作ガイド |
| `video-quality` | 動画品質改善・アップスケール |
| `universal-video-downloader` | YouTube等あらゆる動画ダウンロード |
| `remotion-best-practices` | Remotionベストプラクティス集 |

## 🚀 使い方

1. 使いたいスキルフォルダを `~/your-workspace/skills/` にコピー
2. OpenClaw を再起動
3. チャットで話しかけるだけ

**例：**
- 「この動画に字幕をつけて」→ `subtitles` が発動
- 「無音部分をカットして」→ `ai-video-edit` が発動
- 「音声をテキストにして」→ `speech-to-text` が発動

## 📋 動作環境

- [OpenClaw](https://openclaw.ai)
- macOS（`ai-video-edit` はMac専用、他はLinux可）
- ffmpeg / Whisper / Python 3.10+ （スキルによって異なる、各 SKILL.md 参照）

## ライセンス

MIT License
