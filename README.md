# トナカイと5つの塔
とびだす絵本の3D世界で5教科の問題に答え、プレゼントを取り返すクリスマス学習RPG（中学生向け・登録不要・Chromebook／スマホ）。

- 遊ぶ：`index.html`（同じフォルダの `world.js`・`img/assets.js`・`audio/` が必要）。公開先 https://choppermoon1623-tech.github.io/tonakai-5tou/
- 直す：`src/` を編集して `python _work/build.py`。問題は `src/questions.js`（C=1つ選ぶ・O=並べる・S=すべて選ぶ・G=数学の自動生成、引数は 学年・むずかしさ）。直したら `node _work/qcheck.js`
- 絵：`img/raw/*.png`（背景マゼンタの元絵）→ `python _work/assets.py`。依頼文は `_work/img-codex*.md`・`_work/agy-*.md`
  - Codex：敵11・背景7・贈り物10・塔6 ／ Antigravity（Nano Banana）：ポロ4・ロゴ・物語3
- 曲：`python _work/music.py [tree|battle|boss|ending]`（著作権の切れた曲・伝承曲の自前編曲 → MuseScore）
- 試験：`python _work/play.py 学年 まちがえる割合 [幅 高さ]`（最初から最後まで自動で遊ぶ）、`python _work/shots2.py`（場面の撮影）
- 記録は端末の localStorage（`tonakai5tou-v1`）だけ。外部への送信なし。`?no3d` で3Dなし版
