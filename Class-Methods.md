#### mute
* 音を消す。再生は継続される。

#### unmute
* 音を回復する。

#### duplicate(sound_obj)
* ctrlfx フラグが立っているオブジェクトは複製できない。

#### volume, volume=
* get_volume, set_volumeへのエイリアス。パラメーターの数値の取り方を変えたければ、これをオーバーライドするとよい。

#### get_volume, set_volume
* 再生ボリュームのアクセッサー。数値はDSBVOLUME_MINからDSBVOLUME_MAXの間。０が最大。