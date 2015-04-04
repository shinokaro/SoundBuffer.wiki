#### new(str_or_num, ch, rate, bits)
* str_or_num:　音声データを表すStringオブジェクト、またはバッファーサイズである数値オブジェクト。Stringオブジェクトのサイズに合わせたバッファーが作成され、バッファーに書き込まれる。数値の場合はDSBSIZE_MINからDSBSIZE_MAXの間。
* ch: チャンネル数。１か２。
* rate: 再生サンプリングレート。DSBFREQUENCY_MINからDSBFREQUENCY_MAXの間。
* bits: サンプルあたりのビット深度。８か１６。
※未実装：エフェクト機能を”オフ”にする指定方法。

#### play
* バッファーの再生を開始する。

#### playing?
* 再生中ならtrue、停止中ならfalseを返す。pause中も停止扱いである。

#### repeat
* バッファーの再生を繰り返しモードで開始する。

#### repeating?
* 繰り返しモードならtrue、そうでないならtrueを返す。
* 再生中かどうかは関係がない。直前の再生モードを確認するためにある。

#### pause
* バッファーの再生を停止する。再生位置を変更しない。再生を再開する場合はplayかrepeatメソッドを使用する。

#### pauseing?
* 再生中、または停止中で再生開始位置が０ならfalse、それ以外ならtrueを返す。

#### stop
* バッファーの再生を停止する。再生位置は最初に戻される。
* 再生モードはリセットされる。

#### write(str, offset = 0)
* offsetの位置からstrを書き込む。
* 実際に書き込んだサイズを返す。str のサイズより小さい値が帰ってくる場合があることに注意。
* offsetおよびstr のサイズはバッファーのサイズ以内であること。
* バッファーはループしていない。str が末尾を超えるような場合は例外を返す。

#### volume, volume=
* get_volume, set_volumeへのエイリアス。パラメーターの数値の取り方を変えたければ、これをオーバーライドするとよい。

#### get_volume, set_volume
* 再生ボリュームのアクセッサー。数値はDSBVOLUME_MINからDSBVOLUME_MAXの間。０が最大。

#### pan, pan=
* get_pan, set_panへのエイリアス。パラメーターの数値の取り方を変えたければ、これをオーバーライドするとよい。

#### get_pan, set_pan
* 再生ボリュームのアクセッサー。数値はDSBPAN_LEFTからDSBPAN_RIGHTの間。DSBPAN_CENTER（０）が中央。
* 左右にずらした場合、片方の音量は最大をキープし、もう片方の音量が下がっていく。