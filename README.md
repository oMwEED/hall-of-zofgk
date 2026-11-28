# ZOFGK — LEGACY OF FIVE

非官方、非商業的 T1 ZOFGK 歷史互動敘事網站，故事涵蓋 2020～2024 年。

## 本機開啟

直接以現代瀏覽器開啟根目錄的 `index.html`，不需安裝套件、啟動伺服器或編譯。網站交付檔案只有 `index.html`，CSS、JavaScript、SVG 與故事資料均內嵌其中；README 與規格書是開發文件，不是執行依賴。

核心功能可在沒有網路的情況使用；頁尾及故事中的查核來源連結需要網路。使用原生 `<dialog>` 與 IntersectionObserver，建議使用目前版本的 Chrome、Edge、Firefox 或 Safari。

## 已有功能

- 黑金與金屬質感首頁、章節導覽、五位選手介紹。
- 六個章節、14 個事件、上一件／下一件、已讀狀態與重設閱讀進度。
- 五場經典賽事，開啟對應事件故事。
- 五題四選一 Quiz，每題 20 分、答案鎖定、解釋、重新挑戰與最高分。
- 原生對話框、關閉後焦點返回、減少動態效果及高對比模式樣式。

閱讀狀態與最高分分別使用 `zofgk_legacy_v1_read_events`、`zofgk_legacy_v1_best_quiz_score`。重設閱讀進度只清除第一個鍵，不會刪除最高分或其他資料。瀏覽器封鎖儲存或容量不足時，仍可操作，但可能無法保存紀錄。`file://` 的儲存行為由瀏覽器決定；本機與 GitHub Pages 的紀錄也不會自動互通。

## Phase 5 交付紀錄（2026-10-20）

本階段修改 `index.html` 與本文件。補強長標題換行、標題欄位收縮、頁尾來源連結至少 44px 點擊高度、觸控及減少動態模式下的位移效果，以及高對比模式的年份顯示。保留規格書與既有技能檔案。

| 檢查 | 結果與範圍 |
| --- | --- |
| 選手介紹 | 通過模擬 DOM 測試：五人資料、切換、關閉控制、焦點返回及背景點擊防護。 |
| 時間軸 | 通過模擬 DOM 測試：14 個事件、六章、字數、切換邊界、已讀去重、重載、範圍限定重設、損壞及不可用儲存、年份觀察器與降級路徑。 |
| 賽事與 Quiz | 通過模擬 DOM 測試：五場比分、故事對應、全部 32 種對錯組合、不可重複計分、重玩、最高分與儲存失敗處理。 |
| 文件與依賴 | 通過靜態檢查：75 個靜態 ID 唯一、錨點與靜態 ARIA 引用有效、SVG XML、單一內嵌樣式及程式、無外部執行資源或網路 API 呼叫、無假 `#` 連結。 |
| 文字色彩 | 16 組純色文字／背景 token 對比最低 4.89:1；未量測漸層與實際畫面像素，不能視為完整無障礙認證。 |
| 來源連結 | 已確認頁尾 Riot Games 奪冠公告，並完成下節所列逐項史實查核；事件與選手代表時刻均附查核來源。未確認的新來源仍須留空並隱藏連結。 |
| 真實瀏覽器與部署 | 尚待人工驗收；本次未發布或變更 GitHub Pages 設定。 |

上述 JavaScript 測試使用 Node VM 與模擬 DOM，不是端對端瀏覽器測試。測試程式放在專案外，網站本身不依賴 Node。

本次自動化工具的安全政策拒絕存取本機 `file://` 頁面，因此未透過替代方式繞過限制，也未宣稱完成原生對話框、實際排版、Console 或斷網執行的驗收。

## 史實查核（2026-10-20）

範圍：網站既有的 2020～2024 故事、14 個事件、五名選手的位置與代表時刻、五場經典賽事及五題 Quiz。以下是來源閱讀與比對結果，與模擬 DOM 的程式測試分開記錄。

優先採用 Riot／LoL Esports 官方資料，再以 Inven Global 的同期採訪、賽事報導及 ONE Esports 的名單、戰報交叉補足。情緒描述、位置特色與紀念性短句是本站敘事，不當作選手引言、心理狀態或統計結論。

