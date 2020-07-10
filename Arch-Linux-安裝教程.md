# 安裝方法

## 安裝輸入法程式

詳見 [Fcitx5 - ArchWiki](https://wiki.archlinux.org/index.php/Fcitx5)

```sh
sudo pacman -S fcitx5 fcitx5-qt fcitx5-gtk fcitx5-rime kcm-fcitx5
```

新建配置文件 `~/.pam_environment`:

```sh
GTK_IM_MODULE DEFAULT=fcitx
QT_IM_MODULE  DEFAULT=fcitx
XMODIFIERS    DEFAULT=@im=fcitx
```

然後重新登入。

（你可能需要手動啓動 fcitx5 程式）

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

![rime-cantonese in fcitx-rime on Arch Linux](https://i.imgur.com/BWoZmmN.png)

# 更新方法

```sh
sudo pacman -Syu
```
