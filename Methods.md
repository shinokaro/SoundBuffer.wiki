#### new(str_or_num, ch, rate, bits)
* str_or_num:　音声データを表すStringオブジェクト、またはバッファーサイズである数値オブジェクト。Stringオブジェクトのサイズに合わせたバッファーが作成され、バッファーに書き込まれる。数値の場合はDSBSIZE_MINからDSBSIZE_MAXの間。
* ch: チャンネル数。１か２。
* rate: 再生サンプリングレート。DSBFREQUENCY_MINからDSBFREQUENCY_MAXの間。
* bits: サンプルあたりのビット深度。８か１６。
※未実装：エフェクト機能を”オフ”にする指定方法。

#### play
* バッファーの再生を開始する。

#### pause
* バッファーの再生を一時停止する。再生位置を変更しない。再生を再開する場合はplayかrepeatメソッドを使用する。

#### repeat
* バッファーの再生を繰り返しモードで開始する。

#### stop
* バッファーの再生を停止する。再生位置は最初に戻される。

#### volume, volume=
* get_volume, set_volumeへのエイリアス。パラメーターの数値の取り方を変えたければ、これをオーバーライドするとよい。

#### get_volume, set_volume
* 再生ボリュームのアクセッサー。数値はDSBVOLUME_MINからDSBVOLUME_MAXの間。０が最大。