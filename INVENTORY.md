# 清冊：不當標註台灣的公開來源

更新日期：2026-12-25

> 這份檔案由網站庫 [taiwan-name-watch](https://github.com/studentlin2004/taiwan-name-watch) 的資料產生，不要直接改。要改內容，先改網站庫，再執行 `npm run export`。

證據強度：

- **已核實**：打開公開頁面親眼看到原文，有日期和截圖。
- **待複查**：有文獻或有人回報，但還沒有截圖，或還沒打開現行頁面。送外交部前要再看。
- **已結案**：曾經發生，後來改正，或只是歷史文件。

這不是「除了美國以外所有國家」的完整名單。真正系統性、影響大的是國際標準，不是各國民間網站。

## A. 已核實

### TW-01 ISO 3166-1

| 項目 | 內容 |
|------|------|
| 使用名稱 | `TAIWAN, PROVINCE OF CHINA / Taiwan (Province of China)` |
| 出版者 | 國際標準化組織（瑞士） |
| 類型 | 標準 |
| 看到的位置 | 公開瀏覽平台對代碼 TW 的大寫短名與小寫短名。Alpha-3 代碼 TWN，數字碼 158，獨立欄標示 No。 |
| 頁面 | <https://www.iso.org/obp/ui/#iso:code:3166:TW> |
| 核對 | 2026-12-01（要先同意 ISO 的瀏覽條款才看得到，由站長人工核對，不列入自動巡檢） |
| 說明 | 這是目前影響最大的一筆。軟體、資料庫、地圖與下拉選單常直接套用 ISO 國名。ISO 歷史 FAQ 說明名稱來自聯合國來源，並表示以此保持政治中立。同一套標準裡，台灣也出現在中國的一級行政區目錄，代碼曾為 CN-71，2017 年改為 CN-TW（Taiwan Sheng）。 |
| 可以做 | 截下短名、代碼與獨立欄，連同本頁說明送給外交部，請其透過友邦與 ISO 3166 維護機構持續推動。 |
| 不要做 | 不要期待一封民眾信就能改掉國際標準。這不是某個網站打錯字。 |
| 存證截圖 | [2026-12-01 ISO 3166 公開瀏覽平台代碼 TW：Short name 寫 TAIWAN, PROVINCE OF CHINA，Independent 標 No](https://pilotroger.com/taiwan-name-watch/evidence/iso-3166-tw-2026-12-01.png) |

### TW-02 Mastersportal

| 項目 | 內容 |
|------|------|
| 使用名稱 | `Taiwan (China)` |
| 出版者 | Studyportals（荷蘭） |
| 類型 | 網站 |
| 看到的位置 | 外國訪客看到的碩士搜尋頁：標題（Master's degrees in Taiwan (China)）、麵包屑、簡介、Location 篩選欄與城市欄（例如 Taichung, Taiwan (China)）。 |
| 頁面 | <https://www.mastersportal.com/search/master/taiwan> |
| 核對 | 2026-12-25（同一天分別從美國與台灣打開比對） |
| 說明 | 同一個網址，從台灣打開寫 Taiwan，從美國打開寫 Taiwan (China)；12 月 1 日切換成荷蘭訪客，看到的也是 Taiwan (China)。想來台灣留學的國際學生看到的是後者，台灣人自己打開反而看不出來。它是民間網站，不是荷蘭政府。 |
| 可以做 | 在台灣打開時，先把頁面上的 Personalised for students from 切成外國國籍（例如 Netherlands），就會看到 Taiwan (China)。可以自己截圖，也可以用本站的存證截圖。一邊寄英文信給 Studyportals，一邊通報台灣外交部。 |
| 不要做 | 不要在還沒切到外國視角確認頁面時就發文。不要把這筆寫成荷蘭政府的官方立場或寄給荷蘭政府。 |
| 存證截圖 | [2026-12-25 從美國打開：標題寫 Master's degrees in Taiwan (China)，城市欄寫 Taichung, Taiwan (China)](https://pilotroger.com/taiwan-name-watch/evidence/mastersportal-us-2026-12-25.png)<br>[2026-12-25 同一天從台灣打開同一頁：標題與城市欄只寫 Taiwan](https://pilotroger.com/taiwan-name-watch/evidence/mastersportal-tw-2026-12-25.png)<br>[2026-12-01 12 月 1 日切換為荷蘭訪客：標題寫 Master's degrees in Taiwan (China)](https://pilotroger.com/taiwan-name-watch/evidence/mastersportal-2026-12-01.png) |

### TW-03 聯合國統計司 M49 代碼說明

| 項目 | 內容 |
|------|------|
| 使用名稱 | `Taiwan Province of China` |
| 出版者 | 聯合國統計司 |
| 類型 | 組織 |
| 看到的位置 | M49 代碼頁的 Questions & Answers 分頁，題目是 Why is Taiwan Province of China not shown in the M49?。同一頁的國家與地區代碼表裡，沒有台灣這一列。 |
| 頁面 | <https://unstats.un.org/unsd/methodology/m49/> |
| 核對 | 2026-12-25（代碼表與問答區都逐列看過） |
| 說明 | 頁面的說法是：依 1971 年聯合國大會第 2758 號決議，M49 把台灣視為中國（代碼 156）的一部分，純統計用途可以用代碼 158。ISO 說自己的國名來自聯合國，所以這裡是 TW-01 的源頭。第 2758 號決議處理的是中國在聯合國的代表權，決議文沒有提到台灣。 |
| 可以做 | 和 TW-01 併成同一件事通報外交部：附上問答區截圖，說明 ISO 與下游軟體的寫法從這裡來。 |
| 不要做 | 不要說聯合國的代碼表列了 Taiwan Province of China，表上沒有這一列，寫法出現在問答區。 |
| 存證截圖 | [2026-12-25 聯合國統計司 M49 問答區：稱 Taiwan Province of China，並說明視為中國（代碼 156）的一部分](https://pilotroger.com/taiwan-name-watch/evidence/un-m49-2026-12-25.png) |

### TW-05 宿霧太平洋航空 Cebu Pacific

| 項目 | 內容 |
|------|------|
| 使用名稱 | `Taiwan (China)` |
| 出版者 | 宿霧太平洋航空（菲律賓） |
| 類型 | 航空 |
| 看到的位置 | 官方客服中心的台北旅遊指南（Taipei Travel Guide）：簡介、機場說明與入境須知都寫 Taiwan (China)，連台灣的入國登記表 Taiwan Arrival Card 也寫成 Taiwan (China) Arrival Card。 |
| 頁面 | <https://help.cebupacificair.com/article/taipei-travel-guide-taiwan-taoyuan-international-airport-tpe-187498> |
| 核對 | 2026-12-25（先前只有維基百科的二手記載，這天打開官方頁面核實） |
| 說明 | 頁面自述每天往返馬尼拉與台北兩班。同一個客服中心裡，聯絡頁和國際旅遊指南都把 Taiwan 單獨列出，和 China 分開，只有台北旅遊指南寫成 Taiwan (China)；同一頁的出境說明又寫 Chinese Taipei。既然自己前後不一致，正好請它統一成 Taiwan。 |
| 可以做 | 用「行動」頁的英文信，從官方聯絡頁的客服聊天或意見表單送出，也可以打它的台灣專線 02-2656-3576（平日 8:00 到 17:00）。再附截圖通報外交部。 |
| 不要做 | 不要寄給菲律賓政府，這是民間公司的頁面。也不要說成它全站都這樣寫，聯絡頁就只寫 Taiwan。 |
| 存證截圖 | [2026-12-25 台北旅遊指南的簡介與機場說明：Taiwan (China)'s largest and busiest airport](https://pilotroger.com/taiwan-name-watch/evidence/cebu-pacific-1-2026-12-25.png)<br>[2026-12-25 同一頁的入境須知：連入國登記表也寫成 Taiwan (China) Arrival Card](https://pilotroger.com/taiwan-name-watch/evidence/cebu-pacific-2-2026-12-25.png) |

### TW-09 南非旅客申報系統

| 項目 | 內容 |
|------|------|
| 使用名稱 | `Taiwan, China` |
| 出版者 | 南非國稅局 SARS（南非政府） |
| 類型 | 政府系統 |
| 看到的位置 | 線上旅客申報表單的國籍欄（Country of Origin / Nationality）與證件國別欄（Travel Document Country）。兩個選單都沒有單獨的 Taiwan。 |
| 頁面 | <https://tools.sars.gov.za/sarsonlinequery/traveller> |
| 核對 | 2026-12-25（只展開選單查看，沒有送出資料） |
| 說明 | 南非從 2026 年 7 月 1 日起，規定旅客入出境前要先線上申報，台灣旅客填表時就會碰到這個選單。中央社 2026 年 12 月 8 日報導，外交部已向南非表達抗議；12 月 25 日打開表單，寫法仍然沒改。這是外國政府的官方系統，不是民間網站。 |
| 可以做 | 寄英文信給申報系統的官方窗口 travellerescalations@sars.gov.za，再附截圖告訴外交部目前還沒改。 |
| 不要做 | 不要因為選單寫法就漏填申報，那是入境規定。也不要說成南非人的態度，這裡記的只是系統選單。 |
| 存證截圖 | [2026-12-25 南非旅客申報系統國籍選單：Syrian Arab Republic 與 Tajikistan 之間列的是 Taiwan, China](https://pilotroger.com/taiwan-name-watch/evidence/south-africa-sars-2026-12-25.png) |

## B. 待複查

### TW-04 外國航空公司訂票頁

| 項目 | 內容 |
|------|------|
| 使用名稱 | `Taiwan, China 或 Taiwan, Province of China` |
| 出版者 | 多家航空公司；壓力來自中國民航局 |
| 類型 | 航空 |
| 看到的位置 | 2018 年訂票網站的國家欄。美國三大航空公司後來多半改成只標城市。 |
| 頁面 | <https://www.taipeitimes.com/News/front/archives/2020/05/11/2003736184> |
| 核對 | 2020 年外交部回覆；除宿霧太平洋（TW-05）外，2026 年未逐家複查 |
| 說明 | 2018 年 4 月，中國民航局要求外航把台灣標成中國的一部分。2020 年 5 月，外交部答覆立委：22 家已改正，仍有 39 家使用類似用語，但未公開名單，以免這些公司再受壓。 |
| 可以做 | 自己打開要查的航空公司訂票頁，看到原文才寄信、才公開。每家各算一筆。 |
| 不要做 | 不要把 2018 年的名單當成 2026 年的名單。 |

### TW-08 Amazon Developer 註冊頁

| 項目 | 內容 |
|------|------|
| 使用名稱 | `Taiwan, Province of China` |
| 出版者 | Amazon.com（美國） |
| 類型 | 網站 |
| 看到的位置 | Amazon 開發者帳號（含 Ring 開發者主控台）註冊表單的國家（Country）下拉選單。需登入 Amazon 帳號後才看得到。 |
| 頁面 | <https://developer.amazon.com/settings/console/registration> |
| 核對 | 2026-12-06 站長登入後目視回報，存證截圖待補 |
| 說明 | 站長於 2026-12-06 註冊 Ring 開發者帳號時，在國家下拉選單看到台灣被列為 Taiwan, Province of China。寫法與 TW-01（ISO 3166）相同，研判是直接套用 ISO 國名清單。頁面需登入、外人無法直接點開核對，補上當日截圖前先列待複查。 |
| 可以做 | 已有 Amazon 帳號者，登入後打開註冊頁、展開國家選單，看到原文就截圖，再用「行動」頁的 Amazon 信件範本，從開發者後台的 Contact Us 開案件反映。 |
| 不要做 | 不要寄給美國政府，這是民間企業的表單用字。也不要說成 Amazon 購物網站全站都這樣寫。 |

### TW-10 美國海關規費系統 DTOPS

| 項目 | 內容 |
|------|------|
| 使用名稱 | `TAIWAN (PROVINCE OF CHINA)` |
| 出版者 | 美國海關及邊境保護局 CBP |
| 類型 | 政府系統 |
| 看到的位置 | 繳交私人飛機年度規費後，收據上郵寄地址的國家欄。要註冊並付費後才看得到。 |
| 頁面 | <https://dtops.cbp.dhs.gov/> |
| 核對 | 站長繳費收據所見，遮蔽個資的截圖待補；外交部 2026-07-23 函復已錄案 |
| 說明 | 站長繳交私人飛機規費時，收據把台灣地址印成 TAIWAN (PROVINCE OF CHINA)，隨後通報外交部。外交部 2026 年 7 月 23 日以北美政字第 1150803522 號函回覆，已請駐外館處向美方反映。寫法與 TW-01（ISO 3166）相同，研判是直接套用 ISO 國名清單。 |
| 可以做 | 最近用過這個系統的人，可以看看自己的收據；仍是這個寫法的話，遮住個資後截圖回報。 |
| 不要做 | 不要說成美國政府的立場，美國國務院與移民局的官方用法都是 Taiwan。也不要公開收據上的個人資料。 |

## C. 已結案

### TW-06 世界衛生組織內部備忘錄

| 項目 | 內容 |
|------|------|
| 使用名稱 | `Taiwan Province of China` |
| 出版者 | WHO 秘書處 |
| 類型 | 事件 |
| 看到的位置 | 2010 年 9 月 14 日內部備忘錄，2011 年 5 月見報。 |
| 頁面 | <https://www.taipeitimes.com/News/front/archives/2011/05/10/2003502850/1> |
| 核對 | 歷史文件，不是 2026 年網頁 |
| 說明 | 備忘錄要求各單位使用「Taiwan Province of China」，並稱這是與北京安排下的用語。台灣 2009 至 2016 年曾以 Chinese Taipei 獲邀列席世衛大會，2017 年起邀請中斷。Chinese Taipei 與 Taiwan, China 不是同一件事。 |
| 可以做 | 當作背景，說明聯合國系統內部用語從哪裡來。若要反映現行文件，先找到今年的原文。 |
| 不要做 | 不要寫成 WHO 網站今天仍在首頁這樣標。 |

### TW-07 約翰斯霍普金斯疫情儀表板

| 項目 | 內容 |
|------|------|
| 使用名稱 | `Taipei and environs, China` |
| 出版者 | Johns Hopkins CSSE（美國） |
| 類型 | 事件 |
| 看到的位置 | 2020 年 3 月 COVID-19 儀表板，短暫使用後改正。 |
| 頁面 | <https://www.reuters.com/article/world/top-us-college-backs-down-on-taiwan-naming-on-virus-map-after-protest-idUSKBN20Z04J/> |
| 核對 | 已結案（已改回 Taiwan） |
| 說明 | 儀表板一度把台灣放在類似「Taipei and environs, China」的欄位。外交部抗議後，校方改回 Taiwan，並表示依美國國務院用法。這是已改正的美國案例，不是現行頁面。 |
| 可以做 | 用來說明：被指出來之後，民間機構可以改。 |
| 不要做 | 不要列進「美國現在仍這樣稱呼」的清單。 |

## D. 先留在清冊外，找到原文再列

- **越南部分用語**：二手資料提到部分越南文件或媒體使用「Đài Loan (Trung Quốc)」，還沒有核到具體網址。
- **市場報告標題**：搜尋結果出現 Euromonitor 一份 2026 年報告標題使用 `Airlines in Taiwan, China`。那是付費報告目錄頁，沒看到內文前不要寫成已確認。

## E. 美國部分（詳見 README）

- 美國政府與主流大學的公開網站，沒有找到以自己的語氣把台灣稱為 `Taiwan, China` 的頁面。
- 例外是一個要註冊付費的海關規費系統（TW-10），站長的收據印成 `TAIWAN (PROVINCE OF CHINA)`，外交部已錄案，列在待複查。
- 美國沒有一部法律禁止民間網站這樣稱呼。第一修正案保護言論，限制只可能適用於聯邦機關的官方用語。

## F. 不要放進這份清冊

| 項目 | 原因 |
|------|------|
| 中國官方媒體的「中國台灣」 | 對方政治立場，不是第三方誤標 |
| Chinese Taipei | 奧運、APEC、WTO 等場合的妥協名稱，問題不同 |
| 只在搜尋摘要出現、沒打開原頁的網站 | 容易是轉述中國立場，不是該網站自己的標註 |
