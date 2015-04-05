#### new(str_or_num, ch, rate, bits)
* str_or_num:　音声データを表すStringオブジェクト、またはバッファーサイズである数値オブジェクト。Stringオブジェクトのサイズに合わせたバッファーが作成され、バッファーに書き込まれる。数値の場合はDSBSIZE_MINからDSBSIZE_MAXの間。
* ch: チャンネル数。１か２。
* rate: 再生サンプリングレート。DSBFREQUENCY_MINからDSBFREQUENCY_MAXの間。
* bits: サンプルあたりのビット深度。８か１６。
※未実装：エフェクト機能を”オフ”にする指定方法。

#### dispose
* バッファー・リソースを開放する。オブジェクトは残るが音再生に関するメソッドは呼び出しできなくなる。
* SoundBuffer オブジェクトが Ruby の GC にオブジェクトが回収される前に使用しているメモリーを解放したい場合に使用する。
* DirectX つながりで DXRuby の影響から、このメソッドを実装した。

#### disposed?
* バッファー・リソースが開放済みなら true 、まだ開放していないなら false を返す。

#### play
* バッファーの再生を開始する。

#### playing?
* 再生中ならtrue、停止中ならfalseを返す。
* pause中も停止扱いである。

#### repeat
* バッファーの再生を繰り返しモードで開始する。

#### repeating?
* 繰り返しモードならtrue、そうでないならtrueを返す。
* 再生中かどうかは関係がない。直前の再生モードを確認するためにある。

#### pause
* バッファーの再生を停止する。再生位置を変更しない。再生を再開する場合はplayかrepeatメソッドを使用する。

#### pauseing?
* 再生中、または停止中で再生開始位置が0ならfalse、それ以外ならtrueを返す。

#### stop
* バッファーの再生を停止する。
* 再生位置は最初に戻される。ループカウンターもリセットされる。
* 再生モードはリセットされる。

#### write(str, offset = 0)
* offsetの位置からstrを書き込む。
* 実際に書き込んだサイズを返す。str のサイズより小さい値が帰ってくる場合があることに注意。
* offsetおよびstr のサイズはバッファーのサイズ以内であること。
* バッファーはループしていない。str が末尾を超えるような場合は例外を返す。

#### pcm_pos, pcm_pos=
* 再生サンプル位置の取得および指定。
* 再生中に値を取得したばあい、実際のサンプル位置は取得位置より先に進んでいることに注意する。

#### row_pos, row_pos=
* 再生バイト位置の取得および指定。
* 再生中に値を取得したばあい、実際のバイト位置は取得位置より先に進んでいることに注意する。

#### size
* バッファーの総バイト数。

#### total
* バッファーの総サンプル数。

#### channels
* バッファーのチャンネル数。
* 数値は１（モノラル）または２（ステレオ）のみである。

#### samples_per_sec
* バッファーのサンプリングレート。

#### bits_per_sample
* バッファーの量子化ビット数。
* 数値は８または１６のみである。

#### block_align
* １サンプルあたりのバイト数。
* 値は channels * bits_per_sample / 8 である。

#### avg_bytes_per_sec
* １秒に使用するバイト数。
* 値は samples_per_sec * block_align である。
* この値は SoundBuffer をストリーム再生として使用するときに必要になるので、リーダーを用意した。

#### get_volume, set_volume, volume, volume=
* 音量の取得および指定。
* 数値は DSBVOLUME_MIN から DSBVOLUME_MAX の間。0が最大値であることに注意すること。
* volume, volume= は get_volume, set_volume へのエイリアス。

#### get_frequency, set_frequency, frequency, frequency=
* 再生周波数の取得および指定。
* 数値は DSBFREQUENCY_MIN から DSBFREQUENCY_MAX の間。
* frequency, frequency= は get_frequency, set_frequency へのエイリアス。

#### get_pan, set_pan, pan, pan=
* 音量の左右バランスの取得および指定。
* 数値は DSBPAN_LEFT から DSBPAN_RIGHT の間。DSBPAN_CENTER は中央を示す。
* pan, pan=　は get_pan, set_pan へのエイリアス。
* 左右どちらかにずらした場合、片方の音量は最大値に固定される。

#### get_pan, set_pan
* 再生ボリュームのアクセッサー。数値は DSBPAN_LEFT から DSBPAN_RIGHT の間。DSBPAN_CENTER が中央。
* 左右にずらした場合、片方の音量は最大をキープし、もう片方の音量が下がる。

#### to_s
* バッファーのデーターを String オブジェクトで返す。
* バッファーへの書き込みが汚染されたデーターでああった場合、このメソッドの出力する String オブジェクトも汚染される。