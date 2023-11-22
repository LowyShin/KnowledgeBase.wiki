- [How to use the WEEKDAY function in Google Sheets](https://blog.sheetgo.com/google-sheets-formulas/weekday-formula-google-sheets/)

- [How to Get the Sheet Name in Google Sheets (Formula)](https://spreadsheetpoint.com/get-sheet-name-google-sheets/)

- [gsheet conditional formatting based on another cell](https://blog.hubspot.com/marketing/conditional-formatting-google-sheets)

- [import range from other sheet(official)](https://workspace.google.com/blog/product-announcements/g-suite-pro-tips-how-sync-one-spreadsheet-another-google-sheets)
  ```
  =IMPORTRANGE(“https://docs.google.com/spreadsheets/d/1RNez4bhTMt_evAdHrFOBHeBgk1l5HAWVTb43EKpYHR8/edit#gid=0","Sales Revenue by Quarter!A1:C10”)
  ```
  - 別スプレッドシートを参照 ＆ 自動更新 IMPORTRANGE
  - gsheet 他ワークブックの読み込み

* Find distance from 2 address on google sheet
  * https://it-soudan.com/how-to-get-distance-with-google-map-api/
* Calculate Datetime to minute and others
  * https://chaika.hatenablog.com/entry/2018/11/19/151434
* Convert Bitcoin and ethereum price to country currency
  * eg) get BTC to JPY price
  ```gs
  =GOOGLEFINANCE("Currency:BTCJPY")
  ```
* Get Bitcoin or Ethereum pricing history 
  * eg) BTC to JPY daily price from 367 days before
  ```gs
  =GOOGLEFINANCE("Currency:BTCJPY", "price", TODAY() - 367, TODAY(), "DAILY")
  ```

### Links

- [GAS(Google App Script)](https://github.com/LowyShin/KnowledgeBase/blob/master/wiki/google/google-apps-script.md)
