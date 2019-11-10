# Unity2019.3(beta)での不具合について
EVMC4U をUnity2019.3 (Beta)で使用する場合、現在同梱しているUniVRMのバージョンではUnityのAsset Pipelineの変更に対応しておらず、VRMを正常なモデルとしてインポートできません。

UniVRMが対応後は、そちらをご利用ください。

それまでの回避策として、以下の2つの手順が使用できます。

# 1. Asset Pipelineをv1にする方法
- メニューのEdit→Project Settingsを開く
- Editorタブを開き、Asset PipelineのModeをVersion 1 (deprecated)にする
- プロジェクトを保存し、Unityを再起動する
- 通常通りVRMを読み込む

# 2. 古いUnityで変換する方法
- Unity2018.4.10f1など、VRMインポートが正常に動くUnityでプロジェクトを作成する。
- UniVRM(あるいはExternalReceiverPack)を導入し、VRMを展開する。
- 生成されたVRMモデルデータ一式をUnityPackageとしてExportする。
- Unity2019.3 (Beta)でプロジェクトを作成する。
- ExternalReceiverPackを導入する。
- VRMファイルではなく、さきほどExportしたUnityPackageをimportする。
- 通常通り設定する。

