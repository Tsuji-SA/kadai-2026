# 体験用リポジトリ（GitHubセミナー 発展編）

生徒になったつもりで課題を書き、Pull Request（PR）で提出する練習用のリポジトリです。
PRを出すと、GitHub Copilot が課題のルーブリックに沿って、日本語でヒントを書いてくれます。

> **このリポジトリは公開（public）です。** 書いたものは誰でも見られます。名前や学校名は書かず、ニックネームを使ってください。

くわしい手順（図つき）: [§4 生徒になって提出する](https://aretarumakan.github.io/g-apps_github-advanced/sec04.html)

## 提出のしかた

課題ごとにブランチを1本作ります。w1 なら `w1`、w2 なら `w2` です。自分のフォークの `main` には直接コミットしません。

### 最初の課題（w1）

1. 右上の **Fork** → **Create fork** を押す
2. 自分のフォークで `works/w1/hello.md` を開き、鉛筆のアイコンを押してあいさつを書く
3. **Commit changes...** を押し、**Create a new branch for this commit** を選んで、ブランチ名を `w1` にし、**Propose changes** を押す
4. **次に出る画面では、まだPRを出さない。** その画面の宛先は自分のフォークなので、先生に届きません
5. 自分のフォークのトップに戻り、左上のブランチを `w1` にして、**Contribute → Open pull request** を押す
6. 宛先（base repository）が `aretarumakan/kadai-2026` なのを確かめ、タイトルを `w1-ニックネーム` にして **Create pull request** を押す
7. 数分待つと、Copilot のレビューが付く
8. 直すときは、左上のブランチ切り替えで `w1` を選んでから編集してコミットする。PR は作りなおさない

### 次の課題（w2）

セミナーの途中で、先生が w2 を足します。足されたら、次のように進めます。

1. 自分のフォークの `main` で **Sync fork → Update branch** を押す
2. `works/w2/` を編集し、w1 と同じやり方で、ブランチ `w2` を作って PR を出す

## 中に入っているもの

| 場所 | 役割 |
|---|---|
| `works/w1/` | 課題 w1。ここに書いて提出する |
| `.github/instructions/w1.instructions.md` | 課題 w1 のルーブリック。Copilot はこれに沿ってヒントを書く |
| `.github/copilot-instructions.md` | すべての課題に共通の、ヒントの書き方 |
| `.github/workflows/copilot-review.yml` | PR が届いたら、Copilot をレビュアーに指名する係（GitHub Actions） |

ヒントは成績ではなく、自分で作品をよくするための参考です。評価は先生が行います。

## ライセンス

MIT（[LICENSE](LICENSE)）
