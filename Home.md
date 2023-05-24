# HaptiConVRC

VRChatでアバターの接触イベントを検知して、リアル世界のデバイス（Joy-Conなど）の振動として表現するソフトウェアです。  
視覚によるVR感覚では困難な、視野外の接触イベントの知覚を簡単に得ることができます。

2022/10/08 公開

# 必要なもの

* PCVR環境
    * PCはBluetooth接続可能なこと（USBのBluetoothアダプタなど）
* 対応デバイス
    * 現時点では、 Joy-Con L または R

# 導入方法

## アバター側の設定（接触検出範囲を設定する）

1. Unityで、アバターのプロジェクトを開く。
1. Hierarchyのアバターを右クリックし、 `Create Empty` でアバター直下に空のオブジェクトを作成する。  
![image](https://github.com/aruma256/HaptiConVRC/assets/22253623/9a0f8e91-ba32-493a-b51c-ff4107f9f186)
    * オブジェクト名は任意（この例では、 `HapticL` とする）
1. 作成したオブジェクトのInspectorで、 Add component から `VRC Contact Receiver (Script)` を追加する。  
![image](https://github.com/aruma256/HaptiConVRC/assets/22253623/bb8e5871-1472-489f-80e1-72ff7eacc726)
1. アバターの接触を検出したい部位の armature を、`Root Transform` へドラッグ&ドロップする。  
![image](https://github.com/aruma256/HaptiConVRC/assets/22253623/d64b606d-6df3-46d6-9bf2-fa9ed36ea50a)
1. 接触判定の範囲を調整する。  
![image](https://github.com/aruma256/HaptiConVRC/assets/22253623/1fb3a875-761d-438a-8dea-d5f6786b190d)
    * 水色の領域内が接触判定対象となる
    * 形状、半径、長さ（Causuleのみ）、位置、角度 の数値を調整し、イメージに合う領域となるようにする。
    * **オブジェクト本体のPositionやRotationは変更しないことを推奨**
    * 手に適用した例  
![image](https://github.com/aruma256/HaptiConVRC/assets/22253623/ce679c15-77cd-40ec-98fd-5f6aa3e7d947)
1. 検出対象の設定
    * Allow Self, Allow Others, Local Only : 全てにチェックを入れることを推奨  
    * Collision tags : Hand と Finger を推奨  
![image](https://github.com/aruma256/HaptiConVRC/assets/22253623/8f606cbb-25d5-479b-969f-959d3acc8726)
1. レシーバーの設定
    * Receiver Type : **`Proximity`**
    * Parameter : **`HaptiConVRC/L`** (左コントローラー用) または **`HaptiConVRC/R`** (右コントローラー用)  
![image](https://github.com/aruma256/HaptiConVRC/assets/22253623/34ca00c1-6a68-476c-818e-ef148e7ca293)
1. コントローラーを2つ使う場合は、新たに `Create Empty` を作成し、同様にレシーバーの設定までを完了させる。
1. アバターをアップロードする。

## VRChat側の設定（初回のみ）

1. 円形メニュー → Options → OSC → Enabled にする。
1. 円形メニュー → Options → Config → Avatar Overlay → Contacts を使い、鏡の前で自分でContactに触り、Contactが反応すること（色が変わること）を確認する。

## HaptiConVRCアプリのセットアップと実行

1. Joy-ConをPCに接続する。
    * Joy-ConをSwitch本体から取り外し、ペアリングボタンを長押しし、WindowsのBluetooth接続設定からペアリングをする。
    * Switch本体つなげると、Joy-ConとSwitch本体が再ペアリングされる。
    * PC側にペアリング情報が残っていると、再ペアリングできない。その場合はPCでペアリング解除を行う。
1. `HaptiConVRC.exe` を起動する。
1. コントローラー接続 ボタンをクリックする。

[#HaptiConVRC でツイートしてね](https://twitter.com/intent/tweet?text=%23HaptiConVRC)

# FAQ

## 動作しないとき

* HaptiConVRCの新しいバージョンがリリースされていたら、更新してください。
* 円形メニュー → Options → Config → Avatar Overlay → Contacts を使い、鏡の前で自分でContactに触り、Contactが反応すること（色が変わること）を確認してください。
* 円形メニュー → Expression Menu → Option → Reset を試してください。
* 一度VRChatを終了し、`C:/Users/(ユーザー名)/AppData/LocalLow/VRChat/VRChat/OSC/(userID)/Avatars/` 内のjsonファイルを削除してから再起動してください。
* コントローラーを再ペアリングしてください。
* パラメータ名のタイプミスや大文字小文字に誤りがないか確認してください。
