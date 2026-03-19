---
name: video-quality
description: 動画・画像の画質向上スキル。アップスケール・ノイズ除去・エンハンスに対応。「画質を上げて」「動画をきれいにして」などで発動。
metadata:
  openclaw:
    emoji: "✨"
---

# 画質向上（Video Quality Enhancement）

動画・画像の画質を向上させるツールとコマンド集。

## AIアップスケーラー

### Real-ESRGAN（推奨）
```bash
# インストール
pip install realesrgan

# 画像アップスケール（4倍）
realesrgan-ncnn-vulkan -i input.jpg -o output.jpg -n realesrgan-x4plus

# 動画アップスケール
realesrgan-ncnn-vulkan -i input.mp4 -o output.mp4 -n realesrgan-x4plus-anime
```

### Topaz Video AI
商用ツール。高品質なAIアップスケール。
- https://www.topazlabs.com/topaz-video-ai

## ffmpegでの画質調整

### シャープネス強調
```bash
ffmpeg -i input.mp4 -vf "unsharp=5:5:1.0:5:5:0.0" output.mp4
```

### ノイズ除去
```bash
# 軽度のノイズ除去
ffmpeg -i input.mp4 -vf "hqdn3d=1.5:1.5:6:6" output.mp4

# 強めのノイズ除去
ffmpeg -i input.mp4 -vf "nlmeans=s=3.0:p=7:r=15" output.mp4
```

### 色調補正
```bash
# 明るさ・コントラスト調整
ffmpeg -i input.mp4 -vf "eq=brightness=0.1:contrast=1.2" output.mp4

# 彩度調整
ffmpeg -i input.mp4 -vf "eq=saturation=1.3" output.mp4
```

### ビットレート向上（再エンコード）
```bash
# 高品質エンコード（H.264）
ffmpeg -i input.mp4 -c:v libx264 -crf 18 -preset slow output.mp4

# 高品質エンコード（H.265/HEVC）
ffmpeg -i input.mp4 -c:v libx265 -crf 22 -preset slow output.mp4
```

## 画像の画質向上

### ImageMagick
```bash
# シャープネス
convert input.jpg -sharpen 0x1 output.jpg

# ノイズ除去
convert input.jpg -enhance output.jpg
```

### waifu2x（アニメ向け）
```bash
waifu2x-ncnn-vulkan -i input.png -o output.png -n 2 -s 2
```

## オンラインツール

- **Remini** - AI写真エンハンス
- **Let's Enhance** - AIアップスケール
- **BigJPG** - アニメ画像アップスケール

## ユースケース

- 古い動画のリマスター
- 低解像度素材の高画質化
- SNS投稿用の画質最適化
- アニメ・イラストのアップスケール
