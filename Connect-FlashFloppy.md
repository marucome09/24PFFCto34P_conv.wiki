# FlashFloppyに書き換えたGotek フロッピーエミュレーター接続の場合

- 機器側によって設定がかなり変わる可能性がありますので各機器の設定を必ず御確認ください。

## SY85の場合

- SY85は、内蔵ROMのバージョンによって多少挙動が違うケースが報告されています。当方には1.10しかありませんが、1.20などの場合、HxC for Gotekの設定でもHxC for Gotekと同様の制限ながら動作したという報告があります。ですが、このページの内容のほうが安定すると思います。

- Versionは3.xx以降をお使いください（2.xxでも動作はすると思いますが設定が変わったり制限が出る可能性があります）。

設定は下記の通りになります。

 - アダプターのジャンパーをA側（外側）にします。

 - Gotekのジャンパー、S1とMOをショートします。

 - ff.cfgを下記項目の通りにします（下記はOLED,ロータリーエンコーダーを装備した場合の設定例です）

この設定で重要なのは、pin02,pin34,motor-delayの項目です。

アダプター側の設定で、機器側のready信号をFDエミュレーターの「ready」につなぐ設定になりますので、それに合わせた設定になります。

機器状況（下記設定で動作しない場合）によって、pin02,pin34,それぞれnrdy、nchgで試してみてください（片方だけ変更もあり）。

※当方は下記設定で動作しました。

motor-delayは設定しないと動作が不安定になります。設定をすることで信号の同期がずれ、うまく動くようです。

rotaryについては、ロータリーエンコーダーの設定ですが、Halfがおすすめです。

### ff.cfg 設定例
interface = ibmpc

host = unspecified

pin02 = rdy    

pin34 = chg

write-protect = no

side-select-glitch-filter = 0

track-change = instant

write-drain = instant

index-suppression = yes

head-settle-ms = 12

motor-delay = 20

chgrst = step

ejected-on-startup = no

image-on-startup = last

display-probe-ms = 3000

autoselect-file-secs = 2

autoselect-folder-secs = 2

folder-sort = always

sort-priority = folders

nav-mode = default

nav-loop = yes

twobutton-action = zero

rotary = half

display-type = oled-128x32

oled-font = 6x13

extend-image = yes

***

## 注意点（機器によって注意点が異なります、確認でき次第随時更新します）

### SY85の場合

- 内部イメージを動作中に変更した場合、自動的に機器側に反映されないので、SUB MODE側のボタンを何か押して（UTILITYモードの場合、一番下のボタン、”DISK”が無難だと思います）を一度押すと反映されます。