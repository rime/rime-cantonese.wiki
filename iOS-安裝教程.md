> [!Note]
> 直接安裝以下任意一個 app，即裝即用粵拼輸入法：
> - [Cantoboard](https://apps.apple.com/app/cantoboard/id1556817074)
> - [粵拼](https://apps.apple.com/app/jyutping-cantonese-keyboard/id1509367629)
> - [TypeDuck 打得輸入法](https://apps.apple.com/app/typeduck/id6451192641)

如果遇到安裝問題，歡迎加入以下用户群組尋求幫助：

- [Cantoboard Telegram 組](https://t.me/cantoboard)
- [粵拼 Telegram 組](https://t.me/jyutping)


<details>
<summary>iRime 安裝方法（已過時）</summary>
### 1\. 去 App Store 下載 iRime

![](https://i.imgur.com/X1aalv6.jpg)

### 2\. 打開 Wi-Fi，並確保電腦同電話都連接緊一樣嘅 Wi-Fi

### 3\. 打開 iRime，點擊「電腦快傳」

![](https://i.imgur.com/SU6YMEl.jpg)

### 4\. 將你睇到嘅號碼（以下圖為例：192.168.0.140）輸入 internet browser 嘅 address bar，然後撳 <kbd>Enter</kbd>。注意：唔可以離開以下界面，包括鎖屏！

![](https://i.imgur.com/we6c9jw.jpg)

### 5\. 將帶聲調嘅粵拼方案文件用電腦上載上去

![](https://i.imgur.com/kqIhBko.png)

![](https://i.imgur.com/jkHeRmu.png)

### 6\. 搵 `default.custom.yaml` 文件並下載落嚟。如果冇嘅話，就跳過呢個步驟，自己新建

![](https://i.imgur.com/TOtX5JJ.png)

### 7\. 用 notepad 打開（先打開 notepad，再將 `default.custom.yaml` 拉入去 notepad）。加上以下呢一項，之後保存

![](https://i.imgur.com/5nMLPKM.png)

如果自己新建個文件，只需要打開 notepad 並直接複製粘貼下面嘅代碼。然後保存，再將個文件命名為 `default.custom.yaml`。

```yaml
patch: 
  schema_list:
  - schema: jyut6ping3
```

![](https://i.imgur.com/RUqtfPM.png)

![](https://i.imgur.com/rwXFwTR.png)

### 8\. 將電腦上嘅 `default.custom.yaml` 刪除，再上載頭先啱啱改好嘅 `default.custom.yaml`

### 9\. 退出喺電話上嘅界面，並撳部署。

![](https://i.imgur.com/abZPKdU.jpg)

### 10\. 去選擇方案，揀粵語拼音就可以喺 iRime 上打有聲調嘅粵拼

![](https://i.imgur.com/g12PXCh.jpg)

![](https://i.imgur.com/uzxdpbi.jpg)

參考：<https://drive.google.com/drive/folders/17OvJAkmvR_5oRQzZo_RrDx7t4Xg-hidd>

</details>