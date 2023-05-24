# HaptiConVRC

VRChatでアバターの接触イベントを検知して、リアル世界のデバイス（Joy-Conなど）の振動として表現するソフトウェアです。
視覚によるVR感覚では困難な、視野外の接触イベントの知覚を簡単に得ることができます。

# 必要なもの

* PCVR環境
    * PCはBluetooth接続可能なこと（USBのBluetoothアダプタなど）
* 対応デバイス
    * 現時点では、 Joy-Con L または R

# 導入方法

## アバター側の設定

1. Unityで、アバターのプロジェクトを開く。
1. Hierarchyのアバターを右クリックし、 `Create Empty` で空のオブジェクトを作成する。
    * 名前は自由、ここでは `Haptic1` とする。
1. 作成したオブジェクトのInspectorで、 Add component から `VRC Contact Receiver (Script)` を追加する。
1. アバターの接触を検出したい部位の armature を、ドラッグ&ドロップする。
1. 座標の調整
1. 以下の設定
    * Filtering
        * Shape : Sphere 古いSDKでは Capsule に設定すると反応しない場合があります。
        * Allow Self, Allow Others, Local Only : 全てにチェックを入れる
    * Receiver
        * Receiver Type : `Proximity`
        * Parameter : 
1. アバターをアップロードする。

## VRChat側の設定（初回のみ）

1. 円形メニュー → Options → OSC → Enabled にする。
1. 円形メニュー → Options → Config → Avatar Overlay → Contacts を使い、鏡の前で自分でContactに触り、Contactが反応すること（色が変わること）を確認する。

## HaptiConVRCアプリのセットアップと実行

1. Joy-ConをPCに接続する。
    * Joy-ConをSwitch本体から取り外し、ペアリングボタンを長押しし、WindowsのBluetooth接続設定からペアリングをする
    * Switch本体つなげると、Joy-ConとSwitch本体が再ペアリングされる。
    * PC側にペアリング情報が残っていると、再ペアリングできない。その場合はPCでペアリング解除を行う。
1. `main.py` を実行する。

[#HaptiConVRC でツイートしてね](https://twitter.com/intent/tweet?text=%23HaptiConVRC)

## 動作しないとき

* Avatar Overlay を使い、Contactが設定できていること・反応することを確認してください。
* パラメータ名のタイプミスや大文字小文字に誤りがないか確認してください。
* 一度VRChatを終了し、`C:/Users/(ユーザー名)/AppData/LocalLow/VRChat/VRChat/OSC/(userID)/Avatars/` 内のjsonファイルを削除してから再起動するとうまくいくことがあるようです。
