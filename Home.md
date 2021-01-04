## UniVRMは同梱のものをお使いください。

## [はじめての方へ(セットアップガイド)](How-to-use)
### [boothでダウンロード(安定版)](https://booth.pm/ja/items/1801535)  
### [GitHubでダウンロード(最新版)](../releases)  
## [動画でわかるEVMC4U](説明動画)
## ~~[Unity2019.3での不具合について(～v3.6)](Unity2019-3-workaround)~~

## [よくある質問](FAQ)
## [問い合わせ](Discord)

---

### 一般向け
#### [これは何ができるもの？](What-is-this)
#### [トラッカーカメラの使い方](TrackerCamera)
#### [なぜVRMを使うの？](Why-use-VRM%3F)
#### [寄付とクレジットについて](Donation-and-Credits)
#### [外部: ハッシュタグ###EVMC4U](https://twitter.com/search?q=%23EVMC4U%20)
#### [外部: バーチャルモーションキャプチャー自体の使い方はこちら](https://sh-akira.github.io/VirtualMotionCapture/manual/%E3%83%90%E3%83%BC%E3%83%81%E3%83%A3%E3%83%AB%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%AD%E3%83%A3%E3%83%97%E3%83%81%E3%83%A3%E3%83%BC%E5%85%A8%E7%94%BB%E9%9D%A2%E8%A7%A3%E8%AA%AC.html)
#### [外部: おすすめトラッカー固定方法](https://www.pixiv.net/fanbox/creator/38073908/post/292437)

### 上級者向け
**Unityがある程度扱える人向けです。**  
自信がない場合は[この本](https://www.amazon.co.jp/dp/4815602557/)で勉強するとトラブルが発生しづらくなります。  
#### [おすすめアセット](Assets)
サンプルスクリプトを使うと武器をかっこよく持てたりします。([orange様撮影](https://twitter.com/mikan3134))  
<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/orange_pv/WeaponCatch.gif?raw=true"></img>

##### EVMC4U基本コンポーネント
###### [ExternalReceiver.cs](ExternalReceiver.cs)
###### [InputReceiver.cs](InputReceiver.cs)
###### [DeviceReceiver.cs](DeviceReceiver.cs)
###### [CameraReceiver.cs](CameraReceiver.cs)
###### [CommunicationValidator.cs](CommunicationValidator.cs)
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

###### [CapsuleRigidbodyMover](CapsuleRigidbodyMover)
→参考 [Move-space-like-gaming](Move-space-like-gaming)
###### [CCCameraControl](CCCameraControl)
###### [FreezeSwitch](FreezeSwitch)
###### [HandCatch](HandCatch)
→参考 [Catch Object](Catch-Object)
###### [TeleportKit](TeleportKit)
###### [HiResolutionPhotoCamera](HiResolutionPhotoCamera)
###### [ObjectSwitch](ObjectSwitch)
###### [DeviceAttacher](DeviceAttacher)

##### おまけ
###### [DisableXRCamera.cs](DisableXRCamera.cs)

###### [簡易VR視点](First-person-view)

### 開発者向け
**C#スクリプトに関する知識がある人向けです**  
#### [プロトコル](https://sh-akira.github.io/VirtualMotionCaptureProtocol/)
#### [OSCモーションデータ送信側のソース](https://github.com/sh-akira/VirtualMotionCapture/blob/master/Assets/ExternalSender/ExternalSender.cs)
---
## [Boltとの連動](https://github.com/gpsnmeajp/EVMC4U-Bolt-Bridge)

# [←もどる](../)