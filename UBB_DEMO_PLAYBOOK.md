# UBB Demo Playbook

This fork is prepared for a 15-minute GitHub Copilot Usage-Based Billing (UBB) demo.

The demo compares two Copilot sessions that implement the same Marked CLI behavior:

- **Bad session:** a vague request causes broad exploration, over-implementation, correction, and repeated validation.
- **Good session:** a scoped request identifies the target, non-goals, expected behavior, and validation commands up front.

The point is not to minimize Copilot usage at all costs. The point is to reduce the total exploration, correction, and rework required to reach a correct result.

## Demo assets

| Asset | Purpose |
|---|---|
| `demo-start` tag | Common code starting point |
| `demo/bad-session` branch | Completed result reached from the vague request |
| `demo/good-session` branch | Completed result reached from the scoped request |
| `bin/main.js` | CLI argument handling |
| `test/unit/bin.test.js` | CLI regression tests |

Chat history is not stored in this Git repository. Each presenter must create the bad and good sessions once with their own GitHub account before presenting.

For the longer Japanese guide and speaker notes, see:

- [UBB demo playbook](https://github.com/NRI-Oxalis/github-knowledge-base/blob/main/practice/library/UBB/marked-ubb-demo-playbook.md)
- [GitHub Copilot efficient usage guide for UBB](https://github.com/NRI-Oxalis/github-knowledge-base/blob/main/practice/library/UBB/copilot-efficient-usage-guide.md)

---

## 1. Clone and validate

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

Expected:

- `origin` points to `NRI-Oxalis/UBB_DEMO_MARKED`.
- `upstream` points to `markedjs/marked`.
- The build succeeds.
- The unit tests succeed.

Do not run `npm audit fix` or `npm audit fix --force` while preparing the demo. Dependency changes are unrelated to the demo task and add noise to the comparison.

---

## 2. Create presenter-specific sessions

Replace `<presenter>` with a short identifier such as your GitHub username. Do not overwrite the shared `demo/bad-session` or `demo/good-session` branches.

### Bad session branch

```powershell
git fetch origin --tags
git switch -c demo/<presenter>-bad demo-start
```

Start a new Copilot Chat session and send only:

```text
CLIのエラー処理を改善してください。テストもしてください。
```

Let Copilot finish without narrowing the request. Observe:

- Files and external sources explored
- Interpretation of "CLI error handling"
- Behaviors changed beyond the intended task
- Test commands and repeated tool calls

The vague request may cause Copilot to address missing option values, unknown short options, the `--` separator, or other error paths. If it does, send the following correction in the same Chat:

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

After completion, save the local result so that you can switch branches:

```powershell
git add bin/main.js test/unit/bin.test.js
git commit -m "demo: prepare bad session"
```

Pushing the presenter-specific branch is optional.

### Good session branch

```powershell
git switch -c demo/<presenter>-good demo-start
```

Start a separate, new Copilot Chat session and send:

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

Expected:

- Only the relevant areas of the two target files are read.
- One focused implementation is made.
- Only the requested validation commands are run.
- No follow-up correction is needed.

After completion:

```powershell
git add bin/main.js test/unit/bin.test.js
git commit -m "demo: prepare good session"
```

Keep both Chat sessions. If supported in your VS Code version, rename them:

- `bad - vague CLI request`
- `good - scoped CLI request`

---

## 3. Verify session history

Copilot session history belongs to the presenter and is not restored by cloning this repository.

In a new Chat, ask:

```text
UBB_DEMO_MARKEDでCLIの未知のオプションを修正した最近のセッションを示してください。
```

If the new sessions do not appear, run:

```text
/chronicle reindex
```

Business and Enterprise users may need the organization policy **Store local sessions in the Cloud** to be enabled.

---

## 4. Fifteen-minute demo flow

### 0:00-1:00 - Introduce the goal

Say:

> 今日の目的はCopilotの利用を減らすことではありません。同じ成果へ到達するまでの探索、訂正、再実行を減らすことです。

### 1:00-3:00 - Show the task

Show:

- `demo-start`
- `demo/bad-session`
- `demo/good-session`
- The CLI option parsing in `bin/main.js`

Explain that both sessions start from the same code and implement the same behavior.

### 3:00-6:00 - Show the bad session

Highlight:

1. The one-line vague prompt
2. Broad repository, GitHub, or history exploration
3. Initial over-implementation
4. Successful tests that still do not prove scope compliance
5. The user's correction
6. Re-editing and re-testing

Say:

> 最初の回答はテストまで成功しているため、一見すると良い結果です。しかし、依頼が曖昧だったため、必要以上の探索と実装が行われました。

### 6:00-8:00 - Show the good session

Highlight:

1. Current behavior and expected behavior
2. Two target files
3. Explicit non-goals
4. Exact validation commands
5. Focused reading
6. One edit and one validation pass

Say:

> 長いプロンプトを書くこと自体が目的ではありません。判断に必要な対象、非対象、完了条件、検証方法を最初に渡しています。

### 8:00-10:00 - Compare the paths to completion

| Measure | Bad session | Good session |
|---|---|---|
| Initial request | Vague | Scoped |
| Exploration | Broad | Two target files |
| Initial implementation | Includes non-goals | Minimal |
| User correction | Required | Not required |
| Edit and validation loops | Multiple | One |
| Final result | Meets requirement | Meets requirement |

The final `bin/main.js` implementation on the shared bad and good branches is the same. The regression tests are equivalent, with minor differences in placement and wording.

Optional comparison:

```powershell
git --no-pager diff --stat demo/bad-session..demo/good-session
git --no-pager diff demo/bad-session..demo/good-session -- bin/main.js test/unit/bin.test.js
```

### 10:00-12:00 - Analyze cost factors

In a new Chat or Copilot CLI session, enter:

```text
/chronicle
```

Choose the cost analysis item from the picker. GitHub's documentation currently shows the direct command as:

```text
/chronicle cost tips
```

Some Copilot CLI or extension versions may display `cost-tips`. Prefer the syntax shown by the current environment's `/help` and picker.

Discuss:

- File exploration
- Tool calls
- Continuation turns
- User corrections
- Re-editing and re-testing

Say:

> プロンプトの長さだけがコスト要因ではありません。曖昧さによって増えた探索、ツール実行、継続回数まで含めて確認します。

### 12:00-14:00 - Turn findings into prevention

Run:

```text
/chronicle improve
```

Then ask:

```text
提案されたInstructionsを次の基準で分類してください。

1. copilot-instructions.mdへ追加する
2. scoped instructionsへ追加する
3. テストまたはLintで強制する
4. 一度限りなので追加しない

分類理由と、追加する場合の最小限の文面を示してください。
ファイルはまだ編集しないでください。
```

Explain:

- Task-specific scope belongs in the prompt.
- Repeated repository-wide build rules may belong in repository instructions.
- Deterministic behavior belongs in tests or lint rules.
- One-time details should not increase every future prompt.

### 14:00-15:00 - Close

Say:

> 今日持ち帰るのは、最短プロンプトや最安モデルではありません。目的、対象、非対象、完了条件、検証方法を明確にし、実データから手戻りを減らす習慣です。

---

## 5. Pre-demo checklist

### The day before

- [ ] Open both saved Chat sessions.
- [ ] Confirm `/chronicle` is available.
- [ ] Run `/chronicle reindex` if necessary.
- [ ] Check Chronicle output for sensitive information.
- [ ] Capture fallback screenshots.
- [ ] Verify the demo with the same GitHub account and VS Code profile used for the presentation.

### Thirty minutes before

```powershell
git fetch origin --tags
git status
git branch -vv
git tag --list demo-start
```

- [ ] The worktree is clean.
- [ ] `demo-start` exists.
- [ ] The shared bad and good branches are visible.
- [ ] Notifications are disabled.
- [ ] Unrelated terminals and editor tabs are closed.
- [ ] No credentials, customer names, or private code are visible.

---

## 6. Troubleshooting

### Unit tests cannot find `lib/marked.esm.js`

Build before running the unit tests:

```powershell
npm run build
npm run test:unit
```

### Sessions do not appear

- Confirm that the same GitHub account is signed in.
- Confirm that session synchronization is allowed.
- Run `/chronicle reindex`.
- Ask for the repository and task by name.

### `/chronicle` is unavailable

- Enter `/` and inspect the available commands.
- Check `/help`.
- Switch to an interactive Copilot CLI session.
- Use saved Chat sessions and screenshots as the fallback.

### Chronicle does not compare the two expected sessions

Chronicle analyzes the presenter's broader session history and may not select only these two sessions. Ask explicitly:

```text
UBB_DEMO_MARKEDで未知の長いCLIオプションを修正した悪い例と良い例について、
探索、ツール実行、追加指示、再テストの違いを整理してください。
```

If necessary, show the two saved sessions directly and use Chronicle only for the broader improvement discussion.

---

## 7. Safety notes

- Do not use a shared Copilot account to reuse another presenter's session history.
- Do not include customer names, credentials, personal information, or private code in demo sessions.
- Do not claim that every high-cost session is wasteful; consider the result and the rework together.
- Do not apply every `/chronicle improve` suggestion automatically.
- Do not add one-time task details to always-on repository instructions.
- Do not quote a fixed AI credit price; pricing and model multipliers may change.
