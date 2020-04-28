以 fcitx-rime 為例（ibus-rime 同理）：

```sh
pacman -S fcitx-rime rime-cantonese
```

喺 `~/.config/fcitx/rime/` 目錄入邊新建 `default.custom.yaml`：

```yaml
patch:
  schema_list:
    - schema: jyut6ping3
```

然後重新部署。