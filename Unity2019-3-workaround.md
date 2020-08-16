# 本ページは、EVMC4Uの古いバージョン(～v3.6, UniVRM v0.53同梱版)のものです。
# 現行バージョンではUniVRM v0.57.1を使用しているため発生しません

# Unity2019.3での不具合について
EVMC4U をUnity2019.3で使用する場合、現在同梱しているUniVRM v0.53ではUnityのAsset Pipelineの変更に対応しておらず、VRMを正常なモデルとしてインポートできませんが、回避策があります。

**また、UniVRM v0.54以降であれば対応していますので、そちらをお使いになることで回避することもできます。**  
**(ただし、v0.54, v0.55では表情などが動かない場合があります。)**

回避策として、以下の2つの手順が使用できます。

# 1. Asset Pipelineをv1にする方法(推奨)
- メニューのEdit→Project Settingsを開く
- Editorタブを開き、Asset PipelineのModeをVersion 1 (deprecated)にする
- プロジェクトを保存し、Unityを再起動する
- 通常通りVRMを読み込む

# 2. 古いUnityで変換する方法(代替)
- Unity2018.4.10f1など、VRMインポートが正常に動くUnityでプロジェクトを作成する。
- UniVRM(あるいはExternalReceiverPack)を導入し、VRMを展開する。
- 生成されたVRMモデルデータ一式をUnityPackageとしてExportする。
- Unity2019.3 (Beta)でプロジェクトを作成する。
- ExternalReceiverPackを導入する。
- VRMファイルではなく、さきほどExportしたUnityPackageをimportする。
- 通常通り設定する。

