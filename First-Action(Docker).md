# FIRST ACTION
## windows user

### Git for windows
[Git for windows](https://gitforwindows.org/)<br>
上記のアプリケーションをインストールしてください
Please install the above application.<br>

### Virtualization Technology（VTx） enabled<br>
Virtual environment tools such as Hyper-V must have Virtualization Technology (VTx) enabled in the BIOS.<br>
If you are using Virtual Box, it may be set.<br>

Hyper-Vをはじめとする仮想環境ツールは、BIOSで Virtualization Technology（VTx） を有効にしないといけません。
Virtual Boxを使っている場合、もうすでにセットされているかもしれません。

### Hyper-V enabled

Hyper-Vの有効化
コントロールパネルから「Hyper-V」を有効化にしてインストールします。
「コントロールパネル」->「プログラム」->「Windowsの機能の有効化または無効化」で
チェックをしてとじます。

Enable "Hyper-V" from the control panel and install.
"Controle Panel" -> "Programs" -> "Turn Windows features no or off"
Check and close Hyper-V.

https://laraweb.net/environment/6402/

## install Docker for Windows
Docker for Windowsのインストール

## First create a repository.
echo "# StudentApp" >> README.md<br>
git init<br>
git add README.md<br>
git commit -m "first commit"<br>
git remote add origin git@github.com:RieMatsui/StudentApp.git<br>
git push -u origin master<br>
※git@github.com:RieMatsui/StudentApp.git
part according to your account.


