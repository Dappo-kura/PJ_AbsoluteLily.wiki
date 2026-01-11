# Shaders
## Liquid Glass Shader
**ファイル**: `assets/shaders/liquid_glass.gdshader`
DialogBoxに適用されるガラス風エフェクト。
### パラメータ
| 名前 | 型 | デフォルト | 説明 |
|------|-----|---------|------|
| blur_lod | float | 2.5 | 背景ぼかし強度 |
| tint_color | Color | (0.02, 0.03, 0.06, 0.85) | ガラスの色味 |
| distortion_strength | float | 0.003 | 液状歪みの強さ |
| distortion_speed | float | 0.8 | 歪みアニメーション速度 |
| edge_glow_strength | float | 0.15 | エッジ光彩強度 |
| edge_color | Color | (0.4, 0.9, 0.7, 0.4) | エッジの色 |
### 仕組み
1. `hint_screen_texture` で背景をキャプチャ
2. TIME変数で正弦波UV歪みを計算
3. ぼかしテクスチャと色をMix
4. エッジマスクでハイライト追加
---
## Background Blur Shader
**ファイル**: `assets/shaders/background_blur.gdshader`
背景画像に暗さとぼかしを適用。
### パラメータ
| 名前 | 型 | デフォルト | 説明 |
|------|-----|---------|------|
| blur_strength | float | 10.0 | ぼかし強度 (ピクセル単位) |
| darken_amount | float | 0.5 | 暗さ (0=明るい, 1=真っ黒) |
### 仕組み
- 25サンプルの加重平均ブラー
- TEXTURE_PIXEL_SIZE でピクセルサイズを取得
- 暗さを乗算で適用