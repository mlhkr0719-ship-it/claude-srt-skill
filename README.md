# claude-srt-skill

Claude Code スキル：日本語トーク動画の字幕（SRT）を Whisper + LLM で自動生成する。

## できること

- WAV音声 → Whisper文字起こし → 意味区切り改行 → SRT生成
- 既存SRTへの意味区切り改行挿入のみも可能
- Premiere Pro XML のカット点を使った時刻精度向上

## セットアップ

### 1. ファイルを配置

```bash
# スキルファイル
cp srt.md ~/.claude/commands/srt.md

# スクリプト
mkdir -p ~/.claude/scripts
cp scripts/whisper_to_srt.py ~/.claude/scripts/

# メモリファイル
mkdir -p ~/.claude/srt-skill/memory
cp memory/* ~/.claude/srt-skill/memory/
```

### 2. 依存ツールをインストール

```bash
pip3 install openai-whisper
brew install ffmpeg   # macOS
```

### 3. チャンネル固有の設定をカスタマイズ

`~/.claude/srt-skill/memory/telop_channel_patterns.md` に自分のチャンネルの固有名詞辞書を追加する。

`scripts/whisper_to_srt.py` の `CORRECTIONS` 辞書も同様に編集する。

## 使い方

Claude Code で：

```
/srt /path/to/audio.wav /path/to/timeline.xml
/srt /path/to/existing.srt
```