| 網站事件 | 核對結果及必要釐清 | 查核依據 |
| --- | --- | --- |
| 2020 無緣世界賽 | 正確。T1 在區域資格賽最後一輪以 0:3 負 Gen.G，未取得該年資格。 | [Inven｜2020 區域資格賽報導](https://www.invenglobal.com/articles/12196/lck-today-geng-defeats-t1-3-0-in-the-last-round-of-the-lck-regional-qualifiers-and-heads-to-worlds-as-lcks-3rd-seed) |
| 2020 年底～2021 陣容擴充 | 時序已釐清：年底提拔 Zeus、Oner 並引進 Keria；十人輪換是 2021 賽季背景。未把 2020 全年稱作大輪換。 | [Inven｜2020 年底 Bengi 訪談](https://www.invenglobal.com/articles/12904/interview-t1-bengi-being-a-pro-player-is-all-about-the-competition-so-they-need-to-fiend-for-that-success)、[2020 年底 Keria 加盟報導](https://www.invenglobal.com/articles/12748/official-t1-acquires-keria)、[Daeny 談十人名單](https://www.invenglobal.com/articles/13382/t1-daeny-losses-definitely-hurt-but-growth-comes-from-our-failures) |
| 2021 核心形成 | 補充 Canna 是該屆世界賽上路、Zeus 不在該屆名單；當年不能直接等同 ZOFGK 固定五人。下路當季仍有 Teddy／Gumayusi 輪替。 | [Inven｜2021 世界賽前名單分析](https://www.invenglobal.com/articles/15216/t1-returns-to-worlds-after-2-years-but-are-they-ready-though) |
| 2022 五人先發 | 五人及位置正確。補充公布的六人名單另有輔助 Asper；五人先發不等於完整登錄名單。 | [Inven｜2022 賽季名單](https://www.invenglobal.com/articles/15864/official-t1s-2022-lck-roster-revealed-zeus-oner-faker-gumayusi-keria-asper)、[ONE Esports｜五人位置及前季回顧](https://www.oneesports.gg/league-of-legends/lck-spring-2023-rosters/) |
| 2022 春季 18–0 與奪冠 | 正確。18–0 指例行賽系列賽戰績，不是每一小局全勝；冠軍另經季後賽取得。 | [LoL Esports｜2022 回顧中的 18–0](https://lolesports.com/en-US/news/making-of-a-god-behind-the-scenes-of-deft-s-worlds-2022)、[ONE Esports｜春冠回顧](https://www.oneesports.gg/league-of-legends/lck-spring-2023-rosters/) |
| 2022 MSI 決賽 | 正確。補明對手 RNG、T1 視角比分 2:3。 | [ONE Esports｜2022 賽季成績回顧](https://www.oneesports.gg/league-of-legends/lck-spring-2023-rosters/) |
| 2022 世界賽決賽 | 正確。T1 2:3 DRX。官方回顧記載雙方戰成 2:2 後由 DRX 拿下最後一局。 | [LoL Esports｜Deft 與 DRX 的 2022 世界賽](https://lolesports.com/en-US/news/making-of-a-god-behind-the-scenes-of-deft-s-worlds-2022) |
| 2023 Faker 傷缺及回歸 | 正確。報導記載 7 月 5 日休賽公告、8 月 2 日復出；文案不推測未確認的疾病診斷。 | [ONE Esports｜復出報導與 T1 公告轉載](https://www.oneesports.gg/league-of-legends/t1-faker-lck-summer-return/) |
| 2023 八強 LNG | 正確。T1 3:0 LNG；與之後 JDG、WBG 構成淘汰賽路線，不是整屆比賽只遇過這三隊。 | [ONE Esports｜2023 世界賽路線與 2024 名單](https://www.oneesports.gg/league-of-legends/t1-roster-2024-season/) |
| 2023 四強 JDG | 比分 3:1 正確。修正文案的局數混淆：Faker 阿祈爾推回 Ruler 在第三局；第四局另敘 Zeus 犽凝的發揮與系列賽收束。 | [ONE Esports｜JDG 系列賽逐局戰報](https://www.oneesports.gg/league-of-legends/t1-worlds-2023-semifinals-yone/) |
| 2023 決賽 WBG | 正確。T1 3:0 WBG。五人是首度共同奪得世界冠軍，不是所有選手的生涯第一冠，也不是五人第一次拿任何賽事冠軍。 | [ONE Esports｜決賽比分及陣容回顧](https://www.oneesports.gg/league-of-legends/t1-roster-2024-season/)、[Riot｜2023 奪冠公告](https://www.leagueoflegends.com/ko-kr/news/announcements/2023-worlds-champion-t1/) |
| 2024 四強 Gen.G | 正確。T1 3:1 Gen.G，取得決賽資格。 | [ONE Esports｜2024 淘汰賽結果](https://www.oneesports.gg/league-of-legends/worlds-2024-knockout-stage/) |
| 2024 決賽 BLG | 正確。T1 3:2 BLG，接續 2023 奪冠；第四局 Faker 使用賽勒斯、第五局使用加里歐，符合文案的關鍵局敘述。 | [ONE Esports｜2024 決賽逐局戰報](https://www.oneesports.gg/league-of-legends/t1-worlds-2024-champion/)、[Riot｜2024 奪冠公告](https://www.leagueoflegends.com/ko-kr/news/notices/2024-worlds-winner/) |
| 2024 Zeus 離隊 | 正確。2024 年 11 月 19 日的公告與同期報導確認離隊；未加入合約金額、談判責任或個人動機等爭議說法。 | [ONE Esports｜離隊報導](https://www.oneesports.gg/league-of-legends/zeus-departs-t1-lol-roster/)、[RTP Arena｜引用 T1 原公告的報導](https://arena.rtp.pt/zeus-deixa-t1/) |

選手位置已依上述名單核對：Zeus 上路、Oner 打野、Faker 中路、Gumayusi 下路射手、Keria 輔助。五人介紹中的代表時刻分別對應 2023 決賽、2023 四強、2024 決賽、2022／2023 決賽與 2024 四強；每個選手詳情均已補上相應來源。

五場經典賽事沿用上述事件資料，比分均無須更改。Quiz 正確答案依序為 **Oner、18–0、DRX、3:0、T1 3:2 BLG**，均與來源一致。

### 修正及驗證

- 修改 `index.html`：釐清 JDG 的局數、2021／2022 名單差別，補全 14 個事件與五個代表時刻的來源，補明 MSI 與 LNG 比分，並把一般來源按鈕從「官方資料（韓文）」更正為「查核來源」。保留原有事件 ID，既有已讀紀錄仍可對應。
- 修改本 README：保存每項事實、判定與可點擊來源。規格書保持原樣；史實修訂依據本次查得的資料，不把規格書本身當成證據。
- 來源閱讀比對完成後，另跑史實修訂的回歸檢查：第三／第四局與名單區分、19 個內容來源、來源顯示與空來源隱藏、Quiz 答案。原有選手、時間軸、賽事及 Quiz 互動測試亦通過；測試不會自行證明史實真偽。

### 查核限制

T1 的傷缺復出及 Zeus 離隊舊公告在 X／Twitter 直接擷取時回傳 403，因此採用可讀取且引用該公告的同期報導，沒有宣稱直接讀取成功。部分舊 LoL Esports 頁面只剩導覽外殼，未採其空白內文作為比分證據。

本次依可讀官方文章、同期採訪與文字戰報核實可驗證敘述，未逐幀重看全部比賽；不保證來源永久可用，也不將敘事旁白視為官方說法。真實瀏覽器排版、原生鍵盤對話框與發布驗收仍維持前述待確認狀態。

## 瀏覽器人工驗收

1. 開啟 `index.html`，確認首頁標題與金屬字樣。點擊 EXPLORE THE LEGACY、四個主導覽與年份錨點，確認內容與焦點不被固定導覽遮住。
2. 逐一開啟五位選手，以關閉鈕、Esc 及背景點擊關閉；以 Tab／Shift+Tab 確認焦點留在對話框內，關閉後回到原本卡片。
3. 開啟事件，前後切換至頭尾，確認不能超出範圍；重複閱讀不增加數量。重新整理後確認已讀保留，再重設閱讀進度，確認最高分仍在。
4. 點開五場賽事，核對 2022 DRX 2:3、2023 JDG 3:1、2023 WBG 3:0、2024 Gen.G 3:1、2024 BLG 3:2（比分皆為 T1 視角）。
5. 完成 Quiz，確認答題後選項鎖定且顯示答案與解釋；全對 100 分、全錯 0 分，RETRY 清空本局分數並保留最高分。
6. 在開發者工具切換 375px 寬及桌面寬度，逐段捲動並開啟對話框、Quiz，確認沒有整頁橫向捲軸、文字裁切或按鈕遮擋。另檢查手機橫向與文字放大。
7. 啟用系統「減少動態效果」及高對比模式，檢查年份、標題、焦點與按鈕仍清楚可用。
8. 關閉網路後重新開啟檔案，測試選手、時間軸、賽事與 Quiz；確認核心功能不需網路。開啟 Console 完整操作一輪，確認沒有未處理錯誤。

## GitHub Pages 部署步驟

目前本機 Git 遠端指向 [hall-of-zofgk](https://github.com/oMwEED/hall-of-zofgk)。依使用者選擇，本階段只提供部署說明，不推送、不啟用發布。

1. 完成人工驗收後，將本機最新版 `index.html` 上傳至儲存庫 `main` 分支根目錄並提交。只需這個網站檔案；不需上傳技能目錄或安裝建置工具。
2. 在儲存庫開啟 **Settings → Pages → Build and deployment**。
3. Source 選 **Deploy from a branch**，分支選 **main**，資料夾選 **/(root)**，按 **Save**。此方式依據 [GitHub 官方發布來源說明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。
4. 等待 Pages 部署工作成功，從 Pages 設定中的 **Visit site** 開啟實際網址。依目前儲存庫名稱推算，預期網址為 `https://omweed.github.io/hall-of-zofgk/`；本次未驗證該網址是否已發布。
5. 在發布網址重做上述人工驗收，尤其是重新整理、閱讀紀錄、Quiz 及手機排版。若出現 404，先核對分支、根目錄的 `index.html` 名稱與 Actions 的 Pages 部署結果。

更新時重新提交 `index.html` 至發布分支即可。若新版有問題，將該檔案還原到已驗收的上一版本並提交，等待 Pages 重新部署後再驗證；不需要清除瀏覽器紀錄。
