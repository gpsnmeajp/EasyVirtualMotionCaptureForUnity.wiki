<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/V3.0/sample/1.png?raw=true"></img>

# 概要
VR移動を妨害しないようにしつつ空間移動を行うための移動スクリプトです。  
KeyInputEventおよびControllerInputEventを、InputReceiverに登録してください。

以下の基本構造を理解してください。
<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/V3.0/sample/unknown.png?raw=true"></img>

## MovePos
操作する位置です。  
モデルの親の親の親を設定します。  

なお、ExternalReceiverのRootPositionTransformには、モデルの親の親を登録します。

## MoveRot
操作する回転です。
モデルの親を設定します。

なお、ExternalReceiverのRootRotationTransformには、モデルを登録します。

## Chest
モデルのChestを設定します。  
これはモデルの前方が結局どこなのかを判断するためのものです。