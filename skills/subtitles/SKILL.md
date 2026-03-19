---
name: subtitles
description: Whisperとffmpegで字幕を自動生成・編集・動画に焼き付け。「字幕を生成して」「字幕を動画に入れて」などで発動。speech-to-textと連携可能。
metadata:
  openclaw:
    emoji: "💬"
    requires:
      anyBins: ["ffmpeg"]
---

# 字幕（Subtitles）

字幕の自動生成から動画への焼き付けまで。

## 自動字幕生成

### Whisper（OpenAI）
```bash
# インストール
pip install openai-whisper

# 字幕生成（SRT形式）
whisper input.mp4 --model medium --language ja --output_format srt

# 高精度モデル
whisper input.mp4 --model large-v3 --language ja --output_format srt
```

### faster-whisper（高速版）
```bash
pip install faster-whisper

# Pythonで実行
from faster_whisper import WhisperModel
model = WhisperModel("large-v3")
segments, info = model.transcribe("audio.mp3", language="ja")
```

### whisper.cpp（ローカル高速）
```bash
# ビルド
git clone https://github.com/ggerganov/whisper.cpp
cd whisper.cpp && make

# 実行
./main -m models/ggml-medium.bin -l ja -osrt input.wav
```

## 字幕ファイル形式

### SRT（SubRip）
```
1
00:00:01,000 --> 00:00:04,000
こんにちは

2
00:00:05,000 --> 00:00:08,000
今日は天気がいいですね
```

### ASS/SSA（高度なスタイル）
```
[Script Info]
ScriptType: v4.00+

[V4+ Styles]
Format: Name, Fontname, Fontsize, ...
Style: Default,Arial,20,...

[Events]
Format: Layer, Start, End, Style, Text
Dialogue: 0,0:00:01.00,0:00:04.00,Default,こんにちは
```

## 字幕の焼き付け（ハードサブ）

### SRT字幕を焼き付け
```bash
ffmpeg -i input.mp4 -vf "subtitles=subtitle.srt" output.mp4
```

### フォント指定
```bash
ffmpeg -i input.mp4 -vf "subtitles=subtitle.srt:force_style='FontName=Noto Sans JP,FontSize=24'" output.mp4
```

### ASS字幕を焼き付け
```bash
ffmpeg -i input.mp4 -vf "ass=subtitle.ass" output.mp4
```

## 字幕編集ツール

- **Aegisub** - 高機能字幕エディタ（無料）
- **Subtitle Edit** - Windows向け（無料）
- **Kapwing** - オンライン字幕エディタ

## 字幕の調整

### タイミング調整
```bash
# 全体を2秒遅らせる
ffmpeg -i subtitle.srt -itsoffset 2 -c copy subtitle_delayed.srt
```

### 文字コード変換
```bash
# UTF-8に変換
iconv -f SHIFT_JIS -t UTF-8 subtitle.srt > subtitle_utf8.srt
```

## ユースケース

- YouTube動画の自動字幕
- 外国語動画の翻訳字幕
- アクセシビリティ対応
- SNS動画（音なしでも内容がわかる）
