**註：本教程只適用於全新安裝RIME嘅用家。如果你之前有用開RIME嘅話，[請按此](https://github.com/rime/rime-cantonese/wiki/macOS-%E6%9B%B4%E6%96%B0%E7%A2%BC%E8%A1%A8%E6%95%99%E7%A8%8B)。**

**Note: This tutorial only applies to a fresh install. If you have already installed Rime, please click [here](https://github.com/rime/rime-cantonese/wiki/macOS-%E6%9B%B4%E6%96%B0%E7%A2%BC%E8%A1%A8%E6%95%99%E7%A8%8B).**

## 第一步 Step 1

去呢度安裝鼠須管輸入法 <https://rime.im/>。

Download the Rime Squirrel frontend software from <https://rime.im/>.

## 第二步 Step 2

打開你個 terminal，複製粘貼運行呢個命令：

Call the terminal, and use the following command to install the requisite IME libraries.

```sh
curl -fsSL https://git.io/rime-install | bash -s -- cantonese emoji CanCLID/rime-loengfan custom:set:config=default,key=installed_from,value=rime-cantonese custom:clear_schema_list custom:add:schema=jyut6ping3 custom:add:schema=cangjie5 custom:add:schema=stroke custom:add:schema=luna_pinyin lotem/rime-octagram-data lotem/rime-octagram-data@hant lotem/rime-octagram-data:customize:schema=jyut6ping3,model=hant
```

其中佢可能會彈出叫你安裝 git，要撳允許，冇 git 裝唔到 plum。

A prompt may appear if you have not installed git. Git is required for the code to function properly.

註：[點樣打開 Terminal？](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac)

Note: [How to open the terminal](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac)


（或者 <kbd>Ctrl</kbd> + <kbd>Enter</kbd> 用 spotlight 打 terminal 撳出嚟都得）

(Alternatively, you can use spotlight search to start the terminal)
## 第三步 Step 3

撳多次呢兩粒掣，完成

Click these two buttons to complete the setup.

![](https://i.imgur.com/6a9CS1R.jpg)

跟住撳個 <kbd>Ctrl</kbd> 再加 <kbd>`</kbd>（注意係數字 1 左邊嗰粒掣，唔係單引號！），就可以睇到「粵語拼音」嘞（你可能要撳=翻頁先睇到）。

Then, click <kbd>Ctrl</kbd> + <kbd>`</kbd> ('grave', the key on the top left corner) and select「粵語拼音」 (i.e. Cantonese). (You may need to navigate to the next page with <kbd>=</kbd>).

## 可選步驟：自定義外觀 Optional: Customise the appearance

將[呢個文件](https://gist.githubusercontent.com/laubonghaudoi/40f4ad4036a321a21fb2f32229892f55/raw/958e050a57cc3da7abe0ba16510d61e95ad2b9ee/squirrel.custom.yaml)另存爲你嘅 Rime 用戶文件夾入邊，重新部署，就可以見到個外觀變化嘞。

Put [this file](https://gist.githubusercontent.com/laubonghaudoi/40f4ad4036a321a21fb2f32229892f55/raw/958e050a57cc3da7abe0ba16510d61e95ad2b9ee/squirrel.custom.yaml) into your Rime UserData folder, and then redeploy. 

## 更新碼表步驟 Update instructions
[請按此](https://github.com/rime/rime-cantonese/wiki/macOS-%E6%9B%B4%E6%96%B0%E7%A2%BC%E8%A1%A8%E6%95%99%E7%A8%8B)。  
[Please click here](https://github.com/rime/rime-cantonese/wiki/macOS-%E6%9B%B4%E6%96%B0%E7%A2%BC%E8%A1%A8%E6%95%99%E7%A8%8B).

