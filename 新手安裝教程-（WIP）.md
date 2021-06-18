## 須知
以下教程適合全新安裝或者升級或者重裝「Rime 粵語拼音方案」嘅使用者。

如果你本身用緊 Rime，請參閲[詳細安裝教程](https://github.com/rime/rime-cantonese/wiki#%E5%AE%89%E8%A3%9D%E6%95%99%E7%A8%8B)。如果你唔知咩係 Rime，或者你用緊 Rime 但係淨係想保留「Rime 粵語拼音方案」，可以使用下面呢啲步驟。

如果遇到任何安裝問題，可以換另外一種裝法試下，亦都可以去 [Telegram 用户組](https://t.me/rime_cantonese)尋求協助。

## Windows
👨‍💻 下載[`windows-sfx-2021.05.16-installer.exe`](https://github.com/rime/rime-cantonese/releases/download/2021.05.16/windows-sfx-2021.05.16-installer.exe)，然後雙擊開啓。

安裝完之後撳 <kbd>Ctrl </kbd> + <kbd>`</kbd>（注意係數字 1 左邊嗰粒掣，唔係單引號！），就可以睇到「粵語拼音」嘞（你可能要撳=翻頁先睇到）。

如果唔得，下載 [`windows-2021.05.16-installer.zip`](https://github.com/rime/rime-cantonese/releases/download/2021.05.16/windows-2021.05.16-installer.zip)，解壓縮，然後運行入面嘅 `windows-install.bat`。

## macOS
👨‍💻 下載 [`mac-2021.05.16-installer.pkg`](https://github.com/rime/rime-cantonese/releases/download/2021.05.16/mac-2021.05.16-installer.pkg)，然後安裝。呢個 package 會自動安裝鼠鬚管同埋「粵語拼音」輸入法。你可能會被 macOS 話個檔案係來自未識別開發者，咁你就要去返左上角撳蘋果圖示、「系統偏好設定」、「保安與私隱」再喺 mac-2021.05.16-installer.pkg 隔離度撳「強制開啓」，然後撳「開啓」。

如果你識得用 terminal，你亦都可以揀唔裝 `.pkg`，下載 `mac*.zip`，解壓縮，然後打開運行入面嘅 `mac-install.sh`。

安裝完之後撳重新部署，然後 <kbd>Control</kbd> 再加 <kbd>`</kbd>（注意係數字 1 左邊嗰粒掣，唔係單引號！），就可以睇到「粵語拼音」嘞（你可能要撳=翻頁先睇到）。

## Linux

### Debian (ibus)
👨‍💻 下載之後運行 [`ibus-install.sh`](https://github.com/rime/rime-cantonese/releases/download/2021.05.16/ibus-install.sh)。

### Arch Linux (fcitx5)
👨‍💻 見 [Arch Linux 安裝教程](https://github.com/rime/rime-cantonese/wiki/Arch-Linux-%E5%AE%89%E8%A3%9D%E6%95%99%E7%A8%8B) 

## iOS
以下兩個輸入法都採用 Rime Cantonese 碼表，即裝即用：

### 選項一：粵拼輸入法
App Store 下載地址：[粵拼輸入法](https://apps.apple.com/app/id1509367629)

### 選項二：Cantoboard 輸入法
App Store 下載地址：[Cantoboard](https://apps.apple.com/us/app/cantoboard/id1556817074)

## Android （第三方）
* 👨‍💻 穩定發行版：直接下載下面嘅 [android-2020.09.09.apk](https://github.com/rime/rime-cantonese/releases/download/2021.05.16/android-2020.09.09.apk)，安裝之後即可打粵拼。（手動封裝）
> - 註：呢個檔案係由第三方開發者封裝，方案同埋用法可能同臺機平臺唔同。
> - 第一次用會自動部署，需要嘅時間比較耐，所以可能會假死，係正常現象，一般唔超過兩分鐘，如果假死超過五分鐘，請回報bug
> - 用户資料夾路徑係 `/sdcard/rimeCan` 而唔係 `/sdcard/rime` 

* 👨‍💻 beta版 ：下載下面嘅 [android-dev-2021.05.16.apk](https://github.com/rime/rime-cantonese/releases/download/2021.05.16/android-dev-2021.05.16.apk)，安裝後撳部署就可以打粵拼。（系統自動更新）
> - ⚠️由於呢個版本係用開發中嘅apk嚟封裝，舊版android可能會用唔到。⚠️
> - 如果撳部署之後彈app嘅話，試下將default.yaml同埋default.custom.yaml「回復出廠設定」再手動部署過。

## 版權訊息
Windows 版本嘅安裝包含有以下配件，版權訊息如下：
>【小狼毫】Weasel  
>網址: https://github.com/rime/weasel  
>授權方式: GPL v3

macOS 版本嘅安裝包含有以下配件，版權訊息如下：
>【鼠鬚管】Squirrel  
>網址: https://github.com/rime/squirrel  
>授權方式: GPL v3

其他版本版權訊息請參閱[安裝教程](https://github.com/rime/rime-cantonese/wiki#%E5%AE%89%E8%A3%9D%E6%95%99%E7%A8%8B)。