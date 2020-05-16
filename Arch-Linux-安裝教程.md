# 安裝方法

## 安裝 [fcitx-rime](https://www.archlinux.org/packages/community/x86_64/fcitx-rime/)

```sh
sudo pacman -S fcitx-im fcitx-configtool fcitx-rime
```

新增配置文件 `~/.xprofile`:

```sh
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
```

然後重新登入。

## 安裝 [rime-cantonese](https://www.archlinux.org/packages/community/x86_64/rime-cantonese/)

```sh
sudo pacman -S rime-cantonese
```

修改 `~/.config/fcitx/rime/default.custom.yaml`：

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
