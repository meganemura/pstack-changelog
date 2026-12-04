# pstack の変更履歴

cursor/plugins にあるプラグイン [pstack](https://github.com/cursor/plugins/tree/main/pstack) の変更を、`pstack/plugin.json` の version ごとにまとめたものです。
1 つの項目には、前の version が上がったあとから、その version に上がったコミットまでの変更が入ります。
pstack 本体には変更履歴がないので、コミットを読んで書いています。
2026-10-20 より後の最初の version から始めています。

[English](CHANGELOG.md)

## 0.15.51 - 2026-12-03

[コミット](https://github.com/cursor/plugins/compare/eb55343ae3a4...aa9d1dfec8a1)

### 追加

- `/no-prose`: エージェント向けの markdown(`AGENTS.md`、`CLAUDE.md`、`.cursor/rules/**`、`.cursor/skills/**`、設計の文書)を見直す新しいスキル。コードやチェックがもう守らせている文は消す。機械で守らせられる決まりはコード・型・lint・テストに置きかえる。残った文は、目かくしで 3 通りを比べる試験に通ったときだけ残す。poteto-help のレシピ、README、「Make it yours」ガイドにものせた。(#1422)
- poteto-help のレシピに `/reframe` をのせた。(#1422)

### 変更

- poteto-mode の Eval プレイブック: 試験の大きさを変更の大きさに合わせる(機械的な直しなら本格的な試験はしない)。タスク・チェック・合格ラインを先に決め、変えていない対照と比べる。合うときは、関係ない作業への悪影響を見るタスクと、一部だけ外して比べる試験も足す。まず機械的なチェックで採点し、判定役は必要なときだけ別の会社のモデルを使う。2 つを比べるときは A/B の順を入れかえ、長い答えが勝ちやすくないかも見る。ほかに、最初に元のままで 1 回試す、ぶれで結果が変わりそうなら 2 回以上試す、ログで指示どおりか・ほかの結果を見ていないかを確かめる、人が読む出力は目かくしの組で見せる、が加わった。(#1422)

## 0.15.50 - 2026-11-30

[コミット](https://github.com/cursor/plugins/compare/4d5593ed7f5d...eb55343ae3a4)

### 変更

- `/statechart`: スキルの説明文を短く、わかりやすくした。動きは変わらない。(#1389)

## 0.15.49 - 2026-11-28

[コミット](https://github.com/cursor/plugins/compare/9e278fe4d4ec...4d5593ed7f5d)

### 追加

- `/statechart` が TLA+ のモデルに加えて Lean 4 の証明も扱えるようになった。`FILE.lean THEOREM` を渡すと、補題のつながりと証明の木を Mermaid の図にして、ふつうの英語で説明する。まだ証明できていない所、失敗している手順、ネイティブコード、自分で足した公理に印をつける。(#1366)
  - ファイルは Lean `v4.34.1` に固定されているか、`lean-toolchain` がないものに限る。
  - `--view FILE` でわかりやすい言い方に置きかえられる。`--tactics` で証明の箱に元のタクティクの行を戻せる。
  - Lean は `LEAN_SYSROOT`、`PATH` の `lean` と `lake`、`mise` で入れた固定版、の順に探す。
  - `.tla` に `--tactics` を、`.lean` に `--config` を付けると終了コード 2 で止まる。

## 0.15.48 - 2026-11-23

[コミット](https://github.com/cursor/plugins/compare/2dd5c0ccc5b2...9e278fe4d4ec)

### 変更

- `/reframe`: 説明がいくつかの問題のどれにも読めるときは、考えられる 2〜3 個を、それぞれの用語と見分け方つきで並べる。そのうえで、一番ありそうなものの用語を理由つきで教える。(#1326)

## 0.15.47 - 2026-11-23

[コミット](https://github.com/cursor/plugins/compare/0b46ec399d55...2dd5c0ccc5b2)

### 追加

- `/reframe`: 作りたいものをうまく言葉にできないときに使う。手元のファイルと自分の言葉から始めて、専門家が使う用語を 8〜12 個、作るものへの影響が大きい順に出す。どの用語も、説明のどの部分を指すかと、リンクを確かめた実在のプロジェクトにひもづく。近い分野 2〜3 個から用語を借りて、たとえが合わなくなる所も書く。最後に、新しい用語で説明を書き直す。`/reframe` と打ったときだけ動く。(#1324)

## 0.15.46 - 2026-11-19

[コミット](https://github.com/cursor/plugins/compare/dd24b6707267...0b46ec399d55)

### 修正

- `/statechart` が Windows でそのまま動くようになった。`/bin/sh` を使わなくなり、TLC の出力の改行 `\r\n` も読めるようになった(前はこのせいで、破れたルールが見えなくなることがあった)。(#1292)

## 0.15.45 - 2026-11-19

[コミット](https://github.com/cursor/plugins/compare/e58dd0436005...dd24b6707267)

### 変更

- arena、poteto-mode、setup-pstack の相談役の席のうち Gemini の席を `gemini-4-neon-xhigh` で動かす。setup-pstack は保存済みの `gemini-4-neon-high` を xhigh に直す。(#1284)

## 0.15.44 - 2026-11-19

[コミット](https://github.com/cursor/plugins/compare/2f87c854fe3e...e58dd0436005)

### 変更

- Gemini の席を Gemini 4 Carbon から `gemini-4-neon-high` に変えた。setup-pstack は保存済みのほかの `gemini-4-*` もこれに直す。(#1283)

## 0.15.43 - 2026-11-16

[コミット](https://github.com/cursor/plugins/compare/bf0c7cd80abd...2f87c854fe3e)

### 追加

- `poteto-mode/worker.md`: 起動されたエージェント全員が守る決まりを書いたファイル。誰のために動くのか、最初の指示の基準がすべてであること、人に質問しないこと、PR はレビュー可能な状態で出すこと、PR のタイトルと本文の形、などが書いてある。エージェントに渡す最初の指示の 1 行目で、このファイルを絶対パスで指す。(#1249)

### 変更

- モデルの使い分けを Opus 中心にして、上限を xhigh にした。(#1249)
  - コード、文章、判断は `claude-opus-5-5-xhigh-fast`。ちょっとした修正、swarm の作業役、確認は `claude-opus-5-5-high-fast`。
  - 相談役の席以外で Fable 5.2 を使うのは、ユーザーが名前を出したときか、同じ指示で Opus 5.5 xhigh が 2 回失敗したときだけ。「一番むずかしい作業」の役はなくなった。
  - どの役も xhigh より上では動かない。Opus 5.5 はいつも `-fast` 版を使う。
  - arena の審判の候補から Fable を外した。Opus と同じ会社のモデルだから。
  - セカンドオピニオンと作業の見直し役は、別の会社のモデルを使う。
  - setup-pstack は `# defaults: 3` を書き、予算を 3 段階(large、medium、small)から選ばせる。古い設定ファイルは次に動かしたときに直す。
- `reflect` を短い 1 ファイルにして、サブエージェントを使わなくした。`plugins/cache/` の下のスキルは書きかえない、PR も push もしない、という決まりはそのまま。(#1249)
- `architect` を短い指示にした。変更がふれる所を全部たどり、形を 2 つ描いて、1 つ選ぶ。大きい設計や意見が分かれる設計は `arena` に回す。(#1249)
- poteto-mode の説明を短くした。合う playbook があれば、その手順をまず todo に写す。大きい作業、あちこちにまたがる作業、人が見ていない作業は figure-it-out に回す。(#1249)
- 原則スキル 14 個、unslop、technical-writing、PR を出す・Babysit・何段階かの計画の playbook の説明を短くした。unslop のルール番号は変えていない。(#1249)
- arena の作業役と審判の手順を短くした。(#1249)

### 削除

- Orchestrate の playbook。大きい計画の作業は figure-it-out に回す。(#1249)
- `check-plan.mjs` とそのテスト。(#1249)
- setup-pstack の reflect の役と architect の作業役。(#1249)

## 0.15.42 - 2026-11-14

0.15.37〜0.15.41 は 1 つのプルリクエストの中の途中の番号で、main には単独で入っていない。

[コミット](https://github.com/cursor/plugins/compare/c742dd61706f...bf0c7cd80abd)

### 変更

- 標準のモデルを Fable 5.2、Opus 5.5、Gemini 4 Carbon にした。Grok 4.7 は標準から外れた。setup-pstack は目印の行を書き、古い標準の値を新しい値に直す。(#1236)
- `sharpen`: 書き直したプロンプトで、実験で決められることは試作して、見た結果から案をすすめるようにエージェントに頼む。製品や好みの判断はユーザーに残す。(#1236)
- `why` を短い 1 ファイルにした。コードの裏にあるコミットと PR の議論から答え、書いた人の言葉を引用し、推測には印をつけ、記録からわからないことはそう言う。調査役やまとめ役、参照ファイルはなくなった。(#1236)
- `how` を、読むだけのサブエージェントを 1 つ起動する 1 ファイルにした。poteto-mode は `how` を使わなくなり、playbook ではエージェントが自分でコードをたどる。(#1236)
- `recall` は情報源ごとに自分で調査役を起動する。(#1236)

### 修正

- `/statechart` は SANY が仕様を読めないとき、Java のスタックトレースではなく、仕様の行と列を出す。(#1236)
- `/statechart` の図で、外から親の状態に入る矢印を親のふちで止めるようにした。前は矢印が親のタイトルを横切ることがあった。(#1236)

## 0.15.36 - 2026-10-27

[コミット](https://github.com/cursor/plugins/compare/ab1f702ce8e8...c742dd61706f)

### 変更

- Orchestrate の playbook が、orch のコマンドではなく、まとめ役自身の道具で動くようになった(作業役は Task、状態は Project の tracker と store、PR と CI は通知の購読)。(#1043)

### 削除

- orch のスクリプトとテスト。(#1043)

## 0.15.35 - 2026-10-27

[コミット](https://github.com/cursor/plugins/compare/164ced10fa57...ab1f702ce8e8)

### 変更

- poteto-mode は、最初のメッセージ、指示、PR、最後の報告で、ユーザーの目的を言い直す。指示の追加と再開はバックグラウンドで行う。Task ツールがモデル名をはねたら、次の候補を順に試す。数字を測る前に Explain the Number を使う。(#986)
- Autopilot の playbook: PR を止めるのは、実行や間違った説明の行で問題が見えたときだけ。終わった単位ごとに push する。言い回しだけの変更には確認役をつけない。Autopilot-stack は、マージしない Autopilot-full になった。積み重ねた PR は親のブランチの上に rebase する。(#986)
- `interrogate`: 指摘は実行して証明する。まとめ役は、もう一度動かして確かめられた指摘だけを残す。(#986)
- `arena`: はねられた作業役の席は外すか入れかえる。審判はいつも親と別の系統のモデルから選ぶ。選べないときは審判を飛ばす。(#986)
- `ketchup-video` は各スライドに字幕をつけ、表示する長さをファイルから測る。(#986)
- `principle-explain-the-number`: 動かす前に判断を書いておく。(#986)

### 修正

- macOS で、止めた作業プロセスの片付けが終わる前に statechart のテストが失敗することがなくなった。(#981)

## 0.15.34 - 2026-10-26

[コミット](https://github.com/cursor/plugins/compare/7c7bde7033df...164ced10fa57)

### 修正

- `/statechart` が `C!Up` のような名前付きのアクション名を、性質の反例でも省略せずに読む。これで INSTANCE のアクションでもループが図と報告に残る。(#982)

## 0.15.33 - 2026-10-26

[コミット](https://github.com/cursor/plugins/compare/b1a129891c49...7c7bde7033df)

### 変更

- `/statechart` を TypeScript のコンパイラに作りかえた。`statechart SPEC.tla` の 1 コマンドで、TLC でモデルを調べ、Mermaid の図を描き、破れたルールごとに一番短い道筋を出す。POSIX の起動スクリプトが Node 22.18 以上、Bun 1.1.5 以上、Deno 2.0 以上のどれかを選ぶ。ビルドはいらない。図から TLA+ のひな形を作る機能、仕様とコードを照らし合わせる機能、修正済みの印はなくなった。(#977)
- Claude Code へのインストールの説明に、ほかの会社のマーケットプレイスのプラグインは自動で更新されないことと、自動更新を有効にする手順を書いた。(#806)

### 修正

- `reflect` がプラグインのキャッシュに書きこまなくなった(更新のたびに消えていた)。キャッシュのスキルは `.cursor/skills/` か `~/.cursor/skills/` にコピーしてから直し、承認の前に置き場所を見せる。PR も push もしない。(#800)
- watch-pr: 積み重ねた PR を探すとき、フォークのブランチと同じ名前のブランチを区別する。待つ時間を締め切りまでにおさえる。(#801, #802)
- check-plan: バッククォート 2 個以上のインラインコードを正しく読む。(#803)
- orch: ブランチの PR は、閉じた・マージ済みの古いものより、開いているものを選ぶ。(#804)
- worktree-audit: GNU の `stat` と `date`(Linux、Homebrew の gnubin)でも動く。(#805)
- swarm: Phase A の番号を 1〜4 にそろえ、Phase D がない表を指していたのを直した。(#807)

## 0.15.32 - 2026-10-23

[コミット](https://github.com/cursor/plugins/compare/642289e6b1eb...b1a129891c49)

### 追加

- `/ketchup-video`: `/ketchup` の追いつき報告を、音のない短いスライド動画にする。自分の判断を待っていることは、動画の下に文字で出す。(#797)

### 変更

- 生成された verify スキルが、モデル検査の結果を `/statechart` で読むようにエージェントに伝える。(#794)

## 0.15.31 - 2026-10-23

[コミット](https://github.com/cursor/plugins/compare/eb4db2b55b2b...642289e6b1eb)

### 変更

- `/statechart` の PNG を、Mermaid CLI ではなく Pele と resvg で描く。`TLA2TOOLS` がないときは mise で TLC を入れる。(#791)
- `/statechart` はルールごとに CPU の数だけ TLC の作業役を使って調べる。ルールが破れていたら作業役 1 つで調べ直し、毎回同じ一番短い道筋を出す。PROPERTY も 1 つずつ別に調べる。(#776)
- `--against` では、合意した仕様にそのバグがもう書いてあるかを示す。`--fixed` か `--against` では、どのファイルの何行目かのコメントがない条件を一覧にする。(#776)
- `--config`、`--fixed-config`、`--against-config` を足した。(#776)

### 修正

- `/statechart` は、もう一方のモデルにない変数をラベルの対応表が読んだとき、黙ってまちがった答えを出さずに止まる。合意した設定で調べていないルールは「調べていない」と書く。(#776)
- `/statechart` は、TLC が報告中に例外を出しても結果を残す。出力フォルダに名前の変更で移せないファイルシステムでは、コピーで置く。(#776)
- INVARIANT と PROPERTY の両方に書かれたルールは 1 回だけ調べる。(#776)

## 0.15.30 - 2026-10-21

[コミット](https://github.com/cursor/plugins/compare/88d47514b82e...eb4db2b55b2b)

### 追加

- `/statechart`: TLA+ のモデルを Mermaid の状態遷移図にする。TLC で読み手のルールを不変条件として調べ、状態ごとに動くか壊れているかの印をつけ、反例の種類ごとに番号つきの道筋を描く。(#741)
</content>
