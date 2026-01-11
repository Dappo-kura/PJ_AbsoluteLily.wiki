# Architecture
## レイヤー構造
### シーン階層
Main (Node)
├── Background (CanvasLayer: -10)
│   ├── BackgroundBlurred  ← 暗くぼかした背景
│   └── BackgroundImage    ← メイン背景
├── Characters (CanvasLayer: 0)
│   ├── CharacterLeft
│   ├── CharacterCenter
│   └── CharacterRight
├── UI (CanvasLayer: 10)
│   └── NovelUI
│       ├── TopBar / BottomBar
│       ├── StatusLeft / StatusRight
│       ├── DialogBox (Liquid Glass)
│       └── ChoicesContainer
└── ScreenEffects (CanvasLayer: 100)
    ├── FadeOverlay
    └── FlashOverlay
## Autoload (シングルトン)
| 名前 | 役割 |
|------|------|
| GameManager | ゲーム状態管理、パラメータ管理 |
| ScenarioManager | シナリオ読み込み、シーン遷移 |
| AudioManager | BGM/SE管理 |
## データフロー
1. ScenarioManager が `scenario.json` を読み込み
2. シーン変更時に `scene_changed` シグナルを発火
3. main.gd がシグナルを受信し、UI/キャラクターを更新
4. プレイヤーの選択で GameManager のパラメータを更新
5. パラメータ変化で分岐条件を評価