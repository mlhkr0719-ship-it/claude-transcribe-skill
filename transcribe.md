---
description: 音声ファイル（MP3/WAV）をWhisperで文字起こしし、セマンティックチェック→全修正→上書き保存まで自動実行する。音声ファイルが渡されて「文字起こし」と依頼されたとき、または @audio ファイルが添付されて書き起こしを求められたときは必ずこのスキルを使う。
---

# 音声文字起こし → 自動校正 一括実行

## トリガー条件

- 音声ファイル（.mp3 / .wav / .m4a）＋「文字起こし」の依頼
- `@ファイルパス` で音声が渡されて書き起こしを求められたとき

---

## 実行手順

### Step 1: パス設定

```bash
AUDIO="<渡された音声ファイルの絶対パス>"
OUTPUT_DIR="$(dirname "$AUDIO")"
BASENAME="$(basename "$AUDIO" | sed 's/\.[^.]*$//')"
TXT="$OUTPUT_DIR/$BASENAME.txt"
```

### Step 2: Whisper 文字起こし

Whisperの実行パスを自動検出して実行する：

```bash
WHISPER_BIN=$(which whisper 2>/dev/null || \
  ls ~/Library/Python/*/bin/whisper 2>/dev/null | tail -1 || \
  echo "")

if [ -z "$WHISPER_BIN" ]; then
  pip3 install openai-whisper
  WHISPER_BIN=$(which whisper)
fi

"$WHISPER_BIN" "$AUDIO" \
  --model turbo \
  --language ja \
  --output_dir "$OUTPUT_DIR" \
  --output_format txt
```

**Bash タイムアウト: 600000ms 必須**

### Step 3〜7: 校正・修正・保存

以下の順で実行する：

1. **機械チェック**：以下のPythonスクリプトをインラインで実行し、結果を収集する（出力しない）

```python
import re, sys

text = open(TXT, encoding='utf-8').read()
lines = text.splitlines()
issues = []

# 制約ルール
rules = [
    (r'なんですけど', 'なのですが'),
    (r'るんですけど', 'るのですが'),
    (r'たんですけど', 'たのですが'),
    (r'るんです', 'るのです'),
    (r'なんです', 'なのです'),
    (r'たんです', 'たのです'),
    (r'っていう', 'という'),
    (r'いうふうに', 'いうように'),
    (r'皆さん', 'みなさん'),
    (r'皆様', 'みなさま'),
    (r'一番', '1番'),
    (r'一日', '1日'),
    (r'分かる', 'わかる'),
    (r'分から', 'わから'),
    (r'行なう', '行う'),
]
for i, line in enumerate(lines, 1):
    for pattern, replacement in rules:
        if re.search(pattern, line):
            issues.append((i, line.strip(), pattern, replacement))
```

2. **セマンティックチェック**：以下の3エージェントをAgentツールで**並列起動**する。各エージェントには対象ファイルのパスとチェック担当のみを渡す。この時点では出力しない。

**エージェントA（文法・文体）**
「以下のファイルを文法・文体の観点のみでチェックしてください。チェック項目：助詞欠落（が・を・に・はの抜け）／い抜き言葉（動詞+てる）／ら抜き言葉／不自然な日本語／会話途中の「ですね」削除（文末は対象外）。問題箇所を行番号・該当テキスト・修正案・分類の形式で全件返してください。ファイルパス：{TXT}」

**エージェントB（表記・数字）**
「以下のファイルを表記・数字の観点のみでチェックしてください。口語→書き言葉：してる→している／っていう→という／って（引用）→と／やっぱり→やはり／○○じゃ→○○では／ぐらい→くらい／いうふうに→いうように／なんですけど→なのですが／るんです→るのです／なんです→なのです。表記統一：皆さん→みなさん／分かる→わかる／一番→1番／一日→1日。漢数字→算用数字。問題箇所を行番号・該当テキスト・修正案・分類の形式で全件返してください。ファイルパス：{TXT}」

**エージェントC（固有名詞・Whisper誤認識）**
「以下のファイルから固有名詞（会社名・製品名・人名）を全件抽出しウェブ検索で正式表記を確認してください。また音声的に似ているが意味が通らない単語（Whisper誤認識）を全件指摘してください。問題箇所を行番号・該当テキスト・修正案・分類の形式で全件返してください。ファイルパス：{TXT}」

3. 機械チェック＋A・B・Cの結果を統合し、重複を除いて**1つの表として出力**する

4. 確認なしで全修正をTXTに適用してWrite（上書き保存）

5. 機械チェックを再実行し、残留0件を確認

6. **句読点削除**：改行を維持したまま読点（、）と句点（。）を除去する
   **注意: sedは日本語ファイルを文字化けさせるため使用禁止。必ずPythonで処理する。**

```python
with open(TXT, 'r', encoding='utf-8') as f:
    content = f.read()
content = content.replace('、', '').replace('。', '')
with open(TXT, 'w', encoding='utf-8') as f:
    f.write(content)
```

7. `open "$TXT"` でファイルを開く

---

## 完了報告

- 保存先パス
- 修正件数
- 残留件数（0件であること）

---

## セットアップ（初回のみ）

Whisperのインストール：
```bash
pip3 install openai-whisper
```

ffmpegが必要な場合（macOS）：
```bash
brew install ffmpeg
```
