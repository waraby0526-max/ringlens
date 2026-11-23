# ringlens — 輪っか系アプリ (Quest 3 WebXR)

トンネル (Pinggy) 不要の固定URL配信版。GitHub Pages で公開。

- 一覧: https://waraby0526-max.github.io/ringlens/ring_index.html
- RingLens 本体: https://waraby0526-max.github.io/ringlens/ (index.html)

## ファイル
- `index.html` — RingLens 本体 (輪を0.6秒キープ → 切り抜き → Gemini認識)
- `gum.html` — RingLens 抜け道カメラ版 [fist10]
- `portal.html` — 輪ポータル (仮想ルーム＋裏世界ハント)
- `ud_passthrough.html` — 裏世界パススルー
- `mimic.html` — 擬態ハンター (輪で暴く)
- `reigan_target.html` — 霊ガン的当て (照準調整用。本体と同じ判定・補正、着弾記録と推奨補正値、骨格ハンド表示、Quest上調整モード [target2])
- `lens.html` / `lens3.html` / `lens4.html` — リングレンズ系 (重ねた写真パネルを輪で覗く。各ページに同名ペアPNGが必要)
- `room_movie.mp4` / `monster.glb` — portal / ud_passthrough 用素材
- `ring_index.html` — ページ一覧

正本は `~/workspace/quest3/ringlens/webxr/` (凛のVM)。更新時は正本を直してから
このフォルダ (`~/workspace/ringlens_pages/`) へコピーし、GitHubへ再アップロードする。
