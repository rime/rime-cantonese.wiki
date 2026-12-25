> [!NOTE]
>
> 本頁面內容已移至 [jyutping.net/#faq](https://jyutping.net/#faq)。

## 可選步驟：自定義外觀 Optional: Customise the appearance

將[呢個檔案](https://gist.githubusercontent.com/laubonghaudoi/40f4ad4036a321a21fb2f32229892f55/raw/958e050a57cc3da7abe0ba16510d61e95ad2b9ee/squirrel.custom.yaml)另存爲你嘅 Rime 用戶文件夾（`~/Library/Rime/`）入邊，重新部署，就可以見到個外觀變化嘞。

Put [this file](https://gist.githubusercontent.com/laubonghaudoi/40f4ad4036a321a21fb2f32229892f55/raw/958e050a57cc3da7abe0ba16510d61e95ad2b9ee/squirrel.custom.yaml) into your Rime UserData folder (`~/Library/Rime/`), and then redeploy.

### 還原舊版鼠鬚管（Squirrel 0.16.2）介面風格、每頁 10 個候選詞及「中 / ABC」狀態顯示

新版安裝包採用鼠鬚管 Squirrel 1.x，預設外觀與舊版（0.16.2）唔同。如果想還原舊版配色與字體，可以喺 `~/Library/Rime/squirrel.custom.yaml` 加入：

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

若同時想改為每頁 10 個候選字及將狀態列顯示由「粵 / 英」改回「中 / ABC」，可分別喺 `~/Library/Rime/default.custom.yaml` 設定 `"menu/page_size": 10`，以及喺 `~/Library/Rime/jyut6ping3.custom.yaml` 加入：

```yaml
patch:
  "menu/page_size": 10
  "switches/@0":
    name: ascii_mode
    reset: 0
    states: [ 中, ABC ]
```

儲存後點擊輸入法選單「重新部署（Deploy）」即可生效。
