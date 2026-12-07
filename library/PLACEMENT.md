# 図書館の箱庭 — 組み立てメモ (2026-12-07)

## ページ
- `assembly_index.html` — three.js r160 を `vendor/` に同梱（CDN不使用）。
  ローカル確認用サーバー: `http://localhost:8902/assembly_index.html`
  視点パラメータ: `?view=front|left34|right34|top|close|lib|rin`、`&clean=1` でUI非表示、`&still=1` で静止画モード。
- 記録スクリーンショット: `assembly_front.png`、`assembly_left34.png`

## 原本（無加工・触っていない）
`~/workspace/library_hakoniwa/models/` の4ファイル、合計387MB。
- miniature_doll_rin_seated.glb — 86.9MB / 2,671,202 tris
- miniature_doll_shiro_seated.glb — 128.1MB / 4,021,776 tris
- miniature_doll_librarian_standing.glb — 36.2MB / 869,516 faces
- miniature_library_room_diorama.glb — 135.3MB / 4,246,024 faces（椅子なし再生成版）

## 軽量化コピー（プレビュー用のみ）
`models_lite/` — weld → simplify 比率0.2 → テクスチャ1024px → Draco圧縮。
合計19MB / 2,361,674 tris（原本の20%）。
- rin 4.2MB / 534,240 tris
- shiro 5.4MB / 804,350 tris
- librarian 3.2MB / 173,900 tris
- room 5.5MB / 849,184 tris

## 実測値（room scale 1）
- 部屋 bounds: x [-0.972, 0.948], y [-0.744, 0.741], z [-0.664, 0.673]
- 室内フロア: **y = -0.623**（上向き面スラブ最強ピーク -0.64〜-0.62、座席位置・司書位置でプローブ確認: -0.624 / -0.623 / -0.617）
- テーブル上面: **y = -0.30**、中心 (-0.02, 0.14)、x [-0.26, 0.21]、z [-0.04, 0.40]
- 人形 minY: rin/shiro -0.951、司書 -0.949（全モデル原点中心・正規化高さ約1.90）
- 前面は +Z 側が開放、背面壁は z ≈ -0.66

## 最終配置（posY = floor - minY × scale で接地）
| piece | position [x, y, z] | scale | rotY |
|---|---|---|---|
| room | [0, 0, 0] | 1 | 0° |
| rin | [-0.32, -0.271, 0.14] | 0.37 | +63° |
| shiro | [0.26, -0.271, 0.14] | 0.37 | -63° |
| librarian | [0.10, -0.167, -0.36] | 0.48 | 180° |

- 司書は最初 0.40 で作ったが、頭が凛とほぼ同じ高さで参照画より低かったため 0.48 に上げた。
- 喫茶店の最終値（凛 [-0.289,-0.403,0.375] scale 0.33 rotY 63°、シロ [0.203,-0.433,0.375] scale 0.33 rotY -63°）を向きの基準に流用。ローカル前方 +Z の前提で一致を確認済み。

## レンダー確認済み（headless Chromium + SwiftShader）
- front / left34 / right34 / top / lib（司書クローズアップ）/ rin（凛クローズアップ）
- 確認済み: 凛左向き・シロ右向きで対面、椅子は各人形のもののみ（部屋モデルに椅子なし）、
  椅子・ブーツがフロアに接地、テーブル貫通なし、司書は後方書棚向きで本に手を伸ばす姿勢、
  顔の特徴あり（right34での白飛びは照明角度によるもので、クローズアップでは目・口あり）。
- 参照画との残差:
  - 部屋モデル自体のレイアウト: 中央窓下が低いキャビネット、床に大きな赤い絨毯（参照画は木床・苔）。配置では直せない。
  - 司書のポーズはモデル由来で片手で上の棚に手を伸ばす形。参照画は両手で本を持つ形。
  - 正面は隅がやや暗い（露出1.25に上げ済み）。
