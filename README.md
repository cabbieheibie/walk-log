# 走路日記（PWA）

走路機每日紀錄：日期、體重、中午／晚上走路分鐘（自動加總）、速度 6–10 km/h／散步、坡度 10%、
每月成績單（與上月比較、−1 kg 目標進度、最重一天 vs 基準線、煙火與勵志小語）、JSON 備份。
純前端、零套件，資料只存在手機瀏覽器（localStorage）。

## 放到網路上
GitHub repo 根目錄放：index.html、manifest.json、sw.js、icons/ → Settings → Pages → main / root。

## 更新程式後
把 `sw.js` 第 3 行的 `CACHE` 版本號 +1，手機才會換成新版。

## 備份
設定頁 → 備份。匯入採「合併」：同一天以備份檔為準。
