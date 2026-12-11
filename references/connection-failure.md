---
sources:
  S1:
    name: "VS Code「Remote Development Tips and Tricks」"
    url: "https://code.visualstudio.com/docs/remote/troubleshooting"
    checked: "2026-12-11"
---

# つながらないときの見方

## 扱うこと

Remote-SSH でつながらないとき、原因をどこで見て、ログのどの行を読むか

## 答え方と理由

### 0. 判断全体

ホストの SSH サーバーが、どの認証方式を受け付けているかの確かめ方は、この判断では答えない。

### 1. ダイアログではなく、「Remote - SSH」のログを読む

`Could not establish connection to "<host>".` のダイアログには原因が出ないので、ダイアログのボタンから原因を探さない。出力パネルの「Remote - SSH」を開くか、Windows では次のファイルを読む。

```
%APPDATA%\Code\logs\<起動した日時>\window<N>\exthost\output_logging_<日時>\<N>-Remote - SSH.log
```

いちばん新しいファイルを、更新した日時で選ぶ。

1. （知見）VS Code の文書は、Remote-SSH のようすを、出力の「Remote - SSH」で見るよう案内している。（出典：S1）
2. （知見）ダイアログには `Could not establish connection to "<host>".` とだけ出て、原因はログの側にだけ出ていた。ログは上の場所にあった。（実測：2026-12-11〜2026-12-11・1件）

### 2. `Permission denied (<方式>)` の行を原因として読み、その後ろの行を原因にしない

ログでは、ssh が出した `<user>@<host>: Permission denied (<方式>)` の行を探し、括弧の中の、サーバーが受け付ける方式を読む。その後ろに出る次の行は、ssh が切れたあとに出る結果なので、原因として読まない。

| 後ろに出る行 | 何か |
|---|---|
| `繝励Ο繧ｻ繧ｹ縺後∝ｭ伜惠縺励↑縺・ヱ繧､繝励↓...` のような文字化け | Windows の日本語のメッセージ「プロセスが存在しないパイプに書き込もうとしました。」が化けたもの。ssh が切れて、送り込む先が無くなった |
| `Failed to parse remote port from server output` | サーバーを起動できず、ポートの番号が返らなかった |

1. （知見）認証で断られたとき、ログには `Permission denied (publickey,keyboard-interactive)` の行のあとに、文字化けした行と `Failed to parse remote port from server output` が続いた。文字化けした行は、UTF-8 の日本語を Shift_JIS として読んだ形で、読み直すと元の文は「プロセスが存在しないパイプに書き込もうとしました。」だった。（実測：2026-12-11〜2026-12-11・1件）

### 3. パスワードを聞かれずに断られたら、パスワードの打ち間違いを疑わない

パスワードの入力を求められないまま `Permission denied` で切れたら、パスワードの打ち間違いや VS Code の設定を疑わない。ホストの SSH サーバーが、パスワードでのログインを受け付けているかを確かめる。

1. （知見）`Permission denied (publickey,keyboard-interactive)` で切れたとき、VS Code はパスワードを一度も求めず、接続を始めてから1秒ほどで切れた。サーバーは、受け付ける方式の一覧に `password` を出さず、`keyboard-interactive` も入力を求めずに断っていた。（実測：2026-12-11〜2026-12-11・1件）

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 出たダイアログの文と、パスワードを聞かれたか | 対象の値 | ○ | 文章（例：`"Could not establish connection。パスワードは聞かれなかった"`） | 判断できない |
| 「Remote - SSH」のログ | 対象の値 | — | ログの本文 | 答え方1でログを開くところから答える |

## 計算

なし

## 道具

なし
