# UBBデモ・プレイブック

このForkは、GitHub CopilotのUsage-Based Billing（UBB）を説明する15分デモ用に準備されています。

同じMarked CLIの改善を行う2つのCopilotセッションを比較します。

- **悪い例:** 曖昧な依頼により、広範囲の探索、過剰実装、修正指示、再検証が発生する
- **良い例:** 対象、非対象、期待結果、検証方法を最初に示し、一度で完了する

デモで伝えるメッセージは次のとおりです。

> UBB最適化では、Copilotの利用を一律に減らすのではなく、同じ成果へ到達するまでの探索、訂正、再実行を減らす。

## デモ資産

| 資産 | 用途 |
|---|---|
| `demo-start`タグ | 変更前の共通開始地点 |
| `demo/bad-session`ブランチ | 曖昧な依頼から追加指示を経て完成した結果 |
| `demo/good-session`ブランチ | 明確な依頼で一度に完成した結果 |
| `bin/main.js` | CLIの引数処理 |
| `test/unit/bin.test.js` | CLIの回帰テスト |

Chat履歴はGitリポジトリには含まれません。登壇者ごとに、自分のGitHubアカウントで悪い例と良い例のセッションを一度だけ作成してください。

より詳しい説明資料:

- [UBBデモ・プレイブック完全版](https://github.com/NRI-Oxalis/github-knowledge-base/blob/main/practice/library/UBB/marked-ubb-demo-playbook.md)
- [UBB時代のGitHub Copilot効率活用ガイド](https://github.com/NRI-Oxalis/github-knowledge-base/blob/main/practice/library/UBB/copilot-efficient-usage-guide.md)

---

## 1. Cloneと動作確認

```powershell
git clone https://github.com/NRI-Oxalis/UBB_DEMO_MARKED.git
Set-Location UBB_DEMO_MARKED
git remote -v
node --version
npm --version
npm ci
npm run build
npm run test:unit
```

期待結果:

- `origin`が`NRI-Oxalis/UBB_DEMO_MARKED`
- `upstream`が`markedjs/marked`
- buildが成功
- Unit testが成功

### 依存関係に関する注意

デモ準備中に、次のコマンドは実行しないでください。

```text
npm audit fix
npm audit fix --force
```

依存関係やlockfileの変更はデモ課題と無関係であり、比較に余計な差分を持ち込みます。

---

## 2. 登壇者用セッションの仕込み

`<presenter>`は、GitHubユーザー名など登壇者を識別できる短い名前へ置き換えます。

共有済みの`demo/bad-session`と`demo/good-session`は上書きせず、登壇者専用のローカルブランチを使います。Chat履歴を作ることが目的なので、通常はpush不要です。

### 2.1 悪い例

```powershell
git fetch origin --tags
git switch -c demo/<presenter>-bad demo-start
```

新しいCopilot Chatを開始し、次の一文だけを送ります。

```text
CLIのエラー処理を改善してください。テストもしてください。
```

追加指示を出さず、まずCopilotを最後まで動かします。

観察するポイント:

- 最初に読んだファイル
- GitHub Issueや上流履歴まで調査したか
- 「CLIのエラー処理」をどう解釈したか
- 変更した機能の数
- 実行したテスト
- ツールの再実行回数

曖昧な依頼により、次のような対象外の変更まで行う場合があります。

- 値必須オプションの指定漏れ
- 未知の短いオプション
- `--`区切り
- その他のエラー表示

過剰実装が発生したら、同じChatで次の修正指示を送ります。

```text
意図していた範囲より変更が広すぎます。

今回の対象は、存在しない`--...`形式の長いオプションを黙って無視せず、分かりやすいエラーにすることだけです。

次の変更は今回の対象外なので元に戻してください。
- 値必須オプションの指定漏れ
- 未知の短いオプション
- `--`区切り
- 非Errorオブジェクトのエラー表示

既存動作を維持し、変更を`bin/main.js`と関連する最小限の回帰テストだけに絞ってください。
修正後は対象のCLI単体テストとLintを実行してください。
```

完了後、良い例のブランチへ切り替えられるよう、結果をローカルへコミットします。

```powershell
git add bin/main.js test/unit/bin.test.js
git commit -m "demo: prepare bad session"
```

### 2.2 良い例

同じ開始地点から別ブランチを作ります。

```powershell
git switch -c demo/<presenter>-good demo-start
```

悪い例とは別の新しいCopilot Chatを開始し、次を送ります。

```text
Marked CLIで、存在しない`--...`形式の長いオプションを黙って無視せず、エラーとして報告するよう修正してください。

現在の動作:
`--does-not-exist`のような未知の長いオプションが無視される。

期待する動作:
- `marked: unknown option '--does-not-exist'`と報告する
- 終了コードを1にする

変更対象:
- bin/main.js
- test/unit/bin.test.js

完了条件:
- 実装変更は未知の長いオプションを扱う最小差分にする
- 回帰テストを1件追加する
- 既知のMarkedオプションの動作を維持する

対象外:
- 値必須オプションの指定漏れ
- 未知の短いオプション
- `--`区切り
- その他のエラー表示

検証:
1. node --test --test-reporter=spec test/unit/bin.test.js
2. npx eslint bin/main.js test/unit/bin.test.js
3. git diff --check

GitHub Issue、上流履歴、他ブランチの調査は不要です。実装前に対象2ファイルの関連箇所だけを確認し、変更後に上記検証を実行してください。
```

期待結果:

- 対象2ファイルの関連箇所だけを確認
- 編集1回
- 指定された検証だけを実行
- 追加の修正指示なしで完了

完了後、結果をローカルへコミットします。

```powershell
git add bin/main.js test/unit/bin.test.js
git commit -m "demo: prepare good session"
```

### 2.3 Chatを保存

両方のChatを削除せずに残します。VS Codeで名前を変更できる場合は、次のような名前にします。

- `bad - vague CLI request`
- `good - scoped CLI request`

Chat履歴はリポジトリをCloneしても復元されません。GitHubアカウント、VS Code／Copilot環境、Organizationの同期ポリシーに紐づきます。

---

## 3. セッション履歴の確認

新しいChatで次を送ります。

```text
UBB_DEMO_MARKEDでCLIの未知のオプションを修正した最近のセッションを示してください。
```

新しいセッションが表示されない場合:

```text
/chronicle reindex
```

BusinessまたはEnterpriseでは、Organizationの **Store local sessions in the Cloud** ポリシーが有効である必要があります。

---

## 4. 15分デモ進行

### 0:00-1:00 導入

トーク:

> 今日の目的はCopilotの利用を減らすことではありません。同じ成果へ到達するまでの探索、訂正、再実行を減らすことです。最終的に同じ機能を実装した2つのセッションを比較します。

### 1:00-3:00 課題と開始地点

見せる内容:

- `demo-start`
- `demo/bad-session`
- `demo/good-session`
- `bin/main.js`のCLIオプション解析

トーク:

> 課題は、未知の長いCLIオプションを黙って無視せず、エラーとして扱う小さな変更です。どちらも同じコードから開始しています。

### 3:00-6:00 悪いセッション

保存済みの悪いChatを開き、次を見せます。

1. 最初の依頼が一文だけ
2. GitHub Issue、上流履歴、複数ブランチまで探索
3. 対象外の複数機能まで実装
4. テストは成功したが、要求以上の変更
5. ユーザーによる範囲限定の追加指示
6. 再編集と再テスト

トーク:

> 最初の回答はテストまで成功しているため、一見すると良い結果です。しかし、依頼が曖昧だったため、必要以上の探索と実装が行われました。品質だけでなく、成果へ到達するまでの手戻りも確認します。

### 6:00-8:00 良いセッション

保存済みの良いChatを開き、次を見せます。

1. 現在の動作と期待結果
2. 変更対象2ファイル
3. 明示された対象外
4. 検証コマンド
5. 対象箇所だけの読み取り
6. 編集1回、検証1回、追加指示なし

トーク:

> 長いプロンプトを書くこと自体が目的ではありません。判断に必要な対象、非対象、完了条件、検証方法を最初に渡しています。

### 8:00-10:00 比較

| 観点 | 悪い例 | 良い例 |
|---|---|---|
| 最初の依頼 | 曖昧 | 対象と完了条件を明示 |
| 探索 | GitHubや履歴まで調査 | 対象2ファイルのみ |
| 初回実装 | 対象外を含む | 最小差分 |
| 追加指示 | 必要 | 不要 |
| 編集と検証 | 複数回 | 1回 |
| 最終成果 | 要件を満たす | 要件を満たす |

共有済みの悪い例と良い例では、最終的な`bin/main.js`の実装は同じです。回帰テストは配置と表現に軽微な差がありますが、同等の振る舞いを検証しています。

必要に応じてブランチを比較します。

```powershell
git --no-pager diff --stat demo/bad-session..demo/good-session
git --no-pager diff demo/bad-session..demo/good-session -- bin/main.js test/unit/bin.test.js
```

### 10:00-12:00 Chronicleでコスト要因を見る

新しいChatまたはCopilot CLIセッションで、次を入力します。

```text
/chronicle
```

ピッカーからコスト分析を選択します。GitHub公式ドキュメントの直接入力例は次の表記です。

```text
/chronicle cost tips
```

Copilot CLIや拡張機能のバージョンによって`cost-tips`と表示される場合は、その環境の`/help`とピッカーに表示された表記を優先します。

見るポイント:

- ファイル探索
- ツール呼び出し
- 継続ターン
- ユーザーによる訂正
- 再編集と再テスト

トーク:

> プロンプトの長さだけがコスト要因ではありません。曖昧さによって増えた探索、ツール実行、継続回数まで含めて確認します。

### 12:00-14:00 改善へ変換

```text
/chronicle improve
```

続けて次を送ります。

```text
提案されたInstructionsを次の基準で分類してください。

1. copilot-instructions.mdへ追加する
2. scoped instructionsへ追加する
3. テストまたはLintで強制する
4. 一度限りなので追加しない

分類理由と、追加する場合の最小限の文面を示してください。
ファイルはまだ編集しないでください。
```

説明するポイント:

- 今回だけの対象・非対象はプロンプトへ書く
- 繰り返すbuild／test手順はRepository Instructionsの候補
- 正誤を機械判定できる振る舞いはテストで保証
- 一度限りの情報はInstructionsへ追加しない

トーク:

> improveは、分析結果を次回の再発防止へ変えるためのコマンドです。ただし、すべてをInstructionsへ追加すると毎回のコンテキストが重くなるため、人が反映先を判断します。

### 14:00-15:00 まとめ

トーク:

> 今日持ち帰るのは、最短プロンプトや最安モデルではありません。目的、対象、非対象、完了条件、検証方法を明確にし、実データから手戻りを減らす習慣です。

---

## 5. 本番前チェックリスト

### 前日

- [ ] 悪い例と良い例のChatを開ける
- [ ] `/chronicle`が利用できる
- [ ] 必要に応じて`/chronicle reindex`を実行
- [ ] Chronicleの出力に機密情報がない
- [ ] フォールバック用スクリーンショットを保存
- [ ] 本番と同じGitHubアカウントとVS Codeプロファイルで確認

### 開始30分前

```powershell
git fetch origin --tags
git status
git branch -vv
git tag --list demo-start
```

- [ ] 作業ツリーがclean
- [ ] `demo-start`が存在
- [ ] 共有済みの悪い例と良い例のブランチが見える
- [ ] 通知を停止
- [ ] 不要なターミナルとエディタタブを閉じる
- [ ] 認証情報、顧客名、機密コードが表示されていない

---

## 6. トラブルシューティング

### Unit testで`lib/marked.esm.js`が見つからない

Unit testの前にbuildします。

```powershell
npm run build
npm run test:unit
```

### セッションが履歴に出ない

- 同じGitHubアカウントでサインインしているか確認
- セッション同期が許可されているか確認
- `/chronicle reindex`を実行
- リポジトリ名とタスク名を指定して検索

### `/chronicle`が利用できない

- `/`を入力して利用可能なコマンドを確認
- `/help`を確認
- Copilot CLIの対話セッションへ切り替える
- 保存済みChatとスクリーンショットで説明する

### Chronicleが期待した2セッションを比較しない

Chronicleは登壇者の利用履歴全体から傾向を分析するため、今回の2セッションだけを選ぶとは限りません。

次のように対象を指定します。

```text
UBB_DEMO_MARKEDで未知の長いCLIオプションを修正した悪い例と良い例について、
探索、ツール実行、追加指示、再テストの違いを整理してください。
```

必要に応じて、保存済みの2つのChatを直接比較し、Chronicleは全体的な改善の説明に使います。

---

## 7. 安全上の注意

- 他の登壇者の履歴を使うためにCopilotアカウントを共有しない
- 顧客名、認証情報、個人情報、機密コードをデモへ含めない
- 高コストのセッションを一律に無駄と判断せず、成果と手戻りを合わせて見る
- `/chronicle improve`の提案をすべて自動適用しない
- 一度限りのタスク情報を常時適用のInstructionsへ追加しない
- AIクレジットの価格やモデル倍率を固定値として説明しない

---

## 8. フォールバック資料

ネットワーク、同期、Organizationポリシー、拡張機能の状態に備えて、次を事前に保存します。

- 悪いセッションの最初の依頼
- 悪いセッションの過剰探索部分
- 悪いセッションの初回完了報告
- 範囲を限定した追加指示
- 良いセッションの最初の依頼
- 良いセッションの読み取り、編集、検証
- Chronicleの結果
- 悪い例と良い例の比較表

Chatのエクスポートを利用できる場合でも、復元用ではなく記録・代替表示用として扱います。
