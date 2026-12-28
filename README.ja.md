# Mac OS X 10.5 Leopard 用の QuickTime 7.7 (PowerPC と Intel)

[English](README.md)

Leopard 用の QuickTime 7.7 は、Apple のダウンロードページとソフトウェアアップデート
から消えています。2026-12-29 には、Apple のサーバーにファイルがまだありました。

### [QuickTime770Leopard.dmg を Apple からダウンロード](http://appldnld.apple.com/QuickTime/041-0741.20110803.fEi4R/QuickTime770Leopard.dmg)

    http://appldnld.apple.com/QuickTime/041-0741.20110803.fEi4R/QuickTime770Leopard.dmg
    72195463 byte
    SHA-1  0deb99cc44015af7c396750d2c9dd4cbd59fb355

このリポジトリにファイルは入っていません。Apple の使用許諾で配布ができないためです。

## 入れ方

先に、落とした物を確かめます。SHA-1 は Apple のファイルから自分で計算した値で、
Apple が公表したものではありません。

    openssl sha1 QuickTime770Leopard.dmg

ディスクイメージを開いてパッケージをダブルクリックし、終わったら再起動します。

Mac OS X 10.5 専用です。Power Mac G5 の 10.5.8 で、7.5.5 から上げて確かめました。
Intel の Mac では試していません。
