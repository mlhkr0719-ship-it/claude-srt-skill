---
description: WAV音声＋Premiere Pro XML からカット点同期SRT字幕を自動生成する。日本語トーク動画のテロップ用。Whisper→LLM意味区切り改行→SRT の3ステップ構成（v5・スピード重視）。「改行」「改行して」「改行を入れて」など改行に関する依頼でも発動する。
---

# WAV + XML → SRT 字幕自動生成 (v5)

## 設計原則

```
[WAV入力]  Whisper(large-v3, beam=1, VAD) → segments.json       [約7分]
[SRT入力]  既存SRTのタイムコードをそのまま使用                  [0秒]
[LLM]      意味の区切りで改行したテキストを生成                 [約3分]
[機械]     SRTを書き出す                                        [約0秒]
```

## 重要ルール

- **意味境界優先**: 文字数（5〜25字目安）は縛りすぎない
- **自律動作**: ユーザー確認不要。生成したら即 SRT 化する
- **固有名詞**: `~/.claude/srt-skill/memory/telop_channel_patterns.md` の辞書を参照して修正

## 使い方

```
/user:srt /path/to/audio.wav /path/to/timeline.xml   # WAVから生成
/user:srt /path/to/file.srt                           # 既存SRTに改行を入れて再出力
```

XML は省略可能（ただし XML ありの方が時刻精度が高い）。

---

## ▼ 入力が SRT ファイルの場合（改行モード）

SRT ファイルが渡されたら **Whisper は実行しない**。以下の手順で改行のみ行う。

### Step A: SRT を読み込む

渡された `.srt` ファイルを Read する。

### Step B: 各エントリのテキストに意味区切り改行を入れる

- 1 エントリが長い（目安 20 字超）場合、意味の区切りで 2 行に分割して **別エントリ** にする
- タイムコードは文字数比で按分する
- 1 エントリが短い場合はそのまま
- **テキストの内容は一切変更しない**（表記修正・口語変換は行わない）
- 下記の改行ルールに従う

**改行のルール（必須）**:
- **不自然にならないよう、文節や意味の区切りが良い箇所で改行する**
- **改行後の行頭が「て」「に」「を」「は」などの助詞にならないようにする**
- **複合動詞句は分断しない**: 「〜ている」「〜ていく」「〜てくる」「〜てみる」「〜ておく」「〜てしまう」等は 1 エントリ
- **副詞句は後続動詞と同じエントリ**: 「徹底的に」「本当に」「しっかりと」は次のエントリの先頭
- **文頭禁止パターン**: 「ます」「まし」「ない」「とき」「こと」等で始めない（前のエントリに結合）
- **句読点（、。）は使わない**

### Step C: 新しい SRT を同じパスに上書き保存する

Python で以下のロジックを使って書き出す：

```python
import re

def tc_to_ms(t):
    h, mn, s_ms = t.split(':')
    s, ms = s_ms.split(',')
    return int(h)*3600000 + int(mn)*60000 + int(s)*1000 + int(ms)

def ms_to_tc(ms):
    h = ms // 3600000; ms %= 3600000
    mn = ms // 60000; ms %= 60000
    s = ms // 1000; ms %= 1000
    return f"{h:02d}:{mn:02d}:{s:02d},{ms:03d}"

# splits = [(start_ms, end_ms, text), ...]  ← Step B の結果をmsに変換したもの
lines = []
for i, (s, e, t) in enumerate(splits, 1):
    lines.append(f"{i}\n{ms_to_tc(s)} --> {ms_to_tc(e)}\n{t}\n")

with open(SRT_PATH, 'w', encoding='utf-8') as f:
    f.write("\n".join(lines))
```

### Step D: 完了報告

1. SRT の絶対パス
2. エントリ数・分割件数
3. 「Premiere Pro にインポートできます」

---

## ▼ 入力が WAV ファイルの場合（フル生成モード）

### Step 0: メモリ読み込み（必須）

以下を Read する：

1. `~/.claude/srt-skill/memory/feedback_srt_grouping_rules.md`
2. `~/.claude/srt-skill/memory/telop_channel_patterns.md`
3. `~/.claude/srt-skill/memory/transcription_rules.md`

### Step 1: ファイル存在確認 + 出力ディレクトリ

