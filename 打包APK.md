# 打包 Android APK

> 卡溜趴實際在用的做法,任何 Android App 照做。完整範例:`nmymdf/travel-ledger` 的 `app/build.gradle.kts`(簽章與指紋檢查)與 `docs/android-env-setup.sh`(雲端裝 Android SDK)。

## 0. 先確認
1. **套件名稱**(`applicationId`):給人裝過就不要再改。
2. 已經有人裝了舊版嗎?有的話新版**必須用同一把金鑰**,先找出舊金鑰;第一次就建立正式金鑰(第 3 節),之後永遠用它。
3. `./gradlew :app:assembleDebug` 能不能過。

## 1. 雲端環境
- 網路允許:`dl.google.com`、`maven.google.com`、`repo.maven.apache.org`、`plugins.gradle.org`。
- 環境的 setup script 放 travel-ledger 的 `docs/android-env-setup.sh` 內容(裝 SDK 35、build-tools 35);`local.properties` 寫 `sdk.dir=/opt/android-sdk`(不 commit)。
- 設定方式有疑問時用 `read_documentation` 查 environment.setup_script / network / secrets,再告訴爸爸去哪裡設定。

## 2. 給人用的一律是正式版
Debug 版的臨時金鑰每個容器都不同,換了環境就**無法覆蓋更新**;正式版用自己保管的金鑰,可以一直更新。

## 3. 建立正式金鑰(第一次)— 一定要馬上交出 .txt

> **雲端電腦會被回收換新,金鑰只放在電腦裡等於隨時會遺失。** 金鑰遺失 = 已安裝的人永遠無法覆蓋更新(只能備份、移除、重裝)。所以產生金鑰後**同一個回合**就要做完下面三步,**沒做完不准打包正式版**。爸爸不用每次提醒。

```
keytool -genkeypair -v -keystore release.keystore -alias release -keyalg RSA -keysize 4096 -validity 36500 \
  -storepass <密碼> -keypass <密碼> -dname "CN=<作者>"
keytool -list -v -keystore release.keystore -storepass <密碼> | grep SHA256   # 指紋
```

1. **做一個 `.txt` 交給爸爸**(放 scratchpad,用 SendUserFile 傳),檔名 `<App名稱>-簽章金鑰.txt`,內容:
   ```
   App:<名稱>   套件名稱:<applicationId>   產生日期:<YYYY-MM-DD>
   別名(alias):release   密碼(store/key):<密碼>
   SHA-256 指紋:<指紋>
   環境變數名稱:<APP>_KEYSTORE_B64(密碼另設 <APP>_KEYSTORE_PASSWORD)
   還原方法:把下面整段 base64 貼到雲端環境的環境變數 <APP>_KEYSTORE_B64(環境選單 → Edit → 環境變數),開新對話即可。
   ----- base64 -----
   <base64 -w0 release.keystore 的整段結果>
   ```
   請爸爸存到 **Google 雲端硬碟的「App 金鑰」資料夾**(一個 App 一個 .txt)。
2. **請爸爸把 base64 存成環境變數** `<APP>_KEYSTORE_B64`(和密碼 `<APP>_KEYSTORE_PASSWORD`),換電腦時打包會自動還原。不要叫他把內容貼進對話。
3. 把指紋寫進 build 檔的檢查,以及該 App 的 `CLAUDE.md`「目前狀態」(只寫指紋前幾碼,不寫密碼和 base64)。

- `.txt`、`.keystore`、`.b64` **絕不 commit**(repo 多半公開)。
- **以後每次開工**:如果這台電腦找不到金鑰,也沒有環境變數,**不要產生新金鑰**(那會讓已安裝的手機無法更新),先請爸爸用雲端硬碟裡的 `.txt` 設定環境變數。真的找不到,才跟爸爸討論換新金鑰(已安裝的人要先備份、移除、重裝;其他手機不重裝也能互傳檔案)。

## 4. build.gradle.kts
照 travel-ledger 的寫法:金鑰從環境變數(base64)或 `local.properties` 讀;`assembleRelease` 前**檢查指紋**,不符就停止。`.gitignore` 至少有 `/local.properties`、`*.keystore`、`*.jks`、`*.b64`、`build/`。

## 5. 打包、驗證、交付
```
./gradlew :app:testDebugUnitTest
./gradlew :app:assembleRelease
$ANDROID_HOME/build-tools/35.0.0/apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk
```
- SHA-256 要等於記下的指紋。
- 每版 `versionCode` +1(一定要變大)、`versionName` 改新版號。
- 複製成好認的名字(`<App>-v1.0.1.apk`),用 SendUserFile 傳給爸爸。

## 6. 告訴爸爸怎麼裝
LINE 傳給自己或放雲端硬碟 → 點開 → 第一次允許「安裝不明來源的應用程式」→ 之後新版直接點開覆蓋,資料保留。不要先移除舊版(會刪資料)。

## 7. 常見問題
- 「應用程式未安裝/與現有套件衝突」:簽章不同(例如之前裝的是 debug 版),只能移除重裝。
- Gradle 下載 429/逾時:重試、檢查網路允許清單。
- 容器重開金鑰不見:正常,應該放在環境變數,build 時還原。
