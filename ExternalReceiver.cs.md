# ExternalReceiver.cs
<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/V3.0/1.png?raw=true"></img>

# uOSC Server
VMCからデータを受信するには、uOSC Serverが同じGameObjectにアタッチされている必要があります。  
ExternalReceiverでのデフォルトのポートは39539です。

uOSC Serverが存在しない場合、ExternalReceiverはMasterモードになります。  
uOSC Serverが存在しない場合、ExternalReceiverはDaisyCahinモードになります。  
この場合、MasterとなるExternalReceiverが別に必要となります。

# ExternalReceiver
## Model
操作対象のModelを入れます。  
VRM規格、HumanoidかつAnimatorが付いているGameObjectである必要があります。  
姿勢同期は下記の通り切り離せるため、あくまでモデルを指定してください。  

## Freeze
位置同期系の処理を一切止めます。Status表示も更新されなくなります。  
ポーズを固定し、撮影するときなどに便利です。


