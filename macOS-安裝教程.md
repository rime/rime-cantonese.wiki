**第一步：** 去呢度安裝鼠須管輸入法 <https://rime.im/>

**第二步：** 安裝 plum，操作就係，打開你個 terminal，複製粘貼運行呢個命令：

```bash
curl -fsSL https://git.io/rime-install | bash
```

其中佢可能會彈出叫你安裝 git，要撳允許，冇 git 裝唔到 plum。

註：[點樣打開 Terminal?](https://support.apple.com/guide/terminal/open-or-quit-terminal-apd5265185d-f365-44cb-8b09-71a064a42125/mac)

（或者 <kbd>Ctrl</kbd> + <kbd>Enter</kbd> 用 spotlight 打 terminal 撳出嚟都得）

**第三步：** 運行下面兩個命令嚟安裝 rime-cantonese：

```
cd plum
bash rime-install :preset emoji sgalal/rime-opencc-latest cantonese tanxpyox/rime-custom:add:schema=jyut6ping3
```

**第四步：** 撳多次呢兩粒掣，完成

![](https://i.imgur.com/6a9CS1R.jpg)

跟住撳個 <kbd>ctrl</kbd> 再加 <kbd>`</kbd>，就可以睇到「粵語拼音」嘞。