## 安裝 fcitx-rime

```sh
sudo pacman -S fcitx-im fcitx-configtool fcitx-rime
```

新增配置文件 `~/.xprofile`:

```sh
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
```

重新登入。

## 安裝 rime-cantonese

```sh
pacman -S rime-cantonese
```

修改 `~/.config/fcitx/rime/default.custom.yaml`:

```yaml
patch:
  schema_list:
    - schema: jyut6ping3
```

然後重新部署。