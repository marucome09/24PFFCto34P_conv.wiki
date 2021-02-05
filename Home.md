24PFFCto34Pアダプターは、松下 EME213xx（24ピンFFCケーブルコネクタ）FDDを使用している機器の接続を、PC用FDDに変換するインターフェースコンバータです。

市販の自作パソコン用（USBではない内蔵用）FDDや、HxC for Gotek、FlashFloppyなどのファームウェアを書き換えたGotek互換機に対応しています（ファームウェアを書き換えない、いわゆるGotek純正は非対応）。
## 注意

```diff
- このアダプターは、メーカー純正などのアダプターをもとにして作られているわけではありません。
- また、一部機器では、本来搭載されているFDD固有の動作を利用しているものになっている可能性がありますので、何らかの問題が発生する可能性があります。
　　各接続機器で確認できている注意点、問題点については各機器の項目に記載させていただいております。
- したがって、（当チームでもできる限りそのようなことが無いようにはしていますが）「メーカーの想定外」のパーツということはあらかじめご理解いただく必要があります。
- これを取り付けることによって起きた不具合、故障、およびそれに起因するあらゆるトラブルなどについて、一切それを保証いたしかねます。あしからずご了承ください。
```



この基板には設定があり、接続する機器に応じて設定を変更する必要があります。正しく設定を行わないと正常に動作しないので注意が必要です。

![product24pin](https://github.com/marucome09/24PFFCto34P_conv/blob/master/product24pin.JPG )

設定はこのジャンパーで行います。外側（A側）と、内側（B側）があります。

- A側：2番ピンにready信号を割り当てます（FlashFloppy など、2番ピンにready信号が割り当てることができるFDDの場合に有効です）。

- B側：motor on 信号とready信号を連動させます（motor on 信号とready信号が直結になっています。2番ピンにReady信号が割り当てられないPC用FDDの場合は有効です、海外製のアダプターは多くがこの配線です）

なお、接続する機器によって制限がある場合があります。

各設定および注意事項は、下のリンクからチェックできます。

[Connect FDD for PC](https://github.com/marucome09/24PFFCto34P_conv/wiki/Connect-FDD)

[hxc for gotek](https://github.com/marucome09/24PFFCto34P_conv/wiki/Connect-HxC-for-gotek)

[FlashFloppy](https://github.com/marucome09/24PFFCto34P_conv/wiki/Connect-FlashFloppy)

当チームで確認できている機器（予定：到着しており確認待ち）は、以下の通りになります(2020/07/20現在）

- Yamaha SY85

- QY300（予定）

- Yamaha W5/W7（予定）

なお、これ以外の機器（要確認：Yamaha MDF2/PSR-600/620/1700/2700/SQ16、KORG X2/X3/X3R）、FDDエミュレータ― (HxC emulator rev.F）については、協力者を募集しております。直接お伺いするか、当チームにお持ち込みいただき確認作業をすることになります。詳細は別途連絡ください。



