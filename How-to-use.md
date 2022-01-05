# おしらせ
このページの内容は古くなっています。  
[使い方については動画をご覧ください。](https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/%E8%AA%AC%E6%98%8E%E5%8B%95%E7%94%BB)


***
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  

# 基本的な使い方
「動かない」と言う前に、まずこちらの手順で試してみてください。  
それでも思うように動かないときは、[よくある質問](https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/FAQ)をご確認ください。

# 前提環境
sh_akiraさんのVirtualMotionCapture(v0.36～)が必要です。  
https://sh-akira.github.io/VirtualMotionCapture/download.html

**※旧バージョン(～v0.35)では使えません！！！！**  
可能な限り最新の先行リリース版をお使いください。

動作確認済み環境
+ Windows 10
+ UniVRM-0.57.1_60a9
+ uOSC v0.0.2
+ Unity 2018.4.23f1以上 
+ Steam VR
+ HTC Vive

※Unity 5.6.3p1～2017はサポート対象外になりました

なお、[EasyMotionRecorder](https://github.com/duo-inc/EasyMotionRecorder)を使うことで、モーションの記録も可能になります。  
注意点があります。下の**よくある質問**をご確認ください。  

**注意！**  
**VMCとUnityで同じボーン位置のVRMを読み込むようにしてください！**  
シェーダーはUnity側で変更できますので、VRMを作る段階ではとりあえずUnlitとかで構いません。  

EVMC4Uを使用する前に、まずバーチャルモーションキャプチャーを正しく使用できている必要があります。  
なお、EVMC4Uは、あくまでバーチャルモーションキャプチャーとUnityを繋ぐもので、  
バーチャルモーションキャプチャー無しででどうこうできるものではありません。  
(他のソフトも対応しておりますが、まずばバーチャルモーションキャプチャーで動作確認をお願いします。)  

~~ご注意ください: [Unity2019.3での不具合について(~v3.6)](Unity2019-3-workaround)~~  

## ExternalReceiverPackを使う場合(かんたん)
動画: <a href="https://youtu.be/L5dkdnk5c9A">EVMC4U の使い方(旧説明ビデオ)</a>

0. Unityを準備する
1. ExternalReceiverPackをダウンロードして新しい3Dプロジェクトに入れる  
[boothでダウンロード(安定版)](https://booth.pm/ja/items/1801535)  
[GitHubでダウンロード(最新版)](../releases)  

2. 読み込みたいVRMファイル入れて、ExternalReceiverSceneを開いて配置する(あるいはExternalReceiverプレハブを配置する)
3. Scene ViewでExternalReceiverに、読み込んだVRMのGameObjectを「Model」に割り当てる
4. 再生して実行開始
5. VirtualMotionCaptureを起動して、OSCモーション送信を有効にする  
(v0.36以降のみ存在します)  
<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/OSC.png?raw=true"></img>
6. VirtualMotionCaptureでキャリブレーションする。

[バーチャルモーションキャプチャー自体の使い方はこちら](https://sh-akira.github.io/VirtualMotionCapture/manual/%E3%83%90%E3%83%BC%E3%83%81%E3%83%A3%E3%83%AB%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%AD%E3%83%A3%E3%83%97%E3%83%81%E3%83%A3%E3%83%BC%E5%85%A8%E7%94%BB%E9%9D%A2%E8%A7%A3%E8%AA%AC.html)

UnityPackage内には以下を同梱しています。
+ [UniVRM-0.57.1_60a9(MIT Licence)](https://github.com/vrm-c/UniVRM/blob/master/LICENSE.txt)
+ [uOSC v0.0.2(MIT Licence)](https://github.com/hecomi/uOSC/blob/master/README.md)

## 一から準備する場合
0. Unityを準備する
1. ExternalReceiver.csをダウンロードして、動かしたいプロジェクトに入れる
2. UniVRMをダウンロードして、動かしたいプロジェクトに入れる  
https://github.com/vrm-c/UniVRM/releases
3. uOSCをダウンロードして、動かしたいプロジェクトに入れる  
https://github.com/hecomi/uOSC/releases
4. 読み込みたいVRMファイル入れて、Sceneに配置する
5. Scene ViewでCreate Empty
6. Inspectorで、ExternalReceiver.csと、uOSC Serverを割り当てる
7. ExternalReceiverに、読み込んだVRMのGameObjectを「Model」に割り当てる
8. uOSC ServerのPortをVirtualMotionCaptureに合わせる(デフォルト: 39539)
9. 再生して実行開始
10. VirtualMotionCaptureを起動して、OSCモーション送信を有効にする  
(v0.36以降のみ存在します)  
<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/OSC.png?raw=true"></img>  
11. VirtualMotionCaptureでキャリブレーションする。

# How to use
## ExternalReceiverPack (Easy)
0. Open Unity project.
1. Download ExternalReceiverPack and install.  
[Latest](https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/releases)  
2. Drag&Drop your VRM file, and Open "ExternalReceiverScene", Place VRM Model.  
 (or put "ExternalReceiver" prefab on your scene)
3. put VRM Model game object on ExternalReceiver's "Model" in Scene View.
4. Let's Play. 
5. Start VirtualMotionCapture, And turn on "Enable OSC motion sender"  
(required more than v0.36)  
<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/OSC_En.png?raw=true"></img>  
6. Calibration on VirtualMotionCapture.


## Manualy Setup
0. Open Unity project.
1. Download "ExternalReceiver.cs" and put in.
2. Download "UniVRM" and put in.
https://github.com/vrm-c/UniVRM/releases
3. Download "uOSC" and put in.
https://github.com/hecomi/uOSC/releases
4. Drag&Drop your VRM file, and Place VRM Model.  
5. "Create Empty" in Scene View.
6. Attach "ExternalReceiver.cs" and "uOSC Server"
7. put VRM Model game object on ExternalReceiver's "Model" in Scene View.
8. Set uOSC Server's "Port" to VirtualMotionCapture's Port. (Default: 39539)
9. Let's Play. 
10. Start VirtualMotionCapture, And turn on "Enable OSC motion sender"  
(required more than v0.36)  
<img src="https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/blob/README-image/OSC_En.png?raw=true"></img>  
11. Calibration on VirtualMotionCapture.

