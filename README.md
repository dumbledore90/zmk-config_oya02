# oyayubi02 — ZMK firmware

自作ワイヤレス分割キーボード oyayubi02 の ZMK 設定。

| | |
|---|---|
| MCU | Seeed XIAO nRF52840 Plus ×2（基板に直付け） |
| 左手 (central) | 27キー + IQS7211E φ30 トラックパッド（B型FFC） |
| 右手 (peripheral) | 37キー + EC11 ロータリーエンコーダ（押し込みは Row2/Col0） |
| マトリクス | col2row、1N4148W（裏面） |

## oyayubi01 からの変更点
- 左手のピン割り当て（Col0〜Col5、トラックパッドの SDA/SCL）
- トラックパッドを有効化
- キーマップを 2026-12-06 時点の DYA Studio の設定に更新
- コンボを入れ替え（右手最下段 1+2 = 左クリック、2+3 = 右クリック）

## ビルド
push すると GitHub Actions がビルドする。Actions の結果ページの Artifacts から
`oyayubi02_l` / `oyayubi02_r` / `settings_reset` の .uf2 をダウンロードする。
