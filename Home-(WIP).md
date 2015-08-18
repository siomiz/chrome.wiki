1.    ホスト上で Chrome プロフィールを作成する準備
    * VNC サーバーにはパスワードを設定していないので、間違って `-p 5900:5900` としないこと！

         `$ docker run -d -p 127.0.0.1:5900:5900 --name chrome-profile siomiz/chrome`

2.    VNC over SSH で `chrome-profile` に接続
    * Protocol を VNC - Virtual Network Computing に
    * Server は、もちろんホストサーバーを指定
    * Color depth は High color 以上
    * Enable SSH tunnel
    * Tunnel via loopback address
    * SSH Authentication の設定も忘れずに

    [<img width="320" alt="remmina config 1" src="https://raw.githubusercontent.com/siomiz/chrome/wiki/wiki/remmina1.jpg">](https://raw.githubusercontent.com/siomiz/chrome/wiki/wiki/remmina1.jpg)
    [<img width="320" alt="remmina config 2" src="https://raw.githubusercontent.com/siomiz/chrome/wiki/wiki/remmina2.jpg">](https://raw.githubusercontent.com/siomiz/chrome/wiki/wiki/remmina2.jpg)
