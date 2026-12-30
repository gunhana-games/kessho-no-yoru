# 決勝の夜

漫才の日本一を決める夜。笑いがおさまりかけた瞬間に、次のボケ。
早いと笑いにかぶって聞こえない。遅いと会場が冷める。
審査員7人の点数で上位3組に入り、最終決戦で優勝をめざす。ブラウザで遊べる無料ゲームです。

▶ **遊ぶ：https://gunhana.com/kessho-no-yoru/**（まだ公開していない）

大会・審査員・出場する組・ネタは、すべてこのゲームの中だけの物です。
ネタは6本（おかんの好きな給食・はじめての海外旅行・彼女のお父さんにあいさつ・電車の車掌さん・コンビニの店員・盗まれたビニール傘）。1本は1つの題材で通し、登場のたびにくじで決まる。
漫才の決勝でよく見る「型」（行ったり来たり・心配性・コント漫才・なりきり・妄想が止まらない）を借りて、セリフはすべて新しく書いた。実在の芸人さんのネタの文は使っていない。

## 遊び方

- 出番をくじで引く（1〜10番目）。1番手は会場が冷えていて、後ろほどあたたまっている。
- ネタの持ち時間は4分（本当の時間では60秒）。下のボタンでボケる。パソコンは 1・2・3・4 キー。
  - **小ボケ**：すぐ出る。笑いは小さい。会場を少しあたためる。
  - **大ボケ**：前ふりが長い。笑いは大きい。会場が冷えている（白い線より左）と、すべる。
  - **天丼**：最初に出した大ボケのくり返し。1回目は小さく、3回目が一番大きい。4回目からは出がらし。続けて出すと弱い。
  - **もうええわ**：ネタを終える。
- ボタンを押すタイミングが腕の見せどころ。
  - 笑いが3割ほどまで引いてから押すと「ぴったり」。続けるほど、笑いが大きくなる。
  - 笑いが大きいうちに押すと「かぶった」。次のボケが弱くなり、会場も冷める。
  - 引ききってから待たせると「間があいた」。だまっている間、会場が冷めていく。
  - 笑いは、引きかけてもう一度わくことがある。
- 持ち時間をこえると減点。5秒（画面の時計で20秒）こえると打ち切り。
- 審査員7人には好みがある（かぶらない・天丼・時間ぴったり・間・大ボケ・後半の盛り上がり・手数）。
- 10組の上位3組が最終決戦へ。もう1本やって、審査員7人が1組を選ぶ。

## 月額メンバーのおまけ

- 月550円：衣装の着せかえ7種類（2026年の決勝の夜の衣装をもとにした、2人で別々の服。ゲームの中では名前を出さない）、会場「敗者復活戦」（勝てばそのまま決勝へ）、結果の画像に「★ サポーター」。
- 月1,100円：会場「1回戦」（持ち時間2分）、「準決勝」（笑いが長く残る）。
- これまでの得点の記録は無料。

## ファイル

- `index.html` … ゲーム本体（絵は全部コードで描いている）
- `scenes.js` … 数値（笑いの長さ・判定・点数・会場）と、ネタ・審査員・称号のことば
- `audio.js` … 効果音を埋めこんだもの（手では直さない）
- `font.js` … 使う文字だけを書体から取り出して埋めこんだもの（手では直さない）
- `img.js` … 審査結果などの背景の絵を埋めこんだもの（手では直さない）。結果の画像を、ダブルクリックで開いた時にも作れるように、ファイルではなく埋めこみにしている
- `絵のプロンプト.md` … 背景の絵を作った時のことば
- `assets/*OFL.txt` … 書体のライセンス文（書体といっしょに置く決まり）
- `tools/` … 音・書体・画像を作り直す道具（**公開しない**）
- `素材_音/` `素材_書体/` … 元のファイル（**公開しない**）
- `ogp.png` / `icon.png` … SNSのカード画像とアイコン

## 素材（すべて商用利用OK・作者名の表示は不要。出囃子は表示が任意なので、ゲーム内には出していない）

