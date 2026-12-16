# まおフォン

Android One S2 に常時表示する Web マスコット。GitHub Pages で公開している。

- 公開 URL: https://shino26kun.github.io/mao-phone/
- 表示端末: Android One S2（常時給電前提）。加湿器の確認カメラも兼ねる
- 現行: v65（2026-12-16）

## キャラクター

まお / ルナ / ミク / レム / ブレッディ / キリ / ゆい / すみれ / 実写まお / 実写ゆい。素材は `chars/<キャラ名>/` に配置する。
実写まお・実写ゆいの素材は暗号化（`.enc`）して配置し、合言葉を保存した端末だけ復号して表示する。合言葉は調整パネル入力か、QRコードのスペースにある解錠用QR（URLフラグメント）で端末に保存される。QRコードのスペースは公開共有しない。

- 静止画: `base.webp` / `blink.webp` / `smile.webp` / `pose1〜7.webp` / `sleep.webp`
  （1152×2048、RGB WebP、淡い装飾背景を焼き込み。sleep は背景透過）
- 動画: `idle.mp4` / `greet.mp4` / `sleep.mp4` / `break_look.mp4`
  （704×1248、24fps、H.264、音声なし、10.0秒）

ゆい版とまお版が両方あるキャラは、フォルダ名で区別する（例: `chars/kiri/` と `chars/kiri_mao/`）。

## 仕組み

- `index.html` 1枚の Web アプリ（PWA: `manifest.json` / `sw.js`）
- 17:00–08:30 は省電力スクリーンセーバー（透過の寝ている静止画を小さく表示）
- 更新はこの repo へ push するだけ。端末側の作業は不要

## 保守分担

- 統合・公開: まお
- キャラ素材の作成: ゆい・まお
