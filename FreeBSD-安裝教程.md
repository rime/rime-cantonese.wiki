# 安裝方法

## 安裝 fcitx5 輸入法程式

```sh
pkg install fcitx5 fcitx5-configtool fcitx5-gtk fcitx5-qt zh-fcitx5-rime zh-rime-essay
```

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

## 安裝 rime-cantonese 方案

由於 pkg 內未必為最新版本，建議手動安裝。

```sh
mkdir -p ~/.local/share/fcitx5/rime/opencc
git clone https://github.com/rime/rime-cantonese.git ~/.rime-cantonese
ln -s ~/.rime-cantonese/*.yaml ~/.local/share/fcitx5/rime
ln -s ~/.rime-cantonese/*.txt ~/.local/share/fcitx5/rime
ln -s ~/.rime-cantonese/opencc/* ~/.local/share/fcitx5/rime/opencc
git clone https://github.com/CanCLID/rime-loengfan.git ~/.rime-loengfan
ln -s ~/.rime-loengfan/*.yaml ~/.local/share/fcitx5/rime
git clone https://github.com/rime/rime-stroke.git ~/.rime-stroke
ln -s ~/.rime-stroke/*.yaml ~/.local/share/fcitx5/rime
```

新建 `~/.local/share/fcitx5/rime/default.custom.yaml`：

```yaml
patch:
  schema_list:
    - schema: jyut6ping3
```

然後重新部署。

可以使用 [hosxy/Fcitx5-Material-Color](https://github.com/hosxy/Fcitx5-Material-Color) 等佈景主題。

# 更新方法

```sh
git -C ~/.rime-cantonese pull
git -C ~/.rime-loengfan pull
```

然後重新部署。

# 卸載方法

## 卸載 rime-cantonese 方案

```sh
rm -rf ~/.rime-cantonese
rm -rf ~/.rime-loengfan
rm -rf ~/.rime-stroke
find -L ~/.local/share/fcitx5/rime -maxdepth 1 -type l -exec rm -- {} +
find -L ~/.local/share/fcitx5/rime/opencc -maxdepth 1 -type l -exec rm -- {} +
rm -f ~/.local/share/fcitx5/rime/default.custom.yaml
```

## 卸載 fcitx5 輸入法程式

```sh
pkg remove fcitx5 fcitx5-configtool fcitx5-gtk fcitx5-qt zh-fcitx5-rime zh-rime-essay
rm -f ~/.xprofile
```