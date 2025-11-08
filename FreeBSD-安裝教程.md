> [!NOTE]
>
> 本頁面內容已移至 [jyutping.net/#faq](https://jyutping.net/#faq)。
>
> 請根據以上連結嘅指引安裝輸入法。

# FreeBSD 安裝方法

## 安裝 fcitx5 輸入法程式

安裝時會提示執行以下命令：

```sh
cp /usr/local/share/applications/org.fcitx.Fcitx5.desktop ~/.config/autostart/
```

新建 `~/.xprofile`：

```sh
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
```

重啓系統後，在輸入法圖標上點按右鍵，開啓 Fcitx5 配置，然後添加 rime。

可以使用 [hosxy/Fcitx5-Material-Color](https://github.com/hosxy/Fcitx5-Material-Color) 等佈景主題。
