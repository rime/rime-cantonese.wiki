> [!NOTE]
>
> 本頁面內容已移至 [jyutping.net/#faq](https://jyutping.net/#faq)。
>
> 請根據以上連結嘅指引安裝輸入法。

# Arch Linux 安裝方法

## 安裝 fcitx5 輸入法程式

編輯 `/etc/environment`，加入：

```sh
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx
```

然後重新登入。

（你可能需要手動啓動 fcitx5 程式）

開啓 fcitx5 設定，啓用 rime。

可以使用 [hosxy/Fcitx5-Material-Color](https://github.com/hosxy/Fcitx5-Material-Color) 等佈景主題。

![rime-cantonese with fcitx5-rime](https://i.imgur.com/GuJLkHf.png)
