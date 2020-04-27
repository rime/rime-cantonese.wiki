**第一步：** 去呢度安裝鼠須管輸入法 https://rime.im/ ;

**第二步：** 安裝 plum，操作就係，打開你個 terminal，複製粘貼運行呢個命令：

```bash
curl -fsSL https://git.io/rime-install | bash
```

其中佢可能會彈出叫你安裝 git，要撳允許，冇 git 裝唔到 plum。

註：[點樣打開 Terminal?](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac)

（或者 <kbd>ctrl</kbd> + <kbd>enter</kbd> 用 spotlight 打 terminal 撳出嚟都得）

**第三步：** 運行下面兩個命令嚟安裝 rime-cantonese 碼表：

```
cd plum
bash rime-install cantonese
```

**第四步：** 你見到佢下載安裝完個 cantonse 碼表之後，要右上角撳呢個鼠須管輸入法嘅用戶設定。然後你會見到有好多文件，其中有一個叫 `default.yaml`

![](https://i.imgur.com/gjr9kXX.jpg)

**第五步：** 打開呢個 `default.yaml` 文件，可以見到下面有一排字，其中幾行係噉嘅。

![](https://i.imgur.com/b3wbFhZ.jpg)

將嗰行 schema 嘅字複製多一行，改成：

`- schema: jyut6ping3`

唔要嘅嗰啲方案，例如 `luna_pinyin` 嗰啲，刪嗮佢都得。

**第六步：** 撳多次呢兩粒掣，完成

![](https://i.imgur.com/6a9CS1R.jpg)

跟住撳個 <kbd>ctrl</kbd> 再加 <kbd>`</kbd>，就可以睇到「粵語拼音」嘞。