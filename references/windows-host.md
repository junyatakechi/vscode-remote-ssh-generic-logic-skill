---
sources:
  S1:
    name: "VS Code「Remote Development Tips and Tricks」"
    url: "https://code.visualstudio.com/docs/remote/troubleshooting"
    checked: "2026-12-11"
---

# Windows のホスト

## 扱うこと

Windows のホストにつなぐとき、VS Code 側で何を設定するか

## 答え方と理由

### 0. 判断全体

ホストの SSH サーバーが受け付ける認証方式と、鍵の置き場は、この判断では答えない。

### 1. `remote.SSH.remotePlatform` に、ホストを `windows` と書いておく

Windows のホストは、VS Code のユーザー設定の `remote.SSH.remotePlatform` に、SSH の設定の `Host` の名前をキーにして `"windows"` と書いておく。ホストの OS を VS Code の自動の判定に任せない。

```json
"remote.SSH.remotePlatform": {
    "<host>": "windows"
}
```

1. （知見）VS Code の文書は、ある版の Windows の OpenSSH サーバーでは、ホストが Windows かを見分ける既定の判定がうまく働かないことがあり、この設定でホストを Windows と決められるとしている。（出典：S1）
2. （知見）この設定を書いたホストには、Remote-SSH が `ssh -T -D <port> "<host>" powershell` の形でつなぎ、PowerShell でサーバーを入れようとした。（実測：2026-12-11〜2026-12-11・1件）

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| つなぐホストの OS と、SSH の設定の `Host` の名前 | 対象の値 | ○ | 文章（例：`"Windows。Host は home-pc"`） | 判断できない |

## 計算

なし

## 道具

なし
