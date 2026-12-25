# O Bricks 擴充商店的工具

檢查、打包 O Bricks 擴充功能的工具。由 obricks-kits 產生，**不要手改**。

```bash
npm ci                                            # 第一次：安裝用到的套件
node obricks-market-tools.mjs check <擴充資料夾>   # 檢查一個（或好幾個）擴充
node obricks-market-tools.mjs check . --market https://raw.githubusercontent.com/Antontek/extension-market/index/index.json
```

需要 Node.js 22 以上。`--market` 會和擴充商店上已經有的擴充比對 `lib/` 的檔名有沒有撞名，`--verbose` 會印出產生的程式碼。

積木在「主機目錄」裡的範例主機上檢查：O Bricks RP2040、RP2350、XBot（開發套件的範例主機）、標準測試板（每一種標準的埠都有，不是真的硬體）。
`extension.json` 的 `boards` 列了主機目錄裡沒有的板子時，那塊板子略過並提醒；一塊都沒有就沒辦法檢查，算失敗。
擴充放上網站後，網站會照每塊板子實際的設定判斷能不能用。
