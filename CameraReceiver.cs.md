<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/V3.0/2.png?raw=true"></img>

# 基本
デイジーチェーン機構の仕組み上、EVMC4U基本コンポーネントは1GameObjectに1つである必要があります。  
1つのGameObjectに複数のEVMC4U基本コンポーネントがセットされている場合、動作は不確定になります。

# CameraReceiver
## VMC Controlled Camera
セットしたカメラはVMCのカメラと同期します。  

## **Status Message**  
現在の状態が表示されます

# Lowpass Filter Option
## Camera Position Filter Enable  
カメラの位置に簡易ローパスフィルタを掛けるか(既定でfalse:しない)  

手ブレやガクつきをなくしたい場合にオンにしてください。  
  
## Camera Rotation Filter Enable  
カメラの回転に簡易ローパスフィルタを掛けるか(既定でfalse:しない)  

手ブレやガクつきをなくしたい場合にオンにしてください。  
  
## Camera Filter  
簡易ローパスフィルタ係数(0～1:既定で0.95)  

1に近いほど過去の影響が強くなる  
1.0あるいは以上にすると正常に動かなくなります。

#Daisy Chain
デイジーチェーンです。