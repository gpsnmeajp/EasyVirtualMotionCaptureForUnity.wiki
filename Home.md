# [公式ページはこちら / Offical Page](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/https://gpsnmeajp.github.io/EasyVirtualMotionCaptureForUnity-documents/)

## [動画でわかるEVMC4U](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/説明動画)
## ~~[Unity2019.3での不具合について(～v3.6)](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/Unity2019-3-workaround)~~

## [よくある質問](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/FAQ)
## [問い合わせ](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/Discord)

---

### 一般向け
#### [これは何ができるもの？](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/What-is-this)
#### [トラッカーカメラの使い方](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/TrackerCamera)
#### [なぜVRMを使うの？](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/Why-use-VRM%3F)
#### [寄付とクレジットについて](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/Donation-and-Credits)
#### [外部: ハッシュタグ###EVMC4U](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/https://twitter.com/search?q=%23EVMC4U%20)
#### [外部: バーチャルモーションキャプチャー自体の使い方はこちら](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/https://sh-akira.github.io/VirtualMotionCapture/manual/%E3%83%90%E3%83%BC%E3%83%81%E3%83%A3%E3%83%AB%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%AD%E3%83%A3%E3%83%97%E3%83%81%E3%83%A3%E3%83%BC%E5%85%A8%E7%94%BB%E9%9D%A2%E8%A7%A3%E8%AA%AC.html)
#### [外部: おすすめトラッカー固定方法](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/https://www.pixiv.net/fanbox/creator/38073908/post/292437)

### 上級者向け
**Unityがある程度扱える人向けです。**  
自信がない場合は[この本](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/https://www.amazon.co.jp/dp/4815602557/)で勉強するとトラブルが発生しづらくなります。  
#### [おすすめアセット](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/Assets)
サンプルスクリプトを使うと武器をかっこよく持てたりします。([orange様撮影](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/https://twitter.com/mikan3134))  
<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/orange_pv/WeaponCatch.gif?raw=true"></img>

##### EVMC4U基本コンポーネント
###### [ExternalReceiver.cs](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/ExternalReceiver.cs)
###### [InputReceiver.cs](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/InputReceiver.cs)
###### [DeviceReceiver.cs](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/DeviceReceiver.cs)
###### [CameraReceiver.cs](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/CameraReceiver.cs)
###### [CommunicationValidator.cs](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/CommunicationValidator.cs)
###### IExternalReceiver
通信デイジーチェーンのインターフェース  
これを実装すると、ExternalReceiver他からOSCデータを受け取ることができるようになります。  
  
多くの場合、デイジーチェーンはExternalReceiverManagerが管理しています。  
GameObjectから検索する都合上、Startのタイミングで登録されていなかったものは配信対象になりません。  
あとから登録した場合は、配信元のUpdateDaisyChainをコールして配信対象を更新してください。  
  
詳しくはCameraReceiver.csあたりの実装を見てください。

##### サンプルスクリプト
UnityPackageには同梱していないため、別途ダウンロードしてください。  
https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity  
ページ上部のDownload zipボタンをクリック。  
SampleScriptsフォルダ内の使いたいファイルをUnityに読み込ませてください  
<img width="300px" src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/download.png?raw=true"></img>  

###### [CapsuleRigidbodyMover](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/CapsuleRigidbodyMover)
→参考 [Move-space-like-gaming](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/Move-space-like-gaming)
###### [CCCameraControl](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/CCCameraControl)
###### [FreezeSwitch](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/FreezeSwitch)
###### [HandCatch](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/HandCatch)
→参考 [Catch Object](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/Catch-Object)
###### [TeleportKit](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/TeleportKit)
###### [HiResolutionPhotoCamera](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/HiResolutionPhotoCamera)
###### [ObjectSwitch](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/ObjectSwitch)
###### [DeviceAttacher](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/DeviceAttacher)

##### おまけ
###### [DisableXRCamera.cs](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/DisableXRCamera.cs)

###### [簡易VR視点](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/First-person-view)

### 開発者向け
**C#スクリプトに関する知識がある人向けです**  
#### [プロトコル](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/https://sh-akira.github.io/VirtualMotionCaptureProtocol/)
#### [OSCモーションデータ送信側のソース](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/https://github.com/sh-akira/VirtualMotionCapture/blob/master/Assets/ExternalSender/ExternalSender.cs)
---
## [Boltとの連動](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/https://github.com/gpsnmeajp/EVMC4U-Bolt-Bridge)

# [←もどる](/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/../)