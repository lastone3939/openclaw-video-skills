---
name: ai-video-edit
description: 動画ファイルを投げるだけでAI動画編集を全自動実行。無音カット・テロップ自動生成・BGM追加に対応。「動画を編集して」「字幕入れて」「テロップ入れて」「字幕をつけて」「無音カットして」「BGMつけて」「YouTube動画を作って」「ショート動画にして」「AI動画編集して」「編集して」など動画編集・字幕・テロップ系の依頼全般で発動。Whisper × ffmpeg × Remotionを使用。Mac専用。
---

# AI動画編集スキル

動画ファイルを受け取り、以下を全自動で実行する：
- **無音カット（ジェットカット）**: Silero VADで無音を検出してバッサリカット
- **文字起こし＋テロップ**: WhisperでAI文字起こし＋BudouXで日本語文節分割
- **レンダリング**: Remotionでテロップ付き動画を出力

## 環境情報
- 作業ディレクトリ: `~/Documents/video-edit/`
- Python venv: `~/Documents/video-edit/venv/`
- Remotion: `~/Documents/video-edit/remotion-project/`
- Whisper model: large-v3（またはmedium）

## ポニョの動作フロー

社長から動画ファイルパスが届いたら：

### 1. 動画をinputにコピー
```bash
cp [動画パス] ~/Documents/video-edit/input/ai_video_edit.mov
```

### 2. 各ステップをシェルで直接実行する（Claude Codeトークン切れ対策）

**Step 1: 音声抽出**
```bash
cd ~/Documents/video-edit
mkdir -p temp output
ffmpeg -y -i input/ai_video_edit.mov -ar 16000 -ac 1 temp/audio_16k.wav
ffmpeg -y -i input/ai_video_edit.mov -ar 44100 -ac 1 temp/voice_audio.wav
```

**Step 2: 無音カット**
⚠️ Silero VADはtorchaudioのsoxエラーが出る場合がある。その場合は`ffmpeg silencedetect`で代替。

まず音量を確認：
```bash
ffmpeg -i input/ai_video_edit.mov -af "volumedetect" -f null - 2>&1 | grep -E "(mean_volume|max_volume)"
```

mean_volumeの値に応じて閾値を設定（mean + 10dB程度が目安）：
```bash
# 例: mean=-28dBなら -n=-18dB
ffmpeg -i input/ai_video_edit.mov -af "silencedetect=n=-18dB:d=0.3" -f null - 2>&1 | grep silence
```

`vad_cut.py`を実行（`~/Documents/video-edit/vad_cut.py` 既存スクリプト使用）：
```bash
./venv/bin/python3 vad_cut.py
```

**Step 3: カット後音声再抽出**
```bash
ffmpeg -y -i temp/cut_video.mp4 -ar 16000 -ac 1 temp/audio_16k.wav
ffmpeg -y -i temp/cut_video.mp4 -ar 44100 -ac 1 temp/voice_audio.wav
```

**Step 4: Whisper文字起こし**
```bash
./venv/bin/python3 whisper_transcribe.py
```
（`~/Documents/video-edit/whisper_transcribe.py` 既存スクリプト使用）

**Step 5: テロップ生成**
```bash
./venv/bin/python3 make_subtitles.py
```

**Step 5.5: テロップ生成（話者カラー対応版）**
```bash
./venv/bin/python3 make_subtitles_speaker.py
```
- 1話者: 白文字（紫アウトライン）
- 2話者以上: 話者A=白（紫アウトライン）/ 話者B=黄色（黒アウトライン）
- 1.5秒以上の間隔で話者交代と自動判定

**Step 6: BGM準備（自動選曲）**
`~/Documents/video-edit/bgm/` フォルダからランダム選曲：
```bash
python3 -c "
import os, random, shutil
bgm_dir = os.path.expanduser('~/Documents/video-edit/bgm')
files = [f for f in os.listdir(bgm_dir) if f.endswith('.mp3')]
chosen = random.choice(files)
print(f'選択BGM: {chosen}')
shutil.copy(os.path.join(bgm_dir, chosen), os.path.expanduser('~/Documents/video-edit/remotion-project/public/bgm.mp3'))
"
```

BGMが不足していれば `download_bgm.py` を実行して補充：
```bash
./venv/bin/python3 download_bgm.py
```

現在のBGMストック（~/Documents/video-edit/bgm/）：
- hikaru_style_01〜03（ヒカル系）
- pop_bright_01〜02（ポップ）
- chill_01, chill_lofi_01（チル）
- dramatic_01（ドラマチック）

**Step 7: ファイル配置 + Remotionコンポーネント生成**
```bash
cp temp/cut_video.mp4 remotion-project/public/
cp temp/voice_audio.wav remotion-project/public/
cp temp/subtitles.json remotion-project/public/
cp bgm/default_bgm.mp3 remotion-project/public/bgm.mp3
```

Root.tsx・Subtitle.tsx・MainVideo.tsx を生成（BGMはAudioコンポーネントで volume=0.15）。

**Step 8: レンダリング**
```bash
cd ~/Documents/video-edit/remotion-project
npx remotion render src/Root.tsx MainVideo ../output/final.mp4 --timeout=120000
```

**Step 9: 完成ファイルを共有**
```bash
cp ~/Documents/video-edit/output/final.mp4 ~/clawd-shacho/data/final_edited.mp4
```
→ `message`ツールでTelegramに送信

### 3. 完成後
`~/Documents/video-edit/output/final.mp4` を社長にTelegramで共有
（送信用コピー先: `~/clawd-shacho/data/final_edited.mp4`）

## BGM素材の管理
- `~/Documents/video-edit/bgm/` にMP3を置いておく
- デフォルト: `default_bgm.mp3`
- 社長が「このBGMで」と指定した場合はそのファイルを使用
- Remotion内での音量は `volume={0.15}` を基準に調整

## 無音カット精度チューニング
- 閾値の目安: `mean_volume + 10dB`（例: mean=-28dB → -18dB）
- 感度を上げたい（もっとカット）: dBを下げる（例: -15dB）
- 感度を下げたい（カット減らす）: dBを上げる（例: -22dB）
- 最小無音時間: `d=0.3`（0.3秒以上の無音をカット対象）

## よくあるエラー対処
- `OAuth token has expired` → `claude` コマンド使わずシェルで直接実行
- `torchaudio sox エラー` → Silero VAD非使用、ffmpeg silencedetectで代替
- Remotionレンダリングエラー → ソースコードを修正して再実行
- メモリ不足 → Whisperをmediumに変更（`whisper_transcribe.py`内を変更）
- `registerRoot` エラー → Root.tsxに `registerRoot(RemotionRoot)` を追記
