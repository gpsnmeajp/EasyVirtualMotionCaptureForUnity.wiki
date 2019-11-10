<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/V3.0/3.png?raw=true"></img>

# 基本
デイジーチェーン機構の仕組み上、EVMC4U基本コンポーネントは1GameObjectに1つである必要があります。  
1つのGameObjectに複数のEVMC4U基本コンポーネントがセットされている場合、動作は不確定になります。

# CommunicationValidator
## Status Message
現在の動作状態が表示されます。

# UI Option
## Show Information
画面に通信状態を表示します。

## Strict Mode
プロトコルに準拠しているかを厳密にチェックし、エラーがあれば報告します。

# Status Monitor
## Call Count Monitor
呼び出し数を表示します。  
現在のデイジーチェーンの深さを知ることができます。  
正常な利用時、100を超えることはありません。  

## Available
バーチャルモーションキャプチャーが、ボーン情報を送信可能になっているかを示します。  
0=モデルが読み込まれていない  
1=モデルが読み込まれている

## Time
バーチャルモーションキャプチャー側の内部相対時刻情報です。

# Daisy Chain
デイジーチェーンです。