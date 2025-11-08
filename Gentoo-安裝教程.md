> [!NOTE]
>
> 本頁面內容已移至 [jyutping.net/#faq](https://jyutping.net/#faq)。
>
> 通過 package manager 安裝嘅碼表（詞庫）多已過時，請根據以上連結嘅指引安裝同下載最新碼表。

# Gentoo 安裝教程

## 安裝 Fcitx 或 IBus

首先根據個人偏好安裝 Fcitx 或 IBus：

* [Fcitx](https://wiki.gentoo.org/wiki/Fcitx)
* [IBus](https://wiki.gentoo.org/wiki/IBus)

## 安裝 rime-data

`rime-cantonese` 收納於 gentoo 官方 portage 嘅 `>=app-i18n/rime-data-1.0.20241201-r1` (`~amd64`) 內，需要通過 `extra` `USE` flag 開啓：

```shell
# echo 'app-i18n/rime-data' >> /etc/portage/package.accept_keywords/package.accept_keywords
# echo 'app-i18n/rime-data use' >> /etc/portage/package.use/package.use

# emerge -1av >=app-i18n/rime-data-1.0.20241201-r1
```

## 配置 Rime

修改 `~/.local/share/fcitx5/rime/default.custom.yaml`（Fcitx5）或 `~/.config/ibus/rime/default.custom.yaml`（IBus），將 `- schema: jyut6ping3` 加入 `patch.schema_list`。

重新部署 Rime 後即可使用粵語拼音。