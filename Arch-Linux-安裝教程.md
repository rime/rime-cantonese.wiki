# 安裝方法

## 安裝 fcitx5 輸入法程式

詳見 [Fcitx5 - ArchWiki](https://wiki.archlinux.org/index.php/Fcitx5)

```sh
sudo pacman -S fcitx5 fcitx5-qt fcitx5-gtk fcitx5-rime kcm-fcitx5
```

編輯 `/etc/environment`，加入:

```sh
INPUT_METHOD  DEFAULT=fcitx5
GTK_IM_MODULE DEFAULT=fcitx5
QT_IM_MODULE  DEFAULT=fcitx5
XMODIFIERS    DEFAULT=\@im=fcitx5
```

然後重新登入。

（你可能需要手動啓動 fcitx5 程式）

開啓 fcitx5 設定，啓用 rime。

## 安裝 [rime-cantonese](https://www.archlinux.org/packages/community/x86_64/rime-cantonese/) 方案

```sh
sudo pacman -S rime-cantonese
```

新建 `~/.local/share/fcitx5/rime/default.custom.yaml`：

```yaml
patch:
  schema_list:
    - schema: jyut6ping3
```

然後重新部署。

可以使用 [hosxy/Fcitx5-Material-Color](https://github.com/hosxy/Fcitx5-Material-Color) 等主題。

![rime-cantonese with fcitx5-rime](https://i.imgur.com/GuJLkHf.png)

# 更新方法

```sh
sudo pacman -Syu
```