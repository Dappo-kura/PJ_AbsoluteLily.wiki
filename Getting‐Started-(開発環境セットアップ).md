# Getting Started
## 必要環境
- Godot 4.3 以上
- Git (LFS推奨)
## セットアップ手順
### 1. リポジトリのクローン
bash
git clone https://github.com/Dappo-kura/PJ_AbsoluteLily.git
cd PJ_AbsoluteLily
### 2. Godotでプロジェクトを開く
1. Godotを起動
2. 「Import」をクリック
3. `godot_project/project.godot` を選択
4. 「Import & Edit」をクリック
### 3. プロジェクト構造
godot_project/
├── assets/
│   ├── images/      # 画像アセット
│   └── shaders/     # カスタムシェーダー
├── data/
│   └── scenario.json  # シナリオデータ
├── scenes/
│   ├── game/        # ゲームシーン
│   └── ui/          # UIシーン
└── scripts/
    ├── autoload/    # シングルトン
    └── game/        # ゲームロジック
### 4. ゲームの実行
- F5キーでメインシーンを実行
- または `scenes/game/main.tscn` を直接実行
## トラブルシューティング
### シェーダーエラーが出る場合
1. プロジェクト再インポート: Project > Reload Current Project
2. `.godot/` フォルダを削除して再度開く