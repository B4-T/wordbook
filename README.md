# 単語帳アプリ（AI駆動開発 実習）

輪講「AI駆動開発」の実習用リポジトリです。
コーディングエージェント **Codex CLI** を使って、情報の用語を4択で出題する単語帳アプリ（Python）を作ります。

| ファイル | 内容 |
| --- | --- |
| `requirements.md` | 要件定義書（課題1で Codex に渡す） |
| `words.csv` | 用語データ（30語） |
| `README.md` | この手順書 |

## 0. 必要なもの

| もの | 確認のしかた |
| --- | --- |
| Python 3.10 以上 | `python --version` |
| Git | `git --version` |
| ChatGPT アカウント | Free プランでも Codex を使えます（[詳しく](https://help.openai.com/en/articles/11369540-codex-in-chatgpt)） |

コマンドは、Windows では **PowerShell**、macOS / Linux では **ターミナル** で実行します。

## 1. リポジトリを取得する

```
git clone https://github.com/B4-T/wordbook.git
cd wordbook
```

> 「Code → Download ZIP」ではなく、必ず `git clone` で取得してください。
> Git の履歴があると、Codex の `/review` で変更点をレビューできます。

### 仮想環境を使う場合（任意）

この実習では Python の標準ライブラリだけを使うので、仮想環境がなくても進められます。
普段の Python 環境と分けておきたい人は、各自の判断で仮想環境（venv）を使ってください。

`wordbook` フォルダで仮想環境を作ります。

```
python -m venv .venv
```

仮想環境を有効にします。

**Windows**（PowerShell）

```
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```
source .venv/bin/activate
```

- 有効にしたら、**同じターミナルで** `codex` を起動してください。Codex が実行する `python` も、仮想環境のものになります。
- `.venv` フォルダは `.gitignore` に入っているので、Git の管理には含まれません。
- 終わったら `deactivate` で元に戻せます。
- 詳しくは公式の説明を参照してください：[venv（Python ドキュメント）](https://docs.python.org/ja/3/library/venv.html)

## 2. Codex CLI をインストールする

**Windows**（PowerShell）

```
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

**macOS / Linux**

```
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

npm や Homebrew を使っている人は、次の方法でも入れられます。

```
npm install -g @openai/codex
brew install --cask codex
```

インストールが終わったら、**ターミナルを開き直して**から次へ進みます。

## 3. 起動してサインインする

1. `wordbook` フォルダで Codex を起動します。
   ```
   cd wordbook
   codex
   ```
2. 初回は **Sign in with ChatGPT** を選び、ブラウザで ChatGPT にサインインします。
3. フォルダを信頼するか聞かれたら、許可します。

## 4. 動作を確認する

Codex の入力欄に次のように入力します。

```
このフォルダにあるファイルを教えて
```

`requirements.md` と `words.csv` が挙がれば準備完了です。`/quit` で終了します。

## 5. 使うときの注意（Free プラン）

OpenAI の規約と公式ヘルプのうち、実習に関係するものだけをまとめました（2026年11月29日時点）。

### 使える量には上限がある

- Free プランにも使用量の上限があります。上限に達すると、リセットされるまで使えなくなることがあります。
- 残りの量は、Codex の中で `/status` を入力すると確認できます。
- 指示は要点をまとめて出し、課題が変わったら `/new` で新しいチャットにすると、使う量を抑えられます。

### 入力した内容は学習に使われることがある

- Free プランでは、会話を AI の学習に使う設定が**最初からオン**になっています。この設定は Codex にも適用されます。
- オフにするには、ブラウザで ChatGPT を開き、**Settings（設定）→ Data controls（データコントロール）→ Improve the model for everyone** をオフにします。
- オフにしていても、回答に 👍／👎 のフィードバックを送ると、その会話全体が学習に使われることがあります。

### 渡してよいものだけを渡す

- Codex は、起動したフォルダのファイルを読みます。`wordbook` フォルダ以外で起動しないでください。
- パスワード、API キー、他人の個人情報は、指示文にもフォルダにも入れないでください。
- 入力した内容の責任は自分にあります。使う権利のあるファイルや文章だけを渡してください。

### 出力は自分で確かめる

- AI の出力は正しいとは限りません。規約でも、使う前に正しいかどうかを自分で確かめることが求められています。
- テストを実行し、`python wordbook.py` を自分で動かして確かめてください。

### アカウントは自分のものを使う

- アカウントを他の人と共有したり、他の人のアカウントを借りたりしてはいけません。
- 大学などの組織のメールアドレスで登録すると、そのアカウントが組織の管理下に入ることがあります。

### 参考（公式）

- [利用規約（Terms of Use）](https://openai.com/policies/row-terms-of-use/)
- [利用ポリシー（Usage Policies）](https://openai.com/policies/usage-policies/)
- [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
- [Data controls in ChatGPT](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt)
- [How your data is used to improve model performance](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance)

## 困ったとき

- `codex` が見つからない：ターミナルを開き直してから、もう一度 `codex` を実行してください。
- Windows で `Activate.ps1` を実行すると「スクリプトの実行が無効」と表示される：次のコマンドを実行してから、もう一度有効にしてください（Python ドキュメントの手順）。
  ```
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  ```
- うまくいかない場合は、公式の手順も確認してください：[Codex CLI（OpenAI）](https://github.com/openai/codex)

---

ここから先の課題の進め方は、実習のスライドに沿って進めます。
