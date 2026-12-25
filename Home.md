本頁集中説明 **中州韻粵語拼音方案（`rime-cantonese`）** 嘅安裝配置、上下游詞庫架構、正字與審音原則、資料來源及進階自定義方法。基本使用教學（聲調按鍵、反查、模糊音、聯想詞開關）請先參閱主倉庫 [README](https://github.com/rime/rime-cantonese#readme)。

---

## 下載、安裝與解除安裝

### 1. 各平台安裝方式

> [!TIP]
> 一般桌面同手機用家建議直接前往 [**jyutping.net**](https://jyutping.net) 一鍵下載安裝包，各平台圖文步驟與常見安裝問題請見 [**jyutping.net/#faq**](https://jyutping.net/#faq)。

| 平台 | 推薦安裝方法 |
| :--- | :--- |
| **Windows** | 於 [jyutping.net](https://jyutping.net) 或 [GitHub Releases](https://github.com/rime/rime-cantonese/releases) 下載 `weasel-*-rime-cantonese.exe` 小狼毫一鍵安裝包 |
| **macOS** | 於 [jyutping.net](https://jyutping.net) 或 [GitHub Releases](https://github.com/rime/rime-cantonese/releases) 下載 `Squirrel-*-rime-cantonese.pkg` 鼠鬚管安裝包（安裝後需**登出再登入**） |
| **Debian / Ubuntu** | `sudo apt install ibus-rime rime-data-jyut6ping3`（或配搭 `fcitx5-rime`） |
| **Arch / Manjaro** | `sudo pacman -S rime-cantonese` |
| **NixOS** | `rime-data` 已內置全套 `rime-cantonese` 碼表 |
| **FreeBSD / NetBSD** | FreeBSD Ports：`chinese/rime-cantonese`；NetBSD `pkgsrc`：`inputmethod/rime-cantonese` |
| **Gentoo** | 為 `app-i18n/rime-data` 啓用 `extra` USE flag 後 emerge 安裝 |
| **東風破（`plum`）** | `curl -fsSL https://git.io/rime-install \| bash -s -- cantonese`（配方：℞ `cantonese`） |
| **Android / iOS 手動部署** | 於 [GitHub Releases](https://github.com/rime/rime-cantonese/releases) 下載 `rime-cantonese-*-schema.zip`，整包解壓放入手機端 Rime 用戶資料夾（已連同反查依賴、`opencc/`、詞頻表及聯想庫打包好） |

### 2. 各平台 Rime「用戶資料夾」路徑

自定義外觀、模糊音或手動更新碼表時，**切勿直接修改「程式資料夾」入面嘅出廠檔案**，請一律喺以下**「用戶資料夾」**新增 `*.custom.yaml` 補丁或放入更新檔，然後撳「重新部署（Deploy）」：

| 平台／前端 | 用戶資料夾路徑 |
| :--- | :--- |
| **Windows（小狼毫 Weasel）** | `%APPDATA%\Rime` |
| **macOS（鼠鬚管 Squirrel）** | `~/Library/Rime` |
| **Linux（IBus Rime）** | `~/.config/ibus/rime` |
| **Linux（Fcitx5 Rime）** | `~/.local/share/fcitx5/rime` |
| **Android（同文 Trime）** | `/sdcard/rime`（或應用程式設定內指定嘅用戶目錄） |

### 3. 解除安裝與封裝版權

- **Windows 解除安裝**：前往系統「設定」→「應用程式」→ 搜尋「小狼毫輸入法」→「解除安裝」。
- **macOS 解除安裝**：喺 Finder 撳 `Command + Shift + G`，輸入 `/Library/Input Methods/`，刪除 `Squirrel.app` 後重新開機。
- **授權協議**：本方案及全套粵拼詞庫、詞頻表均以 **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** 發佈；官方一鍵安裝包內附嘅前端主程式（Windows [小狼毫 Weasel](https://github.com/rime/weasel)、macOS [鼠鬚管 Squirrel](https://github.com/rime/squirrel)、Android [同文 Trime](https://github.com/osfans/trime)）均循 **GPLv3** 協議發佈。

---

## 詞庫架構與自動同步流程

本項目採用「**上游單一真值源 CSV ＋ 下游全自動編譯**」架構：

1. **上游詞庫倉庫 [`CanCLID/rime-cantonese-upstream`](https://github.com/CanCLID/rime-cantonese-upstream)**（所有收字、收詞、審音工作均喺上游進行，共 6 份 100% 標音 CSV）：
   - `char.csv`：單字讀音表（逾 3.4 萬條，標明常用度層級 `預設`／`常用`／`罕見`／`棄用`、本調／變調、文白異讀）
   - `variant.csv`：異體字分類降權表（壓低罕見古字或日韓異體喺單字候選嘅排序）
   - `word.csv`：通用詞彙、四字成語及純漢字擬聲詞（逾 15.5 萬條）
   - `phrase.csv`：高頻粵語口語構式、跨詞短語、俗語、諺語及歇後語（逾 1.3 萬條）
   - `proper_nouns.csv`：專有名詞庫（逾 5.4 萬條，涵蓋嶺南粵桂港澳四級行政區劃、地鐵／鐵路車站、兩廣道路橋隧、香港官方街道與郊遊徑，以及維基知名人名、機構、品牌、作品等十大類別）
   - `lettered.csv`：含拉丁字母、數字或符號嘅粵語混雜詞與外來語（如 `9up`、`阿Sir`、`卡拉OK` 等）
2. **下游方案倉庫 [`rime/rime-cantonese`](https://github.com/rime/rime-cantonese)**：
   - 每週透過 GitHub Actions 執行 `scripts/fetch_upstream.py`，自動從上游生成三份有音碼表：`jyut6ping3.chars.dict.yaml`、`jyut6ping3.words.dict.yaml`（合併 `word` + `phrase` + `proper_nouns`）及 `jyut6ping3.lettered.dict.yaml`。
   - 配合基於消歧粵語口語語料統計嘅 `essay-cantonese.txt`（八股文詞頻表，零無標音死詞）及 `predict-cantonese.db`（同源二元聯想詞庫）。

---

## 字形、正字與審音原則

### 1. 字形標準（OpenCC「從分不從合」基準）

- **單字**：收錄所有傳統漢字及其異體字（如同時收錄「爲／為」、「溼／濕」、「檯／枱」），**唔收錄大陸簡化字**（如「为」、「湿」）。
- **詞條**：上游詞條統一採用 **OpenCC 傳統漢字基準字形**（例如詞表只存「因爲」、「屋企裏邊」）。由於 OpenCC 基準字形遵循「從分不從合」，保留最多語源區分信息，只需維護一份底表，即可經 Rime 內置 OpenCC 濾鏡準確轉換成 **香港傳統漢字（預設）**、**OpenCC 傳統漢字**、**臺灣傳統漢字** 及 **大陸簡化漢字**。
- **名從主人例外**：部分官方名稱具有固定用字分野（例如港鐵官方路綫名用「綫」如「東鐵綫」、「屯馬綫」），專名表會尊重官方寫法並兼收通行寫法。

### 2. 粵語正字與語氣詞規範

鑑於粵語民間書寫常有同音假借混用，本詞庫遵循「一個漢字對應一個語素」原則及 [`CanCLID/typo-corrector`](https://github.com/CanCLID/typo-corrector) 正字規範統一詞條用字（例如助詞 `saai3` 統一用「晒」如「唔該晒」，花費金錢 `sai2 cin2` 用正字「使錢」而唔收白字「駛錢」）：

- 常用字規範詳表：[《粵文常見錯別字》（jyutping.org）](https://www.jyutping.org/blog/typo/)
- 語氣詞規範詳表：[《粵語語氣詞》（jyutping.org）](https://www.jyutping.org/blog/particles/)

### 3. 標音與審音原則

- **嚴分正音**：預設嚴格區分 `ng-/∅-`（疑影）、`n-/l-`（泥來）、`gw-/g-` 同 `kw-/k-`、`-n/-ng` 及 `-t/-k` 韻尾，唔將懶音寫入底表（需要模糊音嘅用家可於 `jyut6ping3.schema.yaml` 取消相應 `derive` 註釋）。
- **實際口語變調標音**：詞條與專有名詞一律按粵語**實際連讀／口語變調讀音**標註，並針對嶺南地名、街道及姓氏多音字逐一審訂（例如：`土瓜灣 tou2 gwaa1 waan4`、`西灣河 sai1 waan1 ho2`、`調景嶺 tiu4 ging2 leng5`、`大嶼山 daai6 jyu4 saan1`、`番禺 pun1 jyu4`、`十八甫 sap6 baat3 pou2`、`十三行 sap6 saam1 hong2/hong4`）。

---

## 字音、詞表與語料資料來源

### 單字音主數據源及參考文獻
- 香港語言學學會《電腦用漢字粵語拼音表》：[`lshk-org/jyutping-table`](https://github.com/lshk-org/jyutping-table)
- [Unicode Unihan `kCantonese`](https://www.unicode.org/charts/unihan.html)
- 香港中文大學[《粵語審音配詞字庫》](https://humanum.arts.cuhk.edu.hk/Lexis/lexi-can/)
- [《廣州話正音字典》](https://github.com/jyutnet/cantonese-books-data/tree/master/2004_%E5%BB%A3%E5%B7%9E%E8%A9%B1%E6%AD%A3%E9%9F%B3%E5%AD%97%E5%85%B8)及[《常用字廣州話讀音表》](https://github.com/jyutnet/cantonese-books-data/tree/master/1992_%E5%B8%B8%E7%94%A8%E5%AD%97%E5%BB%A3%E5%B7%9E%E8%A9%B1%E8%AE%80%E9%9F%B3%E8%A1%A8)
- 《粵音小鏡》及[香港增補字符集（HKSCS）](https://www.digitalpolicy.gov.hk/tc/our_work/data_governance/policies_standards/ccli/hkscs/)

### 詞彙與專有名詞數據源
- [粵語辭叢（Jyutjyu）](https://github.com/jyutjyucom/jyutjyu)（整合《實用廣州話分類詞典》、《廣州話俗語詞典》、《廣州方言詞典》、《現代粵語詞典》、《廣州話詞典》等）
- [粵音朗讀測試字詞表（CRAT Wordlist）](https://github.com/cala-hk/crat-wordlist)
- [粵典（words.hk）](https://words.hk/) 及 [冚唪唥粵文](https://hambaanglaang.hk/)
- [維基詞典（Wiktionary）](https://en.wiktionary.org/)、[維基數據（Wikidata CC0）](https://www.wikidata.org/)、[粵文維基百科](https://zh-yue.wikipedia.org/)及中文維基百科專名標音
- [香港政府「資料一線通」（data.gov.hk）](https://data.gov.hk/) 官方道路網絡、街道及郊遊徑名冊
- Kingsley Bolton & Christopher Hutton, _A Dictionary of Cantonese Slang_；《地道廣州話用語》

### 口語詞頻（`essay-cantonese.txt`）與聯想詞庫（`predict-cantonese.db`）語料
- Mozilla Common Voice 粵語語料（`yue` + `zh-HK`）
- YouTube 粵語字幕語料及 WenetSpeech-Yue 純粵語語音轉寫語料
- 香港立法會粵語會議紀錄（全數經正字法歸一化、書面官話過濾及同形詞語境消歧加權統計）

---

## 進階自定義與常見問題

### 1. macOS 鼠鬚管（Squirrel 1.x）還原舊版外觀、候選字數與狀態顯示

新版安裝包採用 Squirrel 1.x，若想還原舊版（0.16.2）灰底橙框配色同字體，可喺 `~/Library/Rime/squirrel.custom.yaml` 加入：

```yaml
patch:
  style/color_scheme: custom
  style/corner_radius: 10
  style/border_height: 0
  style/border_width: 0
  style/line_spacing: 10
  style/base_offset: 0
  style/font_face: "Lucida Grande"
  style/font_point: 21
  style/label_font_point: 18
  style/comment_font_point: 18

  preset_color_schemes:
    custom:
      name: 自定義配色
      author: "Henry Chan"
      back_color: 0xececec
      label_color: 0x757575
      candidate_text_color: 0x242424
      comment_text_color: 0x757575
      hilited_candidate_back_color: 0xfbd6bb
      hilited_candidate_label_color: 0x757575
      hilited_candidate_text_color: 0x242424
      hilited_comment_text_color: 0x757575
```

如果想改為每頁顯示 10 個候選詞，並將選單列圖示由「粵 / 英」改為「中 / ABC」，可於 `~/Library/Rime/jyut6ping3.custom.yaml` 加入：

```yaml
patch:
  "menu/page_size": 10
  "switches/@0":
    name: ascii_mode
    reset: 0
    states: [ 中, ABC ]
```

### 2. 點解手機端（同文 Trime／倉輸入法）手動淨複製 `schema` 同 `dict` 會部署失敗？

因為 `jyut6ping3.schema.yaml` 預設啟用咗香港字形／Emoji OpenCC 濾鏡及五種反查（`loengfan`、`cangjie5`、`quick5`、`stroke`、`luna_pinyin`），淨複製主碼表會缺少 `opencc/t2hkf.json`、`emoji_cantonese` 或反查字典。建議直接下載 [Releases](https://github.com/rime/rime-cantonese/releases) 入面嘅 **`rime-cantonese-*-schema.zip`** 整包解壓放入手機 Rime 用戶資料夾再重新部署，即可一次過配齊所有依賴。