| 素材 | 作者 | ライセンス | 出どころ |
|---|---|---|---|
| 書体 Dela Gothic One（題・点数） | The Dela Gothic Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/delagothicone |
| 書体 Shippori Mincho B1（審査員・発表） | The Shippori Mincho Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/shipporiminchob1 |
| 書体 RocknRoll One（セリフ） | The RocknRoll Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/rocknrollone |
| 書体 Zen Maru Gothic（ボタン・説明） | The Zen Maru Gothic Project Authors | SIL Open Font License 1.1 | https://github.com/google/fonts/tree/main/ofl/zenmarugothic |
| 客席の笑い（小・中） Sitcom Laughter 9x, Small Audience | Kinoton | CC0 | https://freesound.org/s/383207/ |
| 客席の笑い（大） Crowd laughters & clap.wav | （退会したユーザー） | CC0 | https://freesound.org/s/346688/ |
| 拍手（笑いに重ねる） 100 applause.wav | leo153 | CC0 | https://freesound.org/s/338259/ |
| 拍手（ネタ終わり） Medium Crowd Clapping 5 | jentlemen | CC0 | https://freesound.org/s/432334/ |
| 審査結果・順位・結果の画像の背景の絵（2枚） | このゲームのために作成（Codex＝ChatGPT の画像生成） | 自作（ChatGPT の規約で、作った絵は利用者の物） | `絵のプロンプト.md` |
| 出囃子 Protocol Breaks（トラック2 ショート版の頭7秒） | MFP【Marron Fields Production】 | OpenTracks（旧 DOVA-SYNDROME）音源利用ライセンス（商用OK・ゲームOK・表示は任意） | https://opentracks.com/bgm/detail/23606 |
| ツッコミ・点数・ドラムロール・ジャジャーン・歓声・会場のざわめき・風・時間切れ・敗退（pa1／punch-middle2／drum-roll1／roll-finish1／jajean1／people-performance-cheer1／stadium-buzz1／gust-wind1／shock1／chan-chan1／shine1） | 効果音ラボ | 効果音ラボの利用規約（商用OK・表示不要） | https://soundeffect-lab.info/ |

- Freesound の4つは、2026-12-20 に各ページの「Creative Commons 0」の表示を確かめた（使ったのは各ページの試聴用 mp3）。
- 効果音ラボの音は、ほかのゲームのフォルダにあった物を写した。
- 出囃子は 2026-12-20 に OpenTracks の配布ページから無料でダウンロードした。規約の「ゲーム」の記事で、ブラウザゲームへの組み込みとゲーム動画への使用が認められていることを確かめた。ファイルのままは置かず、`audio.js` に変換して埋めこんでいる（規約の「音声ファイルを取り出しやすいまま使わない」に合わせるため）。音源そのものの再配布は禁止。
- `素材_音/` の 581528.mp3 と 507983.mp3 は、試しただけで使っていない。
- **作者名の表示が必要な素材（CC-BY など）は使っていない。** 書体は、ライセンス文（`assets/*OFL.txt`）をいっしょに置く決まりがある。作りかえた書体なので、名前は `KyDela` / `KyMin` / `KyRock` / `KyMaru` にしてある。
- BGM はない（漫才の間は曲が流れないので）。

## 作り直し方

- 画面に出る文字やネタを足した時：`PYTHONIOENCODING=utf-8 python tools/build_font.py 素材_書体 .` → `index.html` の `font.js?v=` を1つ増やす。
- 背景の絵を作り直す時：`python tools/codex_image.py 1 bg_score`（Codex でユーザーの ChatGPT を使う）→ `PYTHONIOENCODING=utf-8 python tools/build_bg.py .` → `img.js?v=` を1つ増やす。
- 効果音を入れかえる時：`tools/build_audio.py` の表を直して `PYTHONIOENCODING=utf-8 python -I tools/build_audio.py .` → `audio.js?v=` を1つ増やす。
- `scenes.js` を直した時：`index.html` の `scenes.js?v=` を1つ増やす。
- カード画像：`PYTHONIOENCODING=utf-8 python tools/build_images.py .`

## 確認用

- `?seed=123` を付けると、毎回同じ展開になる。
- 音を切る：右上の「音」ボタン（`localStorage` の `kessho-mute`）。
- コンソールの `DBG`：`DBG.run`（今の回）、`DBG.ph`（場面）、`DBG.press("small")`、`DBG.advance()`。`DBG.auto = false` にして `DBG.step(1/30)` で時間を手で進められる。
- 自動プレイで測った点（200回ずつ、出番が真ん中の時）：うまく待つ 660〜673、人なみ 631〜655、雑 594〜645、連打 約600。ほかの組は平均638、3位の線は650前後。

## ほかの言語（英語・中国語・韓国語）

- 最初の画面のボタン（`data-gh-lang`）で切りかわる。`lang/` と `howto/<言語>/` は道具で作った物なので、手で直さない。
- 訳の元は `アプリ/tools/lang/dict/kessho-no-yoru/`。作り方は `アプリ/tools/lang/書き方.md`。文や遊び方を変えたら、訳も足して作り直す。
- `lang/` の書体は Google Fonts の物（SIL Open Font License 1.1 など。作者と出どころは `lang/LICENSE.txt`）。
