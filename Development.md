# 開発と調整

## 主なフォルダー

| フォルダー | 内容 |
|---|---|
| `Assets/ActionStudy/Scripts/Player` | 移動、攻撃、ロックオン、剣の動き |
| `Assets/ActionStudy/Scripts/Combat` | コンボの各攻撃データ |
| `Assets/ActionStudy/Scripts/Enemy` | 敵の体力、反応、出現 |
| `Assets/ActionStudy/Scripts/HitFeel` | 命中時の時間、音、画面、火花の演出 |
| `Assets/ActionStudy/Scripts/UI` | HP、ダメージ、コンボ、演出パネル |
| `Assets/ActionStudy/Generated` | シーン生成ツールが作る素材や敵プレハブ |

## 調整する場所

- 攻撃の威力、予備動作、攻撃時間、後隙、踏み込み、命中時の強さは `Player` の `PlayerCombat` にあるコンボ設定で調整します。初期値は `Scripts/Combat/AttackData.cs` にあります。
- 移動速度や加速は `PlayerController` の Inspector で調整します。
- 敵の体力や移動の有無は、敵プレハブと出現設定で調整します。
- 演出の ON / OFF は「Hit Feel Lab」で切り替えます。既定値は `Scripts/Settings/HitFeelSettings.cs` にあります。

## サンプルシーンを作る

Unity の **ActionStudy > Build Sample Scene** を実行すると、プレイヤー、敵、床、カメラ、演出設定を含むサンプルを作ります。素材は `Assets/ActionStudy/Generated` に保存されます。再実行すると、サンプルシーンと生成素材が更新されます。

## 使用環境

- Unity 6000.3.18f1
- HDRP 17.3.0
- Input System 1.19.0
