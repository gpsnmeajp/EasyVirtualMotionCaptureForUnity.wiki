# EVMC4U基本コンポーネント
## [ExternalReceiver.cs](ExternalReceiver.cs)
## [InputReceiver.cs](InputReceiver.cs)
## [DeviceReceiver.cs](DeviceReceiver.cs)
## [CameraReceiver.cs](CameraReceiver.cs)
## [CommunicationValidator.cs](CommunicationValidator.cs)
## IExternalReceiver
通信デイジーチェーンのインターフェース  
これを実装すると、ExternalReceiver他からOSCデータを受け取ることができるようになります。  
  
多くの場合、デイジーチェーンはExternalReceiverManagerが管理しています。  
GameObjectから検索する都合上、Startのタイミングで登録されていなかったものは配信対象になりません。  
あとから登録した場合は、配信元のUpdateDaisyChainをコールして配信対象を更新してください。  
  
詳しくはCameraReceiver.csあたりの実装を見てください。

# サンプルスクリプト
UnityPackageには同梱していないため、別途ダウンロードしてください。  
https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity  
ページ上部のDownload zipボタンをクリック。  
SampleScriptsフォルダ内の使いたいファイルをUnityに読み込ませてください  
<img width="300px" src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/download.png?raw=true"></img>  

## [CapsuleRigidbodyMover](CapsuleRigidbodyMover)
→参考 [Move-space-like-gaming](Move-space-like-gaming)
## [CCCameraControl](CCCameraControl)
## [FreezeSwitch](FreezeSwitch)
## [HandCatch](HandCatch)
→参考 [Catch Object](Catch-Object)
## [TeleportKit](TeleportKit)
## [HiResolutionPhotoCamera](HiResolutionPhotoCamera)
## [ObjectSwitch](ObjectSwitch)
## [DeviceAttacher](DeviceAttacher)

# おまけ
## [DisableXRCamera.cs](DisableXRCamera.cs)

## [簡易VR視点](First-person-view)