# ExcellentEnchants zh-TW

ExcellentEnchants 的非官方繁體中文（zh-TW）在地化設定檔。

這個專案提供一份可以直接放進伺服器的設定基準，內容包含繁體中文語系檔、附魔名稱與描述、選單文字，以及主要設定檔註解。

本專案不是 ExcellentEnchants 官方專案，也不包含 ExcellentEnchants 的官方 jar 檔。

## Version

目前內容基於 ExcellentEnchants `5.4.1` 官方預設產生的設定檔整理。

目標 Minecraft Java Edition 版本為 `1.21.11`。

## Usage

先在伺服器上安裝並啟動 ExcellentEnchants，讓外掛產生預設設定檔。

停止伺服器後，將本專案內容複製到：

```text
plugins/ExcellentEnchants/
```

再次啟動伺服器即可使用繁體中文設定。此專案已將 `engine.yml` 的語系設定為：

```yml
Language: tw
```

如果伺服器上已經有自行調整過的 ExcellentEnchants 設定，請先備份再覆蓋。

## Notes

本專案保留 ExcellentEnchants 的預設玩法設定，只翻譯或整理文字內容。附魔權重、等級、花費、機率、分布規則、適用物品與互斥設定不在翻譯過程中調整。

`lang/lang_tw.yml` 是本專案提供的繁體中文語系檔；其他官方產生的語系檔會保留原樣。

## License

本專案採用 GPL-3.0-only 授權。

本專案是 ExcellentEnchants 的非官方繁體中文在地化／設定專案。

ExcellentEnchants 採用 GNU GPL v3 授權：
https://github.com/nulli0n/ExcellentEnchants-spigot

這些設定檔的部分內容是基於 ExcellentEnchants 的預設設定文字翻譯或整理而來。
