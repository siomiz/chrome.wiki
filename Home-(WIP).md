## VNC 経由で下準備(初回のみ必要)

Docker ホストへの SSH 及び VNC over SSH 接続が必要です。

1.    ホスト上で Chrome プロフィールを作成する準備
    * VNC サーバーにはパスワードを設定していないので、間違って `-p 5900:5900` としないこと！

         `$ docker run -d -p 127.0.0.1:5900:5900 --name chrome-profile siomiz/chrome`

2.    VNC over SSH で `chrome-profile` に接続
    * 例: Ubuntu 上 Reminna
    * Protocol を VNC - Virtual Network Computing に
    * Server は、もちろんホストサーバーを指定
    * Color depth は High color 以上
    * Enable SSH tunnel
    * Tunnel via loopback address
    * SSH Authentication の設定も忘れずに

    [<img width="300" alt="remmina config 1" src="https://raw.githubusercontent.com/siomiz/chrome/wiki/wiki/remmina1.jpg">](https://raw.githubusercontent.com/siomiz/chrome/wiki/wiki/remmina1.jpg)
    [<img width="300" alt="remmina config 2" src="https://raw.githubusercontent.com/siomiz/chrome/wiki/wiki/remmina2.jpg">](https://raw.githubusercontent.com/siomiz/chrome/wiki/wiki/remmina2.jpg)

3.    Chrome リモートデスクトップ(ホスト)の設定
    * この VNC 経由で設定するプロフィールは Chrome リモートデスクトップを設定するためだけに必要なものです。Google アカウントに紐付けする必要はありますが、同期(Sync)はしないことをおすすめします。(リモートデスクトップ経由は別のインスタンスになります)

    1. 最初のスクリーンで紐付け用 Google アカウントにログイン

4.    `chrome-profile` を停止

    `$ docker stop chrome-profile`