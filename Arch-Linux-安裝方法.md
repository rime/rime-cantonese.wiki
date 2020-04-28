以 fcitx-rime 為例（ibus-rime 同理）：

```sh
pacman -S fcitx-rime rime-cantonese
```

修改 `~/.config/fcitx/rime/default.custom.yaml`：

```yaml
patch:
  schema_list:
    - schema: jyut6ping3
```

然後重新部署。