```bash
VIDEO_BASENAME="$(basename '<wav>' .wav)"
OUTPUT_DIR="$(dirname '<wav>')"
mkdir -p "$OUTPUT_DIR"
```

### Step 2: キャッシュ確認

`$OUTPUT_DIR/$VIDEO_BASENAME.segments.json` があれば Step 4 へ直行。なければ Step 3。

### Step 3: Whisper 転写（高速モード）

```bash
python3 "$HOME/.claude/scripts/whisper_to_srt.py" "<wav>" --xml "<xml>" --output-dir "$OUTPUT_DIR"
```

**Bash タイムアウト: 600000ms（10分）必須**

### Step 4: 全文テキスト抽出

```bash
python3 -c "
import json, sys
with open(sys.argv[1]) as f:
    data = json.load(f)
print(''.join(s.get('text', '') for s in data))
" "$OUTPUT_DIR/$VIDEO_BASENAME.segments.json" > "$OUTPUT_DIR/$VIDEO_BASENAME.fulltext.txt"
```

### Step 5: 意味区切り改行テキストを生成（LLM が直接ファイル書き込み）

1. `fulltext.txt` を Read する
2. 全文を意味の区切りで改行する（各行が 1 テロップ）
3. `memory/transcription_rules.md` の置換・補正ルールを適用する（フィラー削除・口語の書き言葉化・表記統一等）
4. 固有名詞を `memory/telop_channel_patterns.md` の辞書に従って修正
5. `$OUTPUT_DIR/$VIDEO_BASENAME.lines.txt` に Write

**改行のルール（必須）**:

- **不自然にならないよう、文節や意味の区切りが良い箇所で改行する**
- **改行後の行頭が「て」「に」「を」「は」などの助詞にならないようにする**
- **改行後、1行目の末尾や2行目の先頭にスペースが来る場合は削除する**（半角・全角問わず）
- **元のテキストには一切変更を加えない**
- **元のテキストに含まれる空白行はテロップ同士の区切りを示しているため、追加・削除は一切行わない**
- **複合動詞句は分断しない**: 「〜ている」「〜ていく」「〜てくる」「〜てみる」「〜ておく」「〜てしまう」等は 1 行
- **副詞句は後続動詞と同じ行**: 「徹底的に」「本当に」「しっかりと」は次の行の先頭
- **話題転換で切る**: 説明→CTA、概念→具体例、肯定→疑問
- **「〜おり/ており」「〜ですけども」「〜なんですけど」で切る**
- **文頭禁止パターン**: 「ます」「まし」「ない」「とき」「こと」等で始めない（前の行に結合）
- **フィラー**: 「こう」「ちょっと」は文脈判断で残す（全削除禁止）
- **空行は段落区切り**（SRT には反映されない）
- **句読点（、。）は使わない**

**⚠️ lines.txt に書く固有名詞は CORRECTIONS 辞書登録済みのもののみ**
LLM が Whisper のカタカナを英語に修正する場合、スクリプトの CORRECTIONS 辞書にも同じマッピングが必要。未登録のまま lines.txt だけ変えると、アンカー検索の誤マッチ＋時刻ズレが発生する。修正内容が辞書にない場合は Whisper 表記のまま残す（または辞書に追加してから修正する）。

### Step 6: SRT 生成

```bash
python3 "$HOME/.claude/scripts/whisper_to_srt.py" \
  --from-text "$OUTPUT_DIR/$VIDEO_BASENAME.lines.txt" \
  --segments "$OUTPUT_DIR/$VIDEO_BASENAME.segments.json" \
  --xml "<xml>" \
  -o "$OUTPUT_DIR/$VIDEO_BASENAME.srt"
```

### Step 7: 完了報告

1. SRT の絶対パス
2. 統計表（エントリ数・平均文字数・25字超件数・4字未満件数）
3. 「Premiere Pro にインポートできます」

## ファイル管理

**削除する（タスク完了後）**:
- `$VIDEO_BASENAME.fulltext.txt`

**残す（次回高速起動用）**:
- `$VIDEO_BASENAME.segments.json`（Whisperキャッシュ）
- `$VIDEO_BASENAME.words.json`
- `$VIDEO_BASENAME.lines.txt`（改行テキスト本体）
- `$VIDEO_BASENAME.srt`（成果物）
