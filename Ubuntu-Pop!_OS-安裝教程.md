**註：本教程只適用於全新安裝RIME嘅用家。如果你之前有用開RIME嘅話，請使用[東風破](https://github.com/rime/plum)口令 `bash rime-install cantonese`**
# 第一步：準備安裝環境
* 打開你個 terminal，用以下嘅指令嚟安裝系統更新：
```sh
sudo apt-get update && sudo apt-get upgrade
```
# 第二步：安裝中州韻(ibus-rime)算法引擎
* 複製粘貼運行呢個命令嚟安裝輸入法後臺程式：
```sh
sudo apt-get install git ibus-rime -y
```
# 第三步：安裝粵語輸入法同埋相關程式
* 以呢一條指令嚟安裝語言模型、emoji、繁簡轉換器同埋粵語拼音輸入法
```sh
curl -fsSL https://git.io/rime-install | bash -s -- cantonese emoji sgalal/rime-opencc-latest custom:set:config=default,key=installed_from,value=rime-cantonese custom:add:schema=jyut6ping3 lotem/rime-octagram-data lotem/rime-octagram-data@hant lotem/rime-octagram-data:customize:schema=jyut6ping3,model=hant
```
# 第四步：啓用ibus-rime
0. [Ubuntu/popOS新用家無需理會] 開啓 `IME configuration`, 選取 `ibus` 爲預設輸入法引擎。
1. 去系統設定， 開啓【Region & Language】介面。

2. 撳`Input Sources`個`+`掣, 然後撳`...`(更多），跟住輸入`rime`搜尋Rime輸入法。（如果見唔到可以重開再試過，Ubuntu用家會喺「Others」入面搵到，popOS用家嘅話會喺其中一個「Chinese」入面搵到）

![](https://imgur.com/download/Cmv3OxQ)

3. 撳`add`新增輸入法。

4. 用<kbd>super</kbd> + <kbd>space</kbd>切換至Rime，然後撳<kbd>ctrl</kbd> + <kbd>`</kbd> 揀【粵語拼音】。

\~搞掂\~

## 更新碼表步驟
運行以下代碼即可更新輸入法檔案和詞庫資料：
```sh
cd plum
bash rime-install cantonese
```