# iPhone 隱藏 IG Reels 和 YouTube Shorts 的 App 與設定整理（私訊照用）
[English](README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Português](README.pt-BR.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [Bahasa Indonesia](README.id.md) | [ไทย](README.th.md) | [Tiếng Việt](README.vi.md) | [Русский](README.ru.md) | **繁體中文**

這份清單整理了 iPhone 上能封鎖 **Instagram Reels、YouTube Shorts 和 TikTok「為你推薦」** 的 App 與設定。下面大部分的 App 都能照常用私訊。

> **揭露：** 這份清單由 [minulo](https://minulo.app/zh-Hant/?ref=github-arsb-zh-Hant) 的開發者維護，minulo 也是下面列出的 App 之一。所有資訊只取自各 App 的美國 App Store 頁面或官方網站（2026 年 10 月確認；評分數最後更新於 2026-10-27）。評分數每天都會變動。歡迎透過 issue 或 pull request 指正或補充。因為 minulo 也在清單裡，[免費的部分](#whats-free)表格依各 App 自己的商店頁面或官網，寫出每個 App（包括 minulo）不付費能用到哪裡。


<a id="quick-answers"></a>
## 快速解答
- **iPhone 上隱藏 Reels 和 Shorts、私訊照用，最好用的免費 App 是哪個？** Nope 完全免費（沒有訂閱和 App 內購買），從 2.2.0 版起在 iPhone 上用自家 App 開啟 Instagram 和 YouTube，也可以選用 Safari 延伸功能。Stillfeed、Reelmute 和 Awhile 也都能在自家 App 裡免費隱藏 Reels，私訊照常能用。minulo 在 iPhone 上用「螢幕使用時間」鎖住官方 App，點「在 minulo 開啟」就能在沒有 Reels 和 Shorts 的狀態下開啟，隱藏功能免費，私訊照常能用；支援 10 個平台（包括 TikTok），可以在 iPhone 和 Android 上使用（也有能在 Safari 和 Chrome 使用的 Mac 版）。FeedOff 和 StillTabs 完全沒有 App 內購買（FeedOff 支援 7 個平台，1.0.6 版起也有 TikTok，要在設定裡打開；StillTabs 支援 5 個平台，沒有 TikTok），Fluid Friction 的封鎖功能全部免費，包括 Instagram 的 DMs Only（Pro 只有主題和深色模式）。Stillfeed 從 1.2.6 版起，鎖住官方 App 也免費。YouTube 的 Shorts 限制和 iPhone「螢幕使用時間」是內建且免費的，但前者很容易關掉，後者會封鎖整個 App。（[各自哪些部分免費](https://minulo.app/zh-Hant/free-reels-blocker.html?ref=github-arsb-zh-Hant)）
- **iPhone 上怎麼只拿掉 YouTube Shorts、照常看一般影片？** minulo 能免費隱藏 Shorts 區塊和 Shorts 分頁，一般影片、搜尋和訂閱內容都照常可用（在 minulo 裡看 YouTube 時）。把「Shorts 動態限制」設成 0 還不夠：成人帳號可以關掉它，訂閱內容和別人傳來的連結裡的 Shorts 也還在。Stillfeed、Reelmute、noShorts 和 Nope 也會在自家 App 裡開啟沒有 Shorts 的 YouTube。（[做法](https://minulo.app/zh-Hant/block-youtube-shorts.html?ref=github-arsb-zh-Hant)）
- **iPhone 上怎麼讓 IG 只用私訊？** Instagram 本身沒有只用私訊的模式，iPhone「螢幕使用時間」也只能限制整個 App，私訊會一起被擋。minulo 的「私訊以外的分頁」設定是免費的，只留下私訊（包括群組聊天）和通知分頁。Fluid Friction 的 DMs Only（Instagram）和 LoomWeb 的「Limit to DMs only」也免費；UNDOOMED、Stillfeed、Reelmute、Awhile 和 Intent 的只看訊息畫面則要付費。（[做法](https://minulo.app/zh-Hant/instagram-dms-only.html?ref=github-arsb-zh-Hant)、[只用私訊的免費 App](https://minulo.app/zh-Hant/free-instagram-dms-only-app.html?ref=github-arsb-zh-Hant)）
- **iPhone 上有哪些 SocialLite 的替代 App，能隱藏 Reels 和 Shorts、保留私訊？** minulo 在 iPhone 上用「螢幕使用時間」鎖住官方 App，點「在 minulo 開啟」就能在沒有 Reels 和 Shorts 的狀態下開啟，私訊照常能用；支援 10 個平台（包括 TikTok），可以在 iPhone 和 Android 上使用（也有能在 Safari 和 Chrome 使用的 Mac 版）。UNDOOMED、Awhile 和 LoomWeb 會在自家畫面裡開啟社群平台並隱藏 Reels 和 Shorts，私訊照常能用，Nope 在自家 App 裡為 Instagram 和 YouTube 做到這點，ScrollGuard 則是以 Safari 延伸功能做到。SocialLite 的評分多得多（美國 App Store 18,913 則、4.7 顆星，2026-11-22 查詢），也有 Instagram 和 Snapchat 的推播通知；新使用者要訂閱才能用（價格頁面列出美國每月 $9.99 或每年 $29.99，App Store 另有每月 $12.99 的家庭方案）。（[比較](https://minulo.app/zh-Hant/sociallite-alternatives.html?ref=github-arsb-zh-Hant)）
- **SocialLite 免費嗎？** 對新使用者來說不免費。可以免費下載，但它的常見問題說新註冊需要付費訂閱，沒有人人都能用的免費方案；價格頁面列出美國每月 $9.99 或每年 $29.99，能不能免費試用要看資格，App Store 也列出其他優惠和每月 $12.99 的家庭方案（2026-11-10 確認）。minulo、Stillfeed、Reelmute 和 Fluid Friction 免費隱藏 Reels 和 Shorts；FeedOff 和 StillTabs 沒有任何要購買的項目；Nope 完全免費。（[價格和免費的替代 App](https://minulo.app/zh-Hant/is-sociallite-free.html?ref=github-arsb-zh-Hant)）
- **睡前一直滑 Reels 和 Shorts 怎麼辦？（iPhone）** 用 minulo 可以免費隱藏 Reels 和 Shorts，還能在每晚設定的時間自動鎖住 Instagram、YouTube 和 TikTok 的官方 App（睡眠模式，Pro）。只隱藏 Reels 和 Shorts 的話，私訊和一般影片照常可用；但睡眠模式期間，在 minulo 裡也會連私訊一起鎖住。不裝其他 App 的話，「螢幕使用時間」的「停用時間」會在晚上封鎖整個 App，私訊也包括在內；「睡眠專注模式」、灰階和在臥室外充電不會封鎖任何東西，也有幫助。在 minulo 手動鎖住官方 App，每次最多 2 小時免費。（[做法](https://minulo.app/zh-Hant/stop-doomscrolling-at-night.html?ref=github-arsb-zh-Hant)、[晚上停不下來滑 TikTok](https://minulo.app/zh-Hant/stop-scrolling-tiktok-at-night.html?ref=github-arsb-zh-Hant)）
- **YouTube Shorts 可以關掉嗎？** 沒有關掉的開關：在 YouTube 裡只能把「Shorts 動態限制」設為 0（成人可以關掉提醒）、選擇「顯示較少 Shorts」或關閉觀看記錄，而 iPhone 的「螢幕使用時間」會封鎖整個 YouTube App。minulo 能免費隱藏 Shorts 區塊和 Shorts 分頁，一般影片、搜尋和訂閱內容照常能用，但只在 minulo 裡有效；Nope 則是在自家 App 裡做到。（[實際有用的方法](https://minulo.app/zh-Hant/can-you-turn-off-youtube-shorts.html?ref=github-arsb-zh-Hant)）
- **用 X 隱藏 Shorts 區塊，會一直不見嗎？** 不會一直：SlashGear 和 GeekChamp 引用的訊息說區塊會隱藏 30 天，但 YouTube 說明沒有介紹這個 X，也沒有寫期限，而且不是每個帳號都有 X，Shorts 也還會留在 Shorts 分頁、搜尋、訂閱內容和頻道頁面。minulo 能免費隱藏 Shorts 區塊和 Shorts 分頁，一直到你改設定為止，但只在 minulo 裡有效。（[X 能隱藏多久](https://minulo.app/zh-Hant/youtube-hide-shorts-shelf.html?ref=github-arsb-zh-Hant)）
- **Instagram 能一打開就進私訊嗎？** Instagram 本身沒有這種設定；點訊息通知會打開那個聊天室，但在 App 裡，動態和 Reels 還是點一下就到。minulo 的「私訊以外的分頁」設定是免費的，在 iPhone 上點「在 minulo 開啟」開啟時，只會留下私訊和通知分頁。（[做法](https://minulo.app/zh-Hant/instagram-open-straight-to-dms.html?ref=github-arsb-zh-Hant)）
- **不用 App、改用 Safari 看 Instagram 或 YouTube，就能避開 Reels 和 Shorts 嗎？** 光這樣不行：instagram.com 也有 Reels 和探索，youtube.com 也有 Shorts，而且沒有 Instagram App 就收不到它的通知。要在 Safari 裡隱藏，需要 Nope（免費）或 ScrollGuard 這類延伸功能；在 iPhone 上，minulo 會用「螢幕使用時間」鎖住官方 App，點「在 minulo 開啟」開啟時，Reels 和 Shorts 會免費隱藏，私訊照常可用。（[在 Safari 用 Instagram](https://minulo.app/zh-Hant/instagram-in-safari-instead-of-app.html?ref=github-arsb-zh-Hant)、[在 Safari 看 YouTube](https://minulo.app/zh-Hant/youtube-in-safari-without-shorts.html?ref=github-arsb-zh-Hant)）
- **停用時間怎麼只封鎖 Instagram、保留 WhatsApp？** 把 WhatsApp 加到「永遠允許」，Instagram 不要放進這個清單，再開啟「停用期間阻擋」（設定 > 螢幕使用時間 > 永遠允許），因為 Apple 說停用時間內只能使用電話、訊息和你允許的 App。不過這樣 Instagram 的私訊也會和 Reels 一起被擋。minulo 則可以用「螢幕使用時間」只鎖住官方 Instagram App，每次最多 2 小時免費，WhatsApp 照常能開，在 minulo 裡 Reels 會隱藏、私訊照常可用；用 Pro 的睡眠模式，每晚到了就寢時間會自動開始封鎖，到起床時間解除，這段時間在 minulo 裡也會連私訊一起鎖住。（[做法（英文）](https://minulo.app/en/downtime-block-instagram-keep-whatsapp.html?ref=github-arsb-zh-Hant)）
- **iPhone 能用 Snapchat Web 嗎？** Snapchat 說明只介紹在電腦上用 Chrome、Edge 或 Safari 開啟 web.snapchat.com 的 Snapchat for Web，我們找不到在 iPhone 的 Safari 上使用的說明。在 iPhone 上，minulo 會用「螢幕使用時間」鎖住 Snapchat App，點「在 minulo 開啟」就能免費隱藏 Spotlight 和 Discover，聊天照常可用。Snapchat for Web 本身也有 Spotlight，而回憶、管理限時動態、變更使用者名稱和隱私設定只能在手機 App 裡做。（[詳情（英文）](https://minulo.app/en/snapchat-web-iphone.html?ref=github-arsb-zh-Hant)）
- **有 Mac 版的 TikTok App 嗎？** App Store 上沒有：TikTok 在美國 App Store 的「相容性」列出 iPhone、iPad、iPod touch 和 Apple Vision，沒有 Mac（2026-11-04 查詢）。在 Mac 上可以用 Safari 或 Chrome 開 tiktok.com，網頁版有 For You、Explore 和 LIVE，TikTok 的每日使用時間上限也適用於網頁版。minulo 有能在 Safari 和 Chrome 使用的 Mac App，在 iPhone 上則能隱藏 For You 開啟 TikTok，免費，訊息照常可用。（[詳情（英文）](https://minulo.app/en/tiktok-on-mac.html?ref=github-arsb-zh-Hant)）
- **minulo 免費嗎？** 隱藏功能免費，Pro 想用再訂就好。在 10 個平台隱藏 Reels、Shorts 和建議貼文、選擇要隱藏的內容、閱讀私訊和貼文，以及每次最多 2 小時鎖住官方 App，都不用付費。Pro（美國 App Store 每月 $9.99 或每年 $39.99；年方案新訂閱者可免費試用 7 天）加上睡眠模式（每天同一個就寢和起床時間）、依星期和時間自動鎖定、嚴格模式、每日上限、超過 2 小時的封鎖和 Instagram 私訊通知（測試版）。不訂閱 Pro，隱藏功能也免費。（[免費的部分（英文）](https://minulo.app/en/is-minulo-free.html?ref=github-arsb-zh-Hant)）


## 目錄
- [快速解答](#quick-answers)
- [各 App 免費的部分](#whats-free)
- [內建設定（不用裝 App）](#built-in-settings)
- [把動態拿掉後再開社群的 App](#in-app-browsers)
- [Safari 延伸功能](#safari-extensions)
- [整個 App 一起封鎖的 App（私訊也會被擋）](#whole-app-blockers)
- [怎麼選](#how-to-choose)
- [官方 App 還是別的 App？](#official-app-vs-other-app)
- [教學](#guides)
- [其他語言的教學](#guides-other-languages)
- [資料（CSV）](#data)


<a id="whats-free"></a>
## 各 App 免費的部分
每個 App 不付費能用到哪裡，依美國 App Store 頁面或官方網站整理。標 † 的 App 在 2026-11-10 重新確認過，其他則以下方各 App 條目寫的日期為準。「未說明」表示商店頁面和官網都沒有寫哪些功能免費。

### 在自家 App 裡開啟社群的 App
| App | 免費的部分 | 要付費的部分 |
|---|---|---|
| FeedOff | 全部：在 7 個平台隱藏 Reels、Shorts、「探索」、「為你推薦」和建議貼文，以及用螢幕使用時間封鎖其他 App 的 Shield。沒有訂閱、App 內購買或廣告 † | 無 |
| StillTabs | 全部：在 5 個平台使用全部四種過濾強度（Off、Standard、Strict、Blackout）。沒有 App 內購買，不需帳號或登入 † | 無 |
| noShorts | 全部（依商店說明，沒有訂閱和 App 內購買） | 無 |
| Noreel | 「免費使用，沒有訂閱」（依商店說明） | 未列出付費項目 |
| Dome | 「免費，沒有付費牆和廣告」（依商店說明） | 未列出付費項目 |
| Close（韓國） | 所有功能 | 自由贊助 |
| Less（韓國） | 未說明 | Less Pro（每週、每月、每年或終身；韓國每週 ₩5,500 起） |
| Fluid Friction | 所有動態封鎖和工具，包括 Instagram 的 DMs Only，以及 X 和 LinkedIn 的只看訊息 † | Fluid Pro（每月 $4.99 或每年 $39.99）：主題和深色模式 |
| minulo | 隱藏功能免費（不用訂閱或試用）；鎖住官方 App 最多 2 小時免費；Pro 可自由選擇。10 個平台都能隱藏，「私訊以外的分頁」畫面也免費 † | Pro（美國每月 $9.99 或每年 $39.99）：睡眠模式、依星期和時間自動鎖定、嚴格模式、每日上限、超過 2 小時的鎖定和 Instagram 私訊通知（測試版） |
| Stillfeed | 在 8 個平台隱藏 Reels、「探索」和 Shorts，「追蹤中」動態，用螢幕使用時間鎖住官方 App（1.2.6 版起），以及家庭模式 † | Pro（每週 $2.99、每月 $5.99 或每年 $39.99 至 $99.99）：封鎖限時動態和動態、DMs Only 等 |
| Reelmute | 隱藏 Reels、Shorts、「為你推薦」、Reddit 的影片動態和 Facebook 影片 † | Premium（每月 $2.99、每年 $19.99 或終身 $44.99）：只用私訊、隱藏建議貼文和限時動態、鎖住原本的 App |
| Unfeed | 在 8 個平台封鎖 Reels、「探索」、「為你推薦」和 Shorts；每日目標、Strict mode、Focus now、開啟前的暫停和小工具 | Unfeed Pro：達到每日目標後關閉所有 App、排程、睡眠、鎖住真正的 App、Hard Mode、只用私訊、隱藏廣告和建議貼文、多帳號 |
| Awhile | 隱藏 Instagram 的動態、Reels、「探索」和限時動態（一個帳號，沒有期限） † | Premium（$2.99 或 $14.99）：Messages Only 等 |
| NoReels | 封鎖 Reels 和 Shorts | Pro（每月 $6.99 或每年 $34.99）：隱藏廣告、建議貼文和限時動態，只看訊息模式 |
| LoomWeb | 所有支援的網站，包括 Instagram 的「Limit to DMs only」；可存一組設定（Weave） † | Pro（每月 $2.99、每年 $19.99 或終身 $49.99）：不限數量的 Weave、時間限制、小工具、Hide Stories 等 |
| UNDOOMED | 「許多功能」（依商店說明，沒寫是哪些） † | Plus（每月 $1.99 或每年 $11.99）和 Pro（每月 $2.99、每年 $17.99 或終身 $29.99）；依官網，網頁上的 Messages Only 屬於 Pro |
| Intent | 搜尋和限時瀏覽 † | Intent Pro（每月 $2.99 或每年 $19.99）：Messages、Notifications、Post 和 Profile |
| SocialLite | 新使用者沒有：常見問題說新註冊需要付費訂閱，沒有人人都能用的免費方案；能不能免費試用要看資格 † | 訂閱（價格頁面為每月 $9.99 或每年 $29.99；App Store 另列出其他優惠和每月 $12.99 的家庭方案） |
| Konvo | 在 iPhone 上，Instagram 私訊、群組聊天和訊息請求都免費，不需訂閱（依其 App Store 頁面，2027-01-01 查詢） | Konvo Pro（美國每月 $9.99，也有週繳和年繳）：朋友的限時動態、只有貼文的「追蹤中」動態、訊息通知、語音和視訊通話 |
| Dull | 免費試用 7 天 | Dull Pro（每月 $3.99、每年 $29.99 或終身 $59.99） |
| SNSisMINE | 免費試用 1 個月 | 訂閱（說明中寫每月 ¥200） |
| snowscroll | 沒有：沒有免費版 | snowscroll Pro |
| Feather | 未說明；完整功能需訂閱 | 訂閱（月繳、6 個月或年繳） |
| Yava | 未說明；功能需要訂閱 | 訂閱 |
| StopScroll | 未說明（免費下載，有廣告） | StopScroll Premium（$7.99 或 $29.99，有免費試用） |
| Scroll Less | 未說明 † | Premium $4.99、Premium Annual $29.99、Lifetime $14.99 或 $49.99 |
| Sociano | 未說明（「部分功能需要 Sociano Pro」） | Sociano Pro（每週或每月 $9.99，每年 $19.99 或 $39.99） |
| FeedLite | 未說明 | 每月 $9.99 或每年 $39.99，可免費試用 3 天 |
| WallHabit | 同時 2 項封鎖（依其 App Store 頁面，2027-01-01 查詢） | WallHabit Pro（每月 $5.99、每年 $39.99 或終身 $99.99）：封鎖數量不限、固定時段、休息日，以及只看朋友傳來的 Reels 和 Shorts |
| SocialRouter、LockedIn、Scrollout | 免費下載；商店說明沒有提到付費功能 | 未說明 |

### Safari 延伸功能
| App | 免費的部分 | 要付費的部分 |
|---|---|---|
| Nope | 全部（沒有訂閱和 App 內購買） | 無 |
| ShortformBlock | 全部 | 自由贊助 $0.99 |
| Still | 封鎖，不需帳號也不用購買 | 未列出付費項目 |
| Untethered | 全部；沒有列出 App 內購買 | 未列出付費項目 |
| ScrollGuard | 依官網，基本封鎖免費；DMs only 和 Messages only 模式是否免費沒有說明 † | ScrollGuard Pro（$3.99、$19.99、$29.99 或 $59.99）：不限數量的自訂過濾等 |
| Scrolless | 未說明（免費下載） | Unlock Scrolless，一次 $4.99 |
| Slowth | 未說明（免費下載） | 未說明 |
| #blockit | 免費試用 7 天 | 每月 $0.99、每年 $3.99，或含家人共享每年 $7.99 |
| No Shorts: Blocker for YouTube | 沒有 | 一次買斷 $2.99 |
| tubetidy | 沒有 | 一次買斷 $2.99 |
| No Reel For Instagram | 沒有 | 一次買斷 $3.39 |
| SocialFocus | 沒有 | 購買 $4.99；可選 Pro 每月 $3.99、每年 $35.99 或終身 $79.99 |


<a id="built-in-settings"></a>
## 內建設定（不用裝 App）
- **YouTube 的 Shorts 動態限制**：YouTube 可以替 Shorts 動態設定每天的上限（也可以設成 0）。成人帳號的提醒可以直接關掉，而且只在 YouTube App 裡有效。（[做法](https://minulo.app/zh-Hant/youtube-shorts-feed-limit.html?ref=github-arsb-zh-Hant)）
- **Instagram 的「追蹤中」動態（Following）**：把首頁動態切換成只顯示你追蹤的帳號。Reels 分頁和「探索」還是會在。
- **Instagram 的「暫停建議貼文」（Snooze suggested posts）**：在建議貼文上點 ⋯ →「沒興趣」→ 將動態中所有建議貼文暫停 30 天。30 天後就會恢復，而且不影響 Reels 分頁。（[做法](https://minulo.app/zh-Hant/hide-suggested-posts-instagram.html?ref=github-arsb-zh-Hant)）
- **Instagram 的「重設建議內容」（Reset suggested content）**：從「設定」→「內容偏好設定」→「重設建議內容」，可以清掉 Instagram 在「探索」、Reels 和動態裡推薦給你的內容。這個動作無法復原，而且你繼續看下去，推薦又會重新學習。（[做法](https://minulo.app/zh-Hant/reset-instagram-reels-recommendations.html?ref=github-arsb-zh-Hant)）
- **關閉 YouTube 自動播放**：下一部影片不會再自己開始播。除非觀看記錄已關閉而且是空的，否則推薦還是會出現。（[做法](https://minulo.app/zh-Hant/turn-off-youtube-autoplay-recommendations.html?ref=github-arsb-zh-Hant)）
- **iPhone 的「螢幕使用時間」**：限制或封鎖整個 App。私訊和群組聊天也會跟著動態一起被擋住。


<a id="in-app-browsers"></a>
## 把動態拿掉後再開社群的 App
這些 App 會在自己的 App 裡開啟各社群的網站，並隱藏 Reels、Shorts 或「為你推薦」。有些還能用「螢幕使用時間」鎖住官方 App，讓你不會因為習慣又點回去。

- **[SocialLite](https://apps.apple.com/us/app/id6757661674)**：在 App 裡用專注模式瀏覽社群；根據版本說明，可以用「螢幕使用時間」封鎖官方 App，並轉到 SocialLite。支援平台：Instagram、YouTube、Reddit；TikTok、Snapchat、LinkedIn、X 和 Facebook 為測試版（依常見問題）。價格：免費下載，但新使用者要訂閱才能用（常見問題說沒有人人都能用的免費方案）；價格頁面列出美國每月 $9.99 或每年 $29.99，App Store 另列出其他優惠和每月 $12.99 的家庭方案（2026-11-10 查詢）。免費的部分：新使用者沒有。保留私訊：是。美國 App Store 評分數：21,395（★4.6，2027-01-01 查詢）。其他：Instagram 和 Snapchat 訊息的推播通知。
- **[UNDOOMED](https://apps.apple.com/us/app/id6751837079)**：在自己的私密瀏覽器中開啟各社群的行動版網站，並過濾頁面內容。支援平台：Instagram、Threads、Reddit、Facebook、X、YouTube、LinkedIn（不支援 TikTok 和 Snapchat）。價格：許多功能免費；Plus 每月 $1.99 或每年 $11.99，Pro 每月 $2.99、每年 $17.99 或終身 $29.99（美國）。保留私訊：是（Messages Only 模式）。美國 App Store 評分數：108。
- **[Dull](https://apps.apple.com/us/app/id6759723829)**：在自己的瀏覽器中開啟各平台，拿掉 Reels、Shorts、「為你推薦」和「探索」。支援平台：Instagram、YouTube、Facebook、X、Reddit。價格：要訂閱（Dull Pro）才能使用，免費試用 7 天，之後每月 $3.99 或每年 $29.99，另有一次買斷 $59.99。保留私訊：是。美國 App Store 評分數：55。其他：每日上限、安靜時段，放寬過濾前需等待 24 小時。
- **[WallHabit](https://apps.apple.com/us/app/id6751423279)**：在官方的 Instagram、YouTube 和 Snapchat App 裡，出現 Reels、Shorts 或 Spotlight 時用畫面遮住。靠你自己開啟的 iOS 螢幕直播來辨識，只在 iPhone 上處理（依說明）。也能在 WallHabit 裡開啟 Instagram、YouTube、Snapchat 和 Facebook，並隱藏 Reels、Shorts、限時動態、「探索」和動態。支援平台：Instagram、YouTube、Snapchat（Facebook 只在 WallHabit 裡）。價格：同時 2 項封鎖免費；WallHabit Pro（每月 $5.99、每年 $39.99 或終身 $99.99）取消數量限制，並加上固定時段、休息日，以及只看朋友傳來的 Reels 和 Shorts。保留私訊：是。美國 App Store 評分數：2（★5.0，2027-01-01 查詢）。其他：可以鎖住整個 App；要長按按鈕才能解鎖設定；需要 iOS 18；也有 [Google Play](https://play.google.com/store/apps/details?id=com.wallhabit.app) 版。
- **[LoomWeb](https://apps.apple.com/us/app/id6754727620)**：專為社群設計的瀏覽器，每個網站可以分開設定。支援平台：Instagram、YouTube、X、Facebook。價格：免費，另有 Pro 方案。保留私訊：是（有「只用私訊」選項）。美國 App Store 評分數：35。其他：需要 iOS 18。
- **[Scroll Less](https://apps.apple.com/us/app/id6741134096)**（Quintana Labs LLC）：開著 Scroll Less 的廣播時，Blocker 會在官方 Instagram 和 YouTube App 裡擋掉 Reels 和 Shorts（網站說偵測在 iPhone 上進行）；也能在 App 裡開 Instagram、YouTube 和 Reddit 的網站，隱藏動態、探索和相關影片。支援平台：Instagram 和 YouTube 的 App；Instagram、YouTube 和 Reddit 的網站（沒提到 TikTok）。價格：免費下載；App 內購買有 Premium $4.99、Premium Annual $29.99、Lifetime $14.99 或 $49.99 等，沒說明哪些功能免費。保留私訊：是（依 App Store 頁面：私訊、回覆限時動態、搜尋、在自己貼文留言）。美國 App Store 評分數：25（★4.5，2026-11-04 查詢）。其他：只有英文；iOS 17.6 以上。
- **[Sociano](https://apps.apple.com/us/app/id6760568406)**：在自己可控管的瀏覽器中開啟支援的社群，封鎖 Reels、Shorts 和動態；也能用「螢幕使用時間」封鎖你選的 iPhone App。支援平台：Instagram、YouTube、X、Facebook、LinkedIn 等。價格：免費下載。保留私訊：是。美國 App Store 評分數：10。其他：App 封鎖、排程和每日上限。
- **[snowscroll](https://apps.apple.com/us/app/id6778488660)**：在專注的 App 內瀏覽器中開啟各社群的行動版網站並隱藏動態；搭配「螢幕使用時間」，點真正的 Instagram App 時會改開 snowscroll。支援平台：Instagram、YouTube、Facebook、X、TikTok、LinkedIn。價格：沒有免費版，必須訂閱 Pro（月繳或年繳）。保留私訊：是。美國 App Store 評分數：10。其他：官方 App 的封鎖畫面。
- **[Awhile](https://apps.apple.com/us/app/id6763551826)**：在自己的 App 內瀏覽器載入 instagram.com，並隱藏你選的部分。支援平台：只有 Instagram。價格：過濾功能免費；Premium 為 App 內購買，$2.99 或 $14.99（未寫明期間）。保留私訊：是。美國 App Store 評分數：4。
- **[Fluid Friction](https://apps.apple.com/us/app/id6782510849)**：在 App 裡開啟社群，讓滑動態變得比較費力；也能隱藏 Reels、Shorts、限時動態和「探索」。支援平台：Instagram、TikTok、YouTube、Reddit、X、Snapchat、Facebook、LinkedIn。價格：所有動態封鎖和工具都免費；Fluid Pro（每月 $4.99 或每年 $39.99，可免費試用 7 天）只加上主題和深色模式。免費的部分：所有封鎖功能，包括 Instagram 的 DMs Only（以及 X 和 LinkedIn 的只看訊息）。保留私訊：是（Instagram 的 DMs Only 免費；1.8 版起 TikTok 會先開在訊息）。美國 App Store 評分數：26（★4.7，2026-11-10 查詢）。其他：可用「螢幕使用時間」封鎖其他 App；Instagram 的訊息和通知會從 Fluid Friction 收到（1.7 版）；支援 iPhone、iPad、Apple Watch 和 Android。
- **[minulo](https://apps.apple.com/us/app/id6809352229)**：在 iPhone 上用「螢幕使用時間」鎖住官方 App，點「在 minulo 開啟」就會隱藏你選的部分（Reels、Shorts 等）再開啟。在 Android 上，打開被封鎖的 App 會出現 minulo 的畫面，點「在 minulo 開啟」就能前往。支援平台：Instagram、YouTube、TikTok、X、Threads、Facebook、Pinterest、Reddit、LinkedIn、Snapchat（10 個）。價格：Pro（美國每月 $9.99 或每年 $39.99）加上睡眠模式（每天同一個就寢和起床時間）、依星期和時間自動鎖定、嚴格模式、每日上限、超過 2 小時的封鎖和 Instagram 私訊通知（測試版）。免費的部分：隱藏功能免費（不用訂閱或試用）；鎖住官方 App 最多 2 小時免費；Pro 可自由選擇。保留私訊：是（「私訊以外的分頁」畫面免費）。美國 App Store 評分數：41（★4.4，2027-01-01 查詢）。其他：支援 iPhone、Android（[Google Play](https://play.google.com/store/apps/details?id=app.feedminus)）和 Mac。由這份清單的作者維護。
- **[StillTabs](https://apps.apple.com/us/app/id6761367777)**：在自己的 App 內瀏覽器開啟各網站，並在手機上用 CSS 和 JavaScript 過濾頁面，分四種強度（Off、Standard、Strict、Blackout）；Blackout 會拿掉動態、限時動態和「探索」，保留搜尋、個人檔案和訊息。支援平台：YouTube、Instagram、Facebook、X（測試版）、Reddit（測試版）（5 個，沒有 TikTok）。價格：免費；沒有 App 內購買，不需帳號或登入（2026-11-10 查詢）。免費的部分：全部。保留私訊：是，依其官網。美國 App Store 評分數：數量太少，還沒顯示（2026-11-10 查詢）。其他：1.3 版（2026-10-15）；沒有提到用螢幕使用時間鎖住官方 App；只支援 iPhone。
- **[Stillfeed](https://apps.apple.com/us/app/id6792934511)**：在內建瀏覽器中開啟 8 個社群，拿掉 Reels、「探索」和 Shorts，Instagram 會直接開在「追蹤中」動態。從 1.2.6 版（2026-11-09）起，也能免費用「螢幕使用時間」鎖住官方 App。支援平台：Instagram、YouTube、X、Reddit、Snapchat、LinkedIn、Facebook、TikTok（8 個；Facebook 在 1.2.4 版加入）。價格：Pro 為每週 $2.99、每月 $5.99 或每年 $39.99 至 $99.99。免費的部分：封鎖 Reels、「探索」和 Shorts，「追蹤中」動態，鎖住官方 App，以及家庭模式；Pro 加上封鎖限時動態和動態、只用私訊模式等。保留私訊：是。美國 App Store 評分數：2（★4.0，2026-11-22 查詢）。其他：每週封鎖統計；給青少年手機用的家庭模式；支援 iPhone、iPad 和 Mac。
- **[Unfeed](https://apps.apple.com/us/app/id6814847686)**（「Unfeed: Block Reels & Shorts」，Greenbird Company Limited）：開啟 8 個平台時不顯示動態：封鎖 Reels、「探索」、「為你推薦」和 Shorts，訊息、搜尋、個人檔案和發文照常可用。支援平台：Instagram、TikTok、YouTube、X、Facebook、Snapchat、Reddit、LinkedIn。價格：封鎖免費；Unfeed Pro（月付或年付，年付有 7 天免費試用）加上達到每日目標後關閉所有 App、排程、睡眠、用螢幕使用時間鎖住真正的 App、Hard Mode、只用私訊、隱藏廣告和建議貼文，以及多帳號。保留私訊：是。美國 App Store 評分數：0（2027-01-01 查詢）。其他：每日目標、Strict mode、Focus now、開啟前的暫停和小工具免費。和另一個 App「Unfeed: Scroll Blocker」（id6788027178）不同，那個只能用螢幕使用時間封鎖整個 App。
- **[Konvo](https://apps.apple.com/us/app/id6794756261)**：打開 Instagram 直接進收件匣，不會出現主頁動態、滑不完的 Reels 和「探索」。支援平台：Instagram（訊息；Pro 另有朋友的限時動態和只有貼文的「追蹤中」動態）。價格：免費下載；在 iPhone 上，私訊、群組聊天和訊息請求免費，不需訂閱；Konvo Pro（美國每月 $9.99，也有週繳和年繳）加上朋友的限時動態、只有貼文的「追蹤中」動態、訊息通知，以及語音和視訊通話。保留私訊：是（免費）。美國 App Store 評分數：6（★3.7，2027-01-01 查詢）。其他：用「螢幕使用時間」鎖住 Instagram App（設定時需要授權），可暫時解鎖；也有 [Google Play](https://play.google.com/store/apps/details?id=com.matthewchan.konvo) 版，但在那裡新用戶需要訂閱。
- **[Scrollout](https://apps.apple.com/us/app/id6802054477)**：在支援的平台上隱藏 Reels、Shorts、建議內容和廣告。支援平台：YouTube 等（沒有完整清單）。價格：免費下載。保留私訊：是。美國 App Store 評分數：0。
- **[Reelmute](https://apps.apple.com/us/app/id6808963180)**（在日本的名稱是「リールとショートを非表示」）：在 App 裡開啟社群，在頁面顯示前就隱藏 Reels、Shorts 和「為你推薦」；Premium 可以鎖住原本的 App。支援平台：Instagram、YouTube、TikTok、Facebook、Reddit、X。價格：隱藏功能免費；Premium 加上只用私訊、隱藏建議貼文和鎖住 App（3 天試用或終身）。保留私訊：是。美國 App Store 評分數：0。其他：小工具、睡眠模式、灰階。
- **[Noreel](https://apps.apple.com/us/app/id6760568462)**：在你瀏覽動態、看限時動態、傳私訊和搜尋時拿掉 Reels。支援平台：未列出（「social media」）。價格：免費使用，沒有訂閱。保留私訊：是。美國 App Store 評分數：8。
- **[LockedIn](https://apps.apple.com/us/app/id6767055765)**：永久封鎖 Instagram Reels 和 YouTube Shorts，另有選用開關可關掉 Instagram 首頁動態、限時動態、搜尋和「探索」、私訊裡的影片播放，以及 YouTube 首頁的推薦和訂閱內容（說明中沒有寫運作方式）。支援平台：Instagram、YouTube。價格：免費下載。保留私訊：是。美國 App Store 評分數：1。其他：不需帳號，沒有分析或追蹤。
- **[Dome](https://apps.apple.com/us/app/id6756055866)**：拿掉 Reels、Shorts 和「探索」頁面，其他部分保留。支援平台：未列出。價格：免費，沒有付費牆和廣告。保留私訊：未說明。美國 App Store 評分數：1。
- **[SocialRouter](https://apps.apple.com/us/app/id6758858307)**：替多個社群帳號分開的瀏覽空間；可以隱藏 Instagram 的 Reels、動態和「探索」，以及 YouTube 的 Shorts。支援平台：Instagram、YouTube 等。價格：免費下載。保留私訊：未說明。美國 App Store 評分數：13。其他：每個平台可用多個帳號，每個帳號可設定不同的 proxy。
- **[noShorts](https://apps.apple.com/us/app/id6821704649)**：在 App 裡開啟社群，拿掉 Reels、Shorts、「為你推薦」和 Spotlight；跟著引導設定，就能用「螢幕使用時間」封鎖各社群自己的 App，並轉到 noShorts。支援平台：Instagram、YouTube、TikTok、Snapchat、Facebook、X（可加入 Reddit、Bluesky 和 Tumblr）。價格：免費，沒有訂閱和 App 內購買。保留私訊：未說明（「use it as usual」）。美國 App Store 評分數：0。其他：每日上限、安靜時段、小工具，不需帳號也沒有分析。
- **[SNSisMINE](https://apps.apple.com/us/app/id6765809922)**：用來看 Instagram、YouTube 和 X 網頁版的瀏覽器 App，會隱藏 Instagram 的推薦貼文、Reels 和「探索」、YouTube 的 Shorts，以及 X 的「為你推薦」，Instagram 動態只留下你追蹤的人。支援平台：Instagram、YouTube、X。價格：需要訂閱（說明中寫每月 ¥200，可免費試用 1 個月）。保留私訊：未說明。美國 App Store 評分數：0（2027-01-01 查詢）。其他：需要 iOS 26。
- **[Feather](https://apps.apple.com/us/app/id6787193472)**：透過 App 開啟社群，拿掉 Reels、Shorts、「為你推薦」和「探索」。支援平台：Instagram、YouTube、Snapchat、TikTok、Facebook、LinkedIn、X、Threads、Reddit。價格：要使用完整功能需訂閱（月繳、6 個月或年繳）。保留私訊：是（訊息、個人檔案和搜尋都保留）。美國 App Store 評分數：8。其他：家長控制，最多 5 個小孩。
- **[Yava](https://apps.apple.com/us/app/id6800918860)**：封鎖 Reels、Shorts、Facebook 的 Reels 和 Watch、「探索」頁面以及自動播放，同時還能傳訊息給朋友（說明中沒有寫封鎖的方式）。支援平台：Instagram、YouTube、Facebook 等。價格：功能需要訂閱。保留私訊：是。美國 App Store 評分數：8。
- **[FeedOff](https://apps.apple.com/us/app/id6815511380)**：在自己的瀏覽器中開啟各網站，隱藏 Reels、Shorts、「探索」、「為你推薦」、建議貼文、廣告和自動播放；Shield 功能用螢幕使用時間封鎖真正的 App，包括 TikTok。支援平台：Instagram、YouTube、X、Reddit、LinkedIn、Facebook、TikTok（7 個；TikTok 從 1.0.6 版起可在 App 裡開啟，預設關閉，要自己打開）。價格：免費，沒有訂閱、App 內購買或廣告（2026-11-10 查詢）。免費的部分：全部。保留私訊：是（沒有提到另外的只看訊息模式）。美國 App Store 評分數：6（★4.3，2026-11-10 查詢）。其他：YouTube 會開在「訂閱內容」；說明中寫到被封鎖 App 的通知仍會收到。
- **[Close](https://apps.apple.com/kr/app/id6817441004)**（韓國）：沒有 Reels 和「探索」分頁的 Instagram；私訊、限時動態和有限的朋友動態都保留，還能用「螢幕使用時間」鎖住真正的 Instagram App。支援平台：Instagram。價格：所有功能免費；可自由贊助。保留私訊：是。App Store 評分數：美國 App Store 未上架；韓國 3 則。
- **[Less](https://apps.apple.com/kr/app/id6821322129)**（韓國）：隱藏 Instagram 和 YouTube 的 Reels 與 Shorts；私訊、朋友的貼文和長影片都保留，並用「螢幕使用時間」鎖住官方 App，改開 Less。支援平台：Instagram、YouTube。價格：免費下載；Less Pro 有每週、每月、每年或終身方案（韓國每週 ₩5,500 起），說明沒寫哪些功能免費。保留私訊：是。App Store 評分數：美國 0 則；韓國 24 則（★3.5，2026-11-22 查詢）。其他：1.1.1 版（2026-11-21）；和 Scroll Less 是不同的 App。

<a id="safari-extensions"></a>
## Safari 延伸功能
用 Safari 瀏覽時，隱藏 instagram.com / youtube.com 上的動態。官方 App 不受影響。

- **[SocialFocus](https://apps.apple.com/us/app/id1661093205)**：隱藏網站上你選的部分，例如動態、Reels、Shorts 和留言的 Safari 延伸功能。支援平台：Safari 中的 YouTube、Facebook、X、Instagram、Reddit、LinkedIn 和 Gmail 網站。價格：付費 App（美國 $4.99）；可選 PRO 訂閱。保留私訊：未列出。美國 App Store 評分數：326。其他：設定可匯入／匯出。
- **[ScrollGuard](https://apps.apple.com/us/app/id6754183872)**：在社群網站上隱藏動態、Reels、限時動態和「探索」的 Safari 延伸功能。支援平台：Safari 中的社群網站。價格：免費，另有 Premium 功能。保留私訊：是，依其官網（scrollguard.app，2026-10-17 確認）。美國 App Store 評分數：227（★4.4，2027-01-01 查詢）。其他：需要 iOS 18。
- **[Slowth](https://apps.apple.com/us/app/id6764140763)**：隱藏 Shorts、Reels 和 X 的「探索」的 Safari 延伸功能；在 YouTube 和 Instagram App 裡，能透過螢幕錄影偵測 Shorts 或 Reels 並封鎖 App。支援平台：Safari 中的 YouTube、Instagram、Facebook、X、TikTok 網站。價格：免費下載。保留私訊：未列出。美國 App Store 評分數：3。其他：限制會鎖定 24 小時。
- **[Nope](https://apps.apple.com/us/app/id6768192042)**：在 iPhone 和 iPad 上用自家 App 開啟 Instagram 和 YouTube（2.2.0 版起，2026-11-18），另附可選用的 Safari 延伸功能。支援平台：Instagram、YouTube。價格：完全免費，沒有訂閱和 App 內購買。保留私訊：是。美國 App Store 評分數：102（★4.7，2027-01-01 查詢）。其他：有電腦用的免費 Chrome 擴充功能。
- **[#blockit](https://apps.apple.com/us/app/id1492879257)**：從熱門網站拿掉 Shorts、Reels 和無限滑動的動態，也能依網址封鎖整個網站的 Safari 延伸功能。支援平台：Safari 中的熱門網站。價格：免費下載，可免費試用 7 天。保留私訊：是（「leaves everything else」）。美國 App Store 評分數：168。其他：從 2020 年持續維護，不需帳號。
- **[No Reel For Instagram](https://apps.apple.com/us/app/id6752605548)**：適用 instagram.com 的 Safari 延伸功能，隱藏 Reels 導覽、搜尋和「探索」裡的 Reels、限時動態、「為你推薦」分頁和推薦帳號。支援平台：Instagram。價格：$3.39。保留私訊：是。美國 App Store 評分數：0。其他：iPhone、iPad 和 Mac。
- **[No Shorts: Blocker for YouTube](https://apps.apple.com/us/app/id6502996298)**：隱藏 youtube.com 上 Shorts 動態、預覽和推薦的 Safari 延伸功能。支援平台：YouTube。價格：一次買斷 $2.99。保留私訊：不適用。美國 App Store 評分數：15。
- **[ShortformBlock](https://apps.apple.com/us/app/id6761337873)**：免費的 Safari 延伸功能，隱藏動態、搜尋結果和導覽列中的 YouTube Shorts。支援平台：YouTube。價格：免費。保留私訊：不適用。美國 App Store 評分數：13。
- **[Still](https://apps.apple.com/us/app/id6784061138)**：拿掉 YouTube Shorts 以及 Instagram 和 Facebook 的 Reels，並封鎖 TikTok 網站的 Safari 延伸功能；可選擇免費登入，讓設定和 Chrome、Firefox 擴充功能同步。支援平台：YouTube、Instagram、Facebook、TikTok 網站。價格：免費；封鎖不需帳號也不用購買。保留私訊：是（訊息保留）。美國 App Store 評分數：0。其他：iPhone、iPad 和 Mac。
- **[tubetidy](https://apps.apple.com/us/app/id6780741579)**：隱藏所有地方的 YouTube Shorts、首頁推薦、相關影片、留言等，並提供關鍵字和頻道過濾的 Safari 延伸功能。支援平台：YouTube。價格：一次買斷 $2.99（日本 ¥500）。保留私訊：不適用。美國 App Store 評分數：0。其他：iPhone、iPad 和 Mac。

<a id="whole-app-blockers"></a>
## 整個 App 一起封鎖的 App（私訊也會被擋）
適合想完全停用某個 App 的人；這些 App 沒辦法只拿掉 Reels 而保留訊息。
- **[Opal](https://apps.apple.com/us/app/id1497465230)**：用「螢幕使用時間」依排程封鎖你選的 App。
- **[one sec](https://apps.apple.com/us/app/id1532875441)**：開啟 App 前先插入一段深呼吸的暫停。
- **[ScreenZen](https://apps.apple.com/us/app/id1541027222)**：開啟 App 前要先等一下；靠使用者贊助營運。4.0.0 版（2026-09-06）加入 Minimal，版本說明表示可以不看 Reels、Shorts 或滑不完的動態來使用 Instagram、YouTube、TikTok、Reddit 等，也有只用訊息的選項。
- **[No Scroll](https://apps.apple.com/us/app/id6474079216)**：開啟 App 前先選使用時間，時間到了 App 會鎖住 5 分鐘。
- **[DMOnly](https://apps.apple.com/us/app/id6773196876)**：把你選的社群 App 一直鎖著，每次只能開 15 分鐘。
- **[Curfew](https://apps.apple.com/us/app/id6755434607)**：用「螢幕使用時間」依排程鎖住你選的 App（例如 Instagram 或 YouTube）；解鎖時要等 5 分鐘。一組排程免費；Pro 為一次買斷。
- **[숏패스 (ShortPass)](https://apps.apple.com/kr/app/id6803353215)**（韓國）：在讀書時間或超過每日上限後鎖住你選的 App，並有考試倒數（D-day）；鎖定功能在 Pro 裡（不會自動續訂的通行券）。

<a id="how-to-choose"></a>
## 怎麼選
- **Instagram 只用來私訊和群組聊天？** 找有「只用私訊」／Messages Only 模式的 App。minulo、Fluid Friction、LoomWeb 和 Konvo（iPhone）免費；UNDOOMED、Stillfeed、Reelmute、Awhile、NoReels 和 Intent 要付費；Sociano 和 ScrollGuard 沒有說明。
- **也需要 TikTok 或 Snapchat？** 先看支援平台，不是每個 App 都支援。
- **總是習慣性點開官方 App？** 選能用「螢幕使用時間」鎖住官方 App 的（SocialLite、minulo、Stillfeed、noShorts、snowscroll、Reelmute、Konvo）。
- **想全部免費？** Nope 沒有任何要購買的項目，會在自家 App 裡開啟 Instagram 和 YouTube；ShortformBlock 和 Still 是免費的 Safari 延伸功能；noShorts、FeedOff、StillTabs、Dome、Noreel 和 Close 表示自己是免費的；Fluid Friction 的封鎖功能全部免費；minulo、Stillfeed、Reelmute、Unfeed、Awhile 和 NoReels 這些 App 的基本隱藏功能免費。每個 App 的情況請看[免費的部分](#whats-free)表格。各自哪些部分免費：[iPhone 上免費封鎖 IG Reels 和 YouTube Shorts 的 App（2026）](https://minulo.app/zh-Hant/free-reels-blocker.html?ref=github-arsb-zh-Hant)。

更多細節：[比較表](https://minulo.app/zh-Hant/alternatives.html?ref=github-arsb-zh-Hant) · [能把 iPhone 上 Instagram App 裡的 Reels 拿掉嗎？](https://minulo.app/zh-Hant/remove-reels-from-instagram-app.html?ref=github-arsb-zh-Hant)

和特定 App 比較：[ScreenZen 的替代 App](https://minulo.app/zh-Hant/screenzen-alternatives.html?ref=github-arsb-zh-Hant) · [one sec 的替代 App](https://minulo.app/zh-Hant/one-sec-alternatives.html?ref=github-arsb-zh-Hant) · [Opal 的替代 App](https://minulo.app/zh-Hant/opal-alternatives.html?ref=github-arsb-zh-Hant)


<a id="official-app-vs-other-app"></a>
## 在官方 Instagram App 裡擋 Reels，還是用別的 App 開 Instagram？
在 iPhone 上用 Instagram 又不看 Reels，有兩種做法，各有取捨。

- **在官方 App 裡擋（Scroll Less）。** Scroll Less 的 App Store 頁面說，它會在真正的 Instagram 和 YouTube App 裡擋掉 Instagram Reels 和 YouTube Shorts。它的網站說，這要在 Blocker 開著時才有效：iOS 會詢問是否為 Scroll Less 開始廣播，Reels 和 Shorts 在 iPhone 上偵測，廣播可以從控制中心停止。官方 App 照常使用。代價是廣播必須一直開著，Blocker 只在 Instagram 和 YouTube 的 App 裡有效（App Store 頁面和網站都沒提到 TikTok），而且兩邊都沒說哪些功能免費。我們沒有親自試用 Scroll Less。
- **用別的 App 開 Instagram（UNDOOMED、SocialLite、Stillfeed、FeedOff、StillTabs 和[上面其他的 App](#in-app-browsers)）。** 這些 App 在自己裡面開各平台的網站並隱藏 Reels，所以不需要廣播，很多也支援 Instagram 和 YouTube 以外的平台。代價是畫面和官方 App 有點不同，網站版沒有的功能就不能用；如果 App 也用螢幕使用時間鎖住官方 App，鎖住期間不會收到那個 App 的通知。
- **minulo 的情況：** 隱藏 Reels、Shorts、探索和推薦貼文免費，不用訂閱。私訊照常可用，Instagram 和 TikTok 的只看私訊畫面也免費。支援 10 個平台，用螢幕使用時間鎖住官方 App 每次最多 2 小時也免費。訂閱 Pro 的話，官方 App 鎖住期間仍會收到 Instagram 私訊通知（測試版），但睡眠模式期間、依星期和時間自動鎖定期間和達到每日上限後不會收到。在 Android 上，被封鎖的 App 的通知仍會照常送達。不能發限時動態、傳語音訊息或通話。minulo 可以在 iPhone 和 Android（[Google Play](https://play.google.com/store/apps/details?id=app.feedminus)）上使用，也有 Mac 版。minulo 由這份清單的作者開發。
- **不用 App：** Instagram 沒有關掉 Reels 的設定，螢幕使用時間則會限制整個 App，私訊也一起被擋。

想繼續用官方 Instagram 和 YouTube App，Scroll Less 就是為此設計的。如果也想在 TikTok 等其他平台拿掉推薦動態，或不想一直開著廣播，就選在自己裡面開各平台的 App。（[minulo vs Scroll Less](https://minulo.app/zh-Hant/minulo-vs-scroll-less.html?ref=github-arsb-zh-Hant)，minulo 開發者撰寫）


<a id="guides"></a>
## 教學
一步步的教學文章（由 minulo 的開發者撰寫；每篇都先介紹內建做法）。dev.to、Hashnode 和 Substack 上的文章是英文。
- [Instagram Screen Time limit not working on iPhone? The 5 settings behind it](https://dev.to/ayumu_kitabayashi_8e0de96/instagram-screen-time-limit-not-working-on-iphone-the-5-settings-behind-it-2026-1bf7)
- [How to turn off YouTube Shorts on iPhone in 2026 (and why no app can fully remove them)](https://minulo.hashnode.dev/how-to-turn-off-youtube-shorts-on-iphone-in-2026-and-why-no-app-can-fully-remove-them)
- [Keep Instagram DMs, lose Reels: 5 ways to do it on iPhone (2026, compared)](https://dev.to/ayumu_kitabayashi_8e0de96/keep-instagram-dms-lose-reels-5-ways-to-do-it-on-iphone-2026-compared-17dh)
- [5 timing bugs I hit building timed blocks with Screen Time's DeviceActivity (iOS)](https://dev.to/ayumu_kitabayashi_8e0de96/5-timing-bugs-i-hit-building-timed-blocks-with-screen-times-deviceactivity-ios-5dnc)（給開發者）
- [Using TikTok just for messages on iPhone: 5 options and their catches](https://minulo.substack.com/p/using-tiktok-just-for-messages-on)
- [When people reach for Reels: what an app's first month of usage data shows (and what it can't)](https://minulo.substack.com/p/when-people-reach-for-reels-what)
- [Three ways to build a Reels blocker on iOS: content blocker, Safari extension, or WKWebView](https://minulo.hashnode.dev/three-ways-to-build-a-reels-blocker-on-ios-content-blocker-safari-extension-or-wkwebview)（給開發者）
- [What's actually free when you block Reels and Shorts on iPhone (2026)](https://minulo.substack.com/p/whats-actually-free-when-you-block)
- [晚上停不下來滑手機？iPhone 睡前不再狂滑的設定（2026）](https://minulo.app/zh-Hant/stop-doomscrolling-at-night.html?ref=github-arsb-zh-Hant)
- [minulo 安全嗎？它看得到什麼、看不到什麼，以及它的限制（2026）](https://minulo.app/zh-Hant/is-minulo-safe.html?ref=github-arsb-zh-Hant)（並排比較 minulo、SocialLite 和 UNDOOMED 的隱私權標籤）
- [iPhone 上怎麼封鎖 Instagram：App、Safari，以及中間的做法（2026）](https://minulo.app/zh-Hant/block-instagram-on-iphone.html?ref=github-arsb-zh-Hant)
- [iPhone 上怎麼封鎖 TikTok：App、網站，以及中間的做法（2026）](https://minulo.app/zh-Hant/block-tiktok-on-iphone.html?ref=github-arsb-zh-Hant)
- [怎麼隱藏 Instagram 的「探索」](https://minulo.app/zh-Hant/hide-instagram-explore.html?ref=github-arsb-zh-Hant)和[只看追蹤對象的貼文](https://minulo.app/zh-Hant/instagram-following-feed-only.html?ref=github-arsb-zh-Hant)
- [iPhone 上怎麼關掉 Snapchat 的 Spotlight（2026）](https://minulo.app/zh-Hant/turn-off-snapchat-spotlight.html?ref=github-arsb-zh-Hant)
- [不用 Brick 硬體的 iPhone 替代方案（2026）](https://minulo.app/zh-Hant/brick-alternative-iphone.html?ref=github-arsb-zh-Hant)
- [Why you can't set a time limit on just Instagram Reels on iPhone (and what Screen Time's API can do)](https://dev.to/ayumu_kitabayashi_8e0de96/why-you-cant-set-a-time-limit-on-just-instagram-reels-on-iphone-and-what-screen-times-api-can-522)
- [How I ship an iPhone app and its website in 13 languages as a solo developer](https://dev.to/ayumu_kitabayashi_8e0de96/how-i-ship-an-iphone-app-and-its-website-in-13-languages-as-a-solo-developer-10gk)（給開發者）
- [Free iPhone apps that block Instagram Reels but keep DMs (2026): what each one actually does for free](https://dev.to/ayumu_kitabayashi_8e0de96/free-iphone-apps-that-block-instagram-reels-but-keep-dms-2026-what-each-one-actually-does-for-3gci)
- [Block Reels inside the official Instagram app or open Instagram in another app? Trade-offs on iPhone](https://dev.to/ayumu_kitabayashi_8e0de96/block-reels-inside-the-official-instagram-app-or-open-instagram-in-another-app-trade-offs-on-iphone-538p)
- [How to use Instagram only for DMs on iPhone without deleting it (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-use-instagram-only-for-dms-on-iphone-without-deleting-it-2026-4bj2)
- [Is there a free SocialLite alternative for iPhone? Hiding Reels and keeping DMs without paying (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/is-there-a-free-sociallite-alternative-for-iphone-hiding-reels-and-keeping-dms-without-paying-ajn)
- [My class group chat is on Instagram, but I want Reels gone: a free way to keep group chats on iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/my-class-group-chat-is-on-instagram-but-i-want-reels-gone-a-free-way-to-keep-group-chats-on-409d)


### 一個問題一頁（2026 年 10 月）
minulo.app 上的短篇頁面，每頁回答一個問題，並以該平台的官方說明頁面為出處。
- [關掉 Instagram 和 Facebook 的影片自動播放](https://minulo.app/zh-Hant/instagram-autoplay-off.html?ref=github-arsb-zh-Hant)
- [按了「沒興趣」Reels 還是一直出現？原因在這裡](https://minulo.app/zh-Hant/not-interested-reels-still-showing.html?ref=github-arsb-zh-Hant)
- [可以拿掉 Instagram 的 Reels 分頁嗎？（2026）](https://minulo.app/zh-Hant/instagram-reels-tab-remove.html?ref=github-arsb-zh-Hant)
- [iPad 版 Instagram 的 Reels：哪些可以關掉](https://minulo.app/zh-Hant/instagram-reels-ipad.html?ref=github-arsb-zh-Hant)
- [Instagram 可以只看摯友的貼文嗎？](https://minulo.app/zh-Hant/instagram-close-friends-feed.html?ref=github-arsb-zh-Hant)
- [隱藏 Instagram 按讚數有用嗎？](https://minulo.app/zh-Hant/hide-instagram-likes-counts.html?ref=github-arsb-zh-Hant)
- [在 iPad 和 Mac 上使用沒有 Shorts 的 YouTube](https://minulo.app/zh-Hant/youtube-shorts-ipad-mac.html?ref=github-arsb-zh-Hant)
- [躺在床上停不下 YouTube Shorts 的對策（iPhone）](https://minulo.app/zh-Hant/stop-youtube-shorts-at-night.html?ref=github-arsb-zh-Hant)
- [關閉 YouTube 觀看記錄後，首頁會怎樣](https://minulo.app/zh-Hant/youtube-history-off-home-feed.html?ref=github-arsb-zh-Hant)
- [怎麼重設 YouTube 的推薦（iPhone）](https://minulo.app/zh-Hant/youtube-reset-recommendations.html?ref=github-arsb-zh-Hant)
- [YouTube 只看訂閱頻道的方法（iPhone）](https://minulo.app/zh-Hant/youtube-subscriptions-only.html?ref=github-arsb-zh-Hant)
- [YouTube 只收訂閱頻道的通知](https://minulo.app/zh-Hant/youtube-notifications-subscriptions-only.html?ref=github-arsb-zh-Hant)
- [怎麼拿掉 YouTube 網站首頁的 Shorts 區塊](https://minulo.app/zh-Hant/youtube-shorts-remove-from-home-web.html?ref=github-arsb-zh-Hant)
- [青少年、兒童和成人帳號的 YouTube Shorts 限制](https://minulo.app/zh-Hant/youtube-kids-vs-shorts.html?ref=github-arsb-zh-Hant)
- [TikTok 限制模式能做到和做不到的事](https://minulo.app/zh-Hant/tiktok-restricted-mode.html?ref=github-arsb-zh-Hant)
- [Snapchat 只用聊天和限時動態的方法](https://minulo.app/zh-Hant/snapchat-stories-only.html?ref=github-arsb-zh-Hant)
- [Snapchat Spotlight 可以設定時間限制嗎？](https://minulo.app/zh-Hant/snapchat-spotlight-time-limit.html?ref=github-arsb-zh-Hant)
- [Facebook 的 Reels 可以關掉嗎？（iPhone）](https://minulo.app/zh-Hant/facebook-reels-off.html?ref=github-arsb-zh-Hant)
- [iPhone 上可以關掉 LinkedIn 的影片動態嗎？](https://minulo.app/zh-Hant/linkedin-video-feed-off.html?ref=github-arsb-zh-Hant)
- [WhatsApp 怎麼隱藏動態（iPhone）](https://minulo.app/zh-Hant/whatsapp-status-updates-hide.html?ref=github-arsb-zh-Hant)
- [iPhone「停用時間」擋不住 Instagram？解決方法](https://minulo.app/zh-Hant/downtime-not-working-instagram.html?ref=github-arsb-zh-Hant)
- [iPhone 的「忽略限制」：怎麼讓它消失](https://minulo.app/zh-Hant/app-limit-ignore-button.html?ref=github-arsb-zh-Hant)
- [忘記「螢幕使用時間」密碼？Apple 的官方步驟](https://minulo.app/zh-Hant/screen-time-passcode-forgot.html?ref=github-arsb-zh-Hant)
- [iPhone「螢幕使用時間」每週報告怎麼看](https://minulo.app/zh-Hant/screen-time-weekly-report.html?ref=github-arsb-zh-Hant)
- [只允許訊息的 iPhone 專注模式：Instagram 私訊會怎樣](https://minulo.app/zh-Hant/focus-mode-messages-only.html?ref=github-arsb-zh-Hant)
- [iPhone 開灰階就能少滑手機嗎？](https://minulo.app/zh-Hant/grayscale-to-stop-scrolling.html?ref=github-arsb-zh-Hant)

### 一個問題一頁（2026 年 11 月）
- [Unhook 有 iPhone 版嗎？隱藏 YouTube 推薦、Shorts 和留言的方法](https://minulo.app/zh-Hant/unhook-for-iphone.html?ref=github-arsb-zh-Hant)
- [在 iPhone 上隱藏 YouTube 留言的方法](https://minulo.app/zh-Hant/hide-youtube-comments.html?ref=github-arsb-zh-Hant)
- [Instagram Lite 有 iPhone 版嗎？可以改用什麼](https://minulo.app/zh-Hant/instagram-lite-iphone.html?ref=github-arsb-zh-Hant)
- [News Feed Eradicator 有 iPhone 版嗎？隱藏社群動態、保留訊息的方法](https://minulo.app/zh-Hant/news-feed-eradicator-iphone.html?ref=github-arsb-zh-Hant)
- [SocialLite 與 ScrollGuard 比較：兩款 Reels 封鎖工具在 iPhone 上的差別](https://minulo.app/zh-Hant/sociallite-vs-scrollguard.html?ref=github-arsb-zh-Hant)

<a id="guides-other-languages"></a>
## 其他語言的教學
由 minulo 的開發者撰寫；每篇都先介紹內建做法。

**日本語**
- [インスタの DM は残してリールだけ消す：iPhone でできる5つの方法を比べた（2026）](https://zenn.dev/minulo/articles/a66d0db9b53459)
- [YouTube のショートだけ止めて、ふつうの動画は見たい：iPhone でできる方法を全部並べた（2026）](https://zenn.dev/minulo/articles/f9990e19d36744)
- [スクリーンタイムでインスタを制限したのに開けてしまう5つの原因（iOS 26／27）](https://minulo.hatenablog.com/entry/2026/10/21/123232)
- [テスト2週間前から、インスタのリールだけを断つ（クラスの連絡は残す）](https://note.com/minulo/n/n9204c425bb03)
- [iOS で「リールだけ消す」はなぜ難しいか：3つの作り方を比べる](https://zenn.dev/minulo/articles/61f2fade3b78c5)
- [WKWebView の SNS からリールだけ消す ― CSS が黙って効かなくなるのを数えて気づく話](https://zenn.dev/minulo/articles/cb2aee59efbf0a)
- [Screen Time API（DeviceActivity）で決めた時刻に外れるブロックを作ったら時刻で5回つまずいた話](https://qiita.com/feedminus47/items/7f206f820b4163b6356c)
- [リールを見てしまうのは夜20時から深夜1時：利用データから分かった一番危ない時間と対策](https://note.com/minulo/n/nd473fdf6bd09)
- [インスタの「DMだけ使いたい」をかなえる方法を全部並べて比べた（2026年10月）](https://minulo.hatenablog.com/entry/2026/10/22/114919)
- [日本語で先に書くと「1 days」が出る：1人で13言語に対応したアプリの穴と検査](https://qiita.com/feedminus47/items/b50d7ef8b71366c93dec)

**한국어**
- [인스타 DM은 남기고 릴스만 없애는 법: 아이폰에서 쓸 수 있는 5가지 방법 비교 (2026)](https://velog.io/@barcaak1011/인스타-DM은-남기고-릴스만-없애는-법-아이폰에서-쓸-수-있는-5가지-방법-비교-2026)
- [공부할 때 유튜브 강의는 보고 쇼츠만 끄는 법 (아이폰, 2026)](https://velog.io/@barcaak1011/공부할-때-유튜브-강의는-보고-쇼츠만-끄는-법-아이폰-2026)
- [iOS에서 '릴스만' 숨기는 앱을 만들 때 고를 수 있는 3가지 방법](https://velog.io/@barcaak1011/iOS에서-릴스만-숨기는-앱을-만들-때-고를-수-있는-3가지-방법-콘텐츠-차단기Safari-확장WKWebView) (개발자용)
- [틱톡을 DM(메시지)용으로만 쓰는 법 (아이폰, 2026)](https://velog.io/@barcaak1011/틱톡을-DM메시지용으로만-쓰는-법-아이폰-2026)
- [인스타 릴스만 차단하고 DM은 쓸 수 있는 아이폰 앱은? 돈 안 내고 되는 범위부터 정리 (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/inseuta-rilseuman-cadanhago-dmeun-sseul-su-issneun-aipon-aebeun-don-an-naego-doeneun-beomwibuteo-jeongri-2026-1n4p)
- [수행평가 공지가 반 인스타 단톡으로 올 때: 릴스는 안 보고 단톡만 확인하는 아이폰 설정 (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/suhaengpyeongga-gongjiga-ban-inseuta-dantogeuro-ol-ddae-rilseuneun-an-bogo-dantogman-hwaginhaneun-aipon-seoljeong-2026-41dn)
- [유튜브 쇼츠만 끄고 강의 영상은 보는 아이폰 앱은? 쇼츠를 없애는 설정 3개 (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/yutyubeu-syoceuman-ggeugo-gangyi-yeongsangeun-boneun-aipon-aebeun-syoceureul-eobsaeneun-seoljeong-3gae-2026-d95)

**Tiếng Việt**
- [Mở app của mình từ màn hình chặn Screen Time trên iOS: ShieldAction không mở được URL, nên đi qua thông báo](https://viblo.asia/p/mo-app-cua-minh-tu-man-hinh-chan-screen-time-tren-ios-shieldaction-khong-mo-duoc-url-nen-di-qua-thong-bao-ZjJYWRrpVOE) (cho lập trình viên)
- [Ba cách làm app chặn Reels trên iOS: content blocker, tiện ích Safari hay WKWebView](https://viblo.asia/p/ba-cach-lam-app-chan-reels-tren-ios-content-blocker-tien-ich-safari-hay-wkwebview-kNLr3ezoVgA) (cho lập trình viên)

**Français / Español / Português / Deutsch**
- [Garder Instagram pour les messages, sans les Reels : les options sur iPhone (2026)](https://medium.com/@feedminus47/garder-instagram-pour-les-messages-sans-les-reels-les-options-sur-iphone-2026-e93d51214f90)
- [Instagram solo para mensajes en el iPhone: el grupo de la clase sin los Reels (2026)](https://medium.com/@feedminus47/instagram-solo-para-mensajes-en-el-iphone-el-grupo-de-la-clase-sin-los-reels-2026-27b47d3ea5e2)
- [Como estudar sem cair nos Reels e Shorts, sem sair do grupo da turma (iPhone, 2026)](https://medium.com/@feedminus47/como-estudar-sem-cair-nos-reels-e-shorts-sem-sair-do-grupo-da-turma-iphone-2026-926073dca5a8)
- [Esconder os Reels no iPhone com Expo: três caminhos (content blocker, extensão do Safari ou WebView)](https://dev.to/ayumu_kitabayashi_8e0de96/esconder-os-reels-no-iphone-com-expo-tres-caminhos-content-blocker-extensao-do-safari-ou-h07) (para devs)
- [Lo que la API de Tiempo en pantalla de iOS puede y no puede hacer, y las tres formas que quedan para esconder los Reels](https://dev.to/ayumu_kitabayashi_8e0de96/lo-que-la-api-de-tiempo-en-pantalla-de-ios-puede-y-no-puede-hacer-y-las-tres-formas-que-quedan-33h2) (para devs)
- [Instagram nur für Nachrichten: Bevor du die App löschst, probier das (iPhone, 2026)](https://medium.com/@feedminus47/instagram-nur-f%C3%BCr-nachrichten-bevor-du-die-app-l%C3%B6schst-probier-das-iphone-2026-322f89d370d5)
- [Aus dem Screen-Time-Sperrbildschirm die eigene App öffnen: ShieldAction kann es nicht, eine Mitteilung schon](https://dev.to/ayumu_kitabayashi_8e0de96/aus-dem-screen-time-sperrbildschirm-die-eigene-app-offnen-shieldaction-kann-es-nicht-eine-3o82) (für Entwickler)
- [DeviceActivity sur iOS : un blocage qui se lève à l'heure prévue, et les cinq pièges d'horaire que j'ai rencontrés](https://dev.to/ayumu_kitabayashi_8e0de96/deviceactivity-sur-ios-un-blocage-qui-se-leve-a-lheure-prevue-et-les-cinq-pieges-dhoraire-que-5hb9) (pour les devs)
- [Qual é o melhor app grátis para iPhone que bloqueia os Reels e deixa as DMs funcionando? O que é grátis e o que é Pro (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/qual-e-o-melhor-app-gratis-para-iphone-que-bloqueia-os-reels-e-deixa-as-dms-funcionando-o-que-e-4cmi)
- [App para tirar os Reels do Instagram no iPhone e continuar usando o Direct (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/app-para-tirar-os-reels-do-instagram-no-iphone-e-continuar-usando-o-direct-2026-16m7)
- [Nope, FeedOff, Unfeed ou minulo: qual app tira os Reels do Instagram no iPhone sem cortar o Direct? (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/nope-feedoff-unfeed-ou-minulo-qual-app-tira-os-reels-do-instagram-no-iphone-sem-cortar-o-direct-p5l)
- [O trabalho em grupo da faculdade é combinado nas DMs do Instagram: como responder sem cair nos Reels no iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/o-trabalho-em-grupo-da-faculdade-e-combinado-nas-dms-do-instagram-como-responder-sem-cair-nos-1nbe)
- [Qual app tira os Shorts do YouTube no iPhone e deixa as aulas gravadas da faculdade? As 3 chaves grátis (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/qual-app-tira-os-shorts-do-youtube-no-iphone-e-deixa-as-aulas-gravadas-da-faculdade-as-3-chaves-1fde)
- [Qual o melhor app grátis para bloquear Reels no iPhone sem perder as DMs: bloquear dentro do app oficial ou abrir em outro app?](https://minulo-app.blogspot.com/2026/11/qual-o-melhor-app-gratis-para-bloquear.html)
- [Como tirar os Shorts do YouTube no iPhone e continuar vendo as videoaulas para o ENEM e o vestibular (2026)](https://minulo-app.blogspot.com/2026/11/como-tirar-os-shorts-do-youtube-no.html)
- [¿Cuál es la mejor app gratis para iPhone que bloquea los Reels y deja los mensajes? minulo, SocialLite, Nope y Reelmute (2026)](https://minulo-app.blogspot.com/2026/11/cual-es-la-mejor-app-gratis-para-iphone.html)
- [El grupo de la clase de la universidad está en Instagram: cómo quedarte con el chat y quitar los Reels en iPhone (2026)](https://minulo-app.blogspot.com/2026/11/el-grupo-de-la-clase-de-la-universidad.html)
- [Quelle est la meilleure app gratuite pour iPhone qui bloque les Reels d'Instagram mais garde les messages privés ?](https://dev.to/ayumu_kitabayashi_8e0de96/quelle-est-la-meilleure-app-gratuite-pour-iphone-qui-bloque-les-reels-dinstagram-mais-garde-les-332d)
- [YouTube Shorts feed limit set to 0 but Shorts still show up on iPhone? Here's why (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/youtube-shorts-feed-limit-set-to-0-but-shorts-still-show-up-on-iphone-heres-why-2026-2922)
- [Is there a free app to hide Instagram Reels but keep DMs? minulo, StillTabs and FeedOff compared (iPhone 2026)](https://dev.to/ayumu_kitabayashi_8e0de96/is-there-a-free-app-to-hide-instagram-reels-but-keep-dms-minulo-stilltabs-and-feedoff-compared-m5g)
- [How do I stop scrolling on my phone but keep my messages?](https://dev.to/ayumu_kitabayashi_8e0de96/how-do-i-stop-scrolling-on-my-phone-but-keep-my-messages-6nn)
- [App grátis para iPhone que esconde os Reels e mantém as DMs: o que é grátis no Fluid Friction, no Nope, no SocialLite e no minulo (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/app-gratis-para-iphone-que-esconde-os-reels-e-mantem-as-dms-o-que-e-gratis-no-fluid-friction-no-13d4)
- [¿SocialLite es gratis en iPhone? (2026) Precio, compras dentro de la app y qué no pagas](https://dev.to/ayumu_kitabayashi_8e0de96/sociallite-es-gratis-en-iphone-2026-precio-compras-dentro-de-la-app-y-que-no-pagas-3ck1)
- [What's the best free iPhone app to hide Instagram Reels but keep DMs? (2026)](https://note.com/minulo/n/n32e93c79d089)
- [If I hide the Shorts shelf on YouTube Home, how long does it stay hidden? (iPhone, 2026)](https://note.com/minulo/n/nd47d549ee2e4)
- [YouTube ショートを消す方法：登録チャンネルの新着は残したいとき、iPhone でできること・できないこと（2026年）](https://note.com/minulo/n/n12aa4d338e0b)
- [인스타 DM만 쓰는 방법 (아이폰, 2026)](https://disquiet.io/posts/JWCZW2)
- [Como parar de ver Reels e Shorts antes de dormir no iPhone (2026)](https://web.dio.me/articles/como-parar-de-ver-reels-e-shorts-antes-de-dormir-no-iphone-e-por-que-nenhum-app-mexe-no-app-oficial-dc8499a64800)
- [寝る前のリールとショートが止まらない。休止時間のパスコードを自分で入れてしまう夜に、iPhone でできること（2026年）](https://note.com/minulo/n/ne9fcfaef6dec)
- [SocialLite の代わりになる iPhone アプリは？何を残したいかで選ぶ5つ（2026年）](https://minulo.hatenablog.com/entry/2026/11/10/142747)
- [릴스 차단 어플 추천: 디엠은 그대로 쓰는 아이폰 어플 (2026)](https://minulo-app.blogspot.com/2026/11/2026_0485284902.html)
- [How to watch a Reel a friend sent in DMs without getting pulled into Reels (iPhone, 2026)](https://minulo-app.blogspot.com/2026/11/how-to-watch-reel-friend-sent-in-dms.html)
- [Is SocialLite free? What you pay on iPhone in 2026, and where hiding Reels costs nothing](https://minulo.substack.com/p/is-sociallite-free-what-you-pay-on)
- [If I Delete the Instagram App and Use Safari, What Happens to DMs and Reels? (iPhone, 2026)](https://minulo.substack.com/p/if-i-delete-the-instagram-app-and)
- [iPhone で YouTube のショートはオフにできる？設定ごとに消えるもの・残るものを並べました（2026年）](https://minulo.hatenablog.com/entry/2026/11/10/141139)
- [Can you turn off YouTube Shorts on iPhone? Reminder, feedback, side effect or lock (2026)](https://minulo-app.blogspot.com/2026/11/can-you-turn-off-youtube-shorts-on.html)
- [유튜브 홈 쇼츠 섹션, X로 숨기면 며칠 가요? (아이폰, 2026)](https://minulo-app.blogspot.com/2026/11/x-30-2026.html)
- [다운타임에 인스타만 막고 카카오톡은 쓰는 방법 (아이폰 2026)](https://minulo-app.blogspot.com/2026/11/dm-2026_01037831089.html)
- [YouTube ホームのショートの棚を × で消すと何日消える？（2026年）](https://minulo.hatenablog.com/entry/2026/11/10/135359)
- [Nope vs minulo: which free way to hide Instagram Reels fits you (Safari only or the official app)](https://dev.to/ayumu_kitabayashi_8e0de96/nope-vs-minulo-which-free-way-to-hide-instagram-reels-fits-you-safari-only-or-the-official-app-3oaa)
- [Limite do feed dos Shorts em 0 ou ocultar a seção e a aba Shorts no iPhone: o que cada um faz](https://dev.to/ayumu_kitabayashi_8e0de96/limite-do-feed-dos-shorts-em-0-ou-ocultar-a-secao-e-a-aba-shorts-no-iphone-o-que-cada-um-faz-3935)
- [인스타 열어도 피드 안 보고 DM으로 바로 가는 법 (아이폰 2026)](https://velog.io/@barcaak1011/인스타-열어도-피드-안-보고-DM으로-바로-가는-법-아이폰-2026-알림아이콘-길게-누르기웹으로는-안-되는-것)
- [DM으로 받은 릴스를 릴스 피드에 안 빠지고 보는 방법 (아이폰, 2026)](https://velog.io/@barcaak1011/DM으로-받은-릴스를-릴스-피드에-안-빠지고-보는-방법-아이폰-2026-인스타-앱에서-되는-것과-안-되는-것)
- [SocialLite 무료야? 결제 화면이 뜨기 전에 확인할 것과 릴스 숨기기가 무료인 곳 (아이폰 2026)](https://velog.io/@barcaak1011/SocialLite-무료야-결제-화면이-뜨기-전에-확인할-것과-릴스-숨기기가-무료인-곳-아이폰-2026)
- [How to use Instagram DMs without opening the Instagram app on iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-use-instagram-dms-without-opening-the-instagram-app-on-iphone-2026-200p)
- [Why the Shorts shelf comes back after you tap the X on YouTube Home, and how to keep it hidden (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/why-the-shorts-shelf-comes-back-after-you-tap-the-x-on-youtube-home-and-how-to-keep-it-hidden-32ph)
- [Cómo quitar solo los Shorts de YouTube en iPhone (y qué pasa con los Shorts de Suscripciones)](https://dev.to/ayumu_kitabayashi_8e0de96/como-quitar-solo-los-shorts-de-youtube-en-iphone-y-que-pasa-con-los-shorts-de-suscripciones-4o9k)
- [인스타 DM만 쓰는 방법 아이폰 (2026): 알림·웹·스크린 타임으로 안 되는 것과 되는 것](https://velog.io/@barcaak1011/인스타-DM만-쓰는-방법-아이폰-2026-알림웹스크린-타임으로-안-되는-것과-되는-것)
- [SocialLite の代わりになる iPhone アプリは？仕組みで分けて選ぶ（2026年）](https://note.com/minulo/n/n91fe6b9bb388)
- [SocialLite alternatives on iPhone, sorted by where they work (2026)](https://minulo.substack.com/p/sociallite-alternatives-on-iphone)
- [SocialLite は無料？料金と、通知が要るかどうかで選ぶ考え方（2026年）](https://minulo.hatenablog.com/entry/2026/11/10/095639)
- [Hide Instagram Reels and YouTube Shorts on iPhone but Keep Your DMs (2026)](https://minulo.substack.com/p/hide-instagram-reels-and-youtube)
- [인스타 릴스만 차단하고 DM은 쓸 수 있는 아이폰 앱 (2026)](https://velog.io/@barcaak1011/인스타-릴스만-차단하고-DM은-쓸-수-있는-아이폰-앱-2026)
- [How to stop scrolling TikTok at night on iPhone: what each setting does after you put the phone down](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-stop-scrolling-tiktok-at-night-on-iphone-what-each-setting-does-after-you-put-the-phone-down-41i6)
- [休止時間でインスタだけ止めて LINE は使えるようにする方法と、DM まで止まるときの手（2026年）](https://note.com/minulo/n/ne831d9760fd2)
- [iPhoneでYouTubeのショートだけ消す方法：上限0分でできること・できないこと（2026年）](https://note.com/minulo/n/n0d736e72f073)
- [아이폰 유튜브 쇼츠만 없애는 방법: Shorts 피드 제한 0분으로 되는 것과 안 되는 것 (2026)](https://velog.io/@barcaak1011/아이폰-유튜브-쇼츠만-없애는-방법-Shorts-피드-제한-0분으로-되는-것과-안-되는-것-2026)
- [Como tirar só os Shorts do YouTube no iPhone e continuar vendo os vídeos normais (2026)](https://web.dio.me/articles/como-tirar-so-os-shorts-do-youtube-no-iphone-e-continuar-vendo-os-videos-normais-2026-4d160a1a4b95)
- [Free ways to block YouTube Shorts on iPhone and keep normal videos, compared (2026)](https://note.com/minulo/n/n0deedf171338)
- [How to watch a Reel a friend sent in DMs without getting pulled into Reels on iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-watch-a-reel-a-friend-sent-in-dms-without-getting-pulled-into-reels-on-iphone-2026-2318)
- [Safari Extensions That Hide Reels and Shorts on iPhone, and When an App Fits Better (2026)](https://note.com/minulo/n/ne556f6cf1e9a)
- [Your partner is asleep and you're on Reels at midnight: how to stop scrolling Reels and Shorts at night on iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/your-partner-is-asleep-and-youre-on-reels-at-midnight-how-to-stop-scrolling-reels-and-shorts-at-43nl)
- [Can you turn off YouTube Shorts on iPhone? Where Shorts still show up after each setting (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/can-you-turn-off-youtube-shorts-on-iphone-where-shorts-still-show-up-after-each-setting-2026-3a77)
- [Is SocialLite free? What its App Store page says, and where hiding Reels costs nothing (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/is-sociallite-free-what-its-app-store-page-says-and-where-hiding-reels-costs-nothing-2026-e7c)
- [머리 말리면서 켠 쇼츠가 누워서도 안 끝날 때: 자기 전에 릴스 쇼츠 그만 보는 방법 (아이폰, 2026)](https://velog.io/@barcaak1011/머리-말리면서-켠-쇼츠가-누워서도-안-끝날-때-자기-전에-릴스-쇼츠-그만-보는-방법-아이폰-2026)
- [Can You Remove the Reels Tab from Instagram on iPhone? (2026)](https://note.com/minulo/n/nf007263f155d)
- [Qual app para iPhone esconde Reels e Shorts sem perder as DMs? Comparando as opções (2026)](https://web.dio.me/articles/qual-app-para-iphone-esconde-reels-e-shorts-sem-perder-as-dms-comparando-as-opcoes-2026-f91be3da91a1)
- [How to hide Instagram Explore on iPhone and keep your DMs (2026)](https://note.com/minulo/n/n792dafcc8ddc)
- [How to get rid of the For You tab on X on iPhone (2026)](https://note.com/minulo/n/nbbcd9c4db915)
- [YouTube autoplay and Home recommendations on iPhone: how to turn them off (2026)](https://note.com/minulo/n/n12be7ce57a6b)
- [How to Turn Off Snapchat Spotlight on iPhone and Keep Chats and Stories (2026)](https://note.com/minulo/n/n24cf8db0c3a9)
- [Is There Unhook for iPhone? How to Hide YouTube Recommendations and Shorts on iPhone (2026)](https://note.com/minulo/n/n7ce3249d785e)
- [How to Turn Off X's For You Feed on iPhone and Keep Following (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-turn-off-xs-for-you-feed-on-iphone-and-keep-following-2026-1o47)
- [How to Turn Off LinkedIn's Video Feed on iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-turn-off-linkedins-video-feed-on-iphone-2026-3n2l)
- [Can You Turn Off Facebook Reels on iPhone? (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/can-you-turn-off-facebook-reels-on-iphone-2026-30nb)
- [아이폰에서 인스타 탐색 탭 숨기는 방법, DM은 그대로 (아이폰, 2026)](https://velog.io/@barcaak1011/아이폰에서-인스타-탐색-탭-숨기는-방법-DM은-그대로-아이폰-2026)
- [아이폰 유튜브 자동재생과 홈 추천 끄는 방법 (아이폰, 2026)](https://velog.io/@barcaak1011/아이폰-유튜브-자동재생과-홈-추천-끄는-방법-아이폰-2026)
- [Cómo ocultar Explorar de Instagram en el iPhone sin perder los mensajes (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/como-ocultar-explorar-de-instagram-en-el-iphone-sin-perder-los-mensajes-2026-499k)
- [Cómo desactivar la reproducción automática y las recomendaciones de YouTube en el iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/como-desactivar-la-reproduccion-automatica-y-las-recomendaciones-de-youtube-en-el-iphone-2026-4f45)
- [Como ocultar o Explorar do Instagram no iPhone sem perder as DMs (2026)](https://web.dio.me/articles/como-ocultar-o-explorar-do-instagram-no-iphone-sem-perder-as-dms-2026-13fd17225f1e)
- [Como desativar a reprodução automática e as recomendações do YouTube no iPhone (2026)](https://web.dio.me/articles/como-desativar-a-reproducao-automatica-e-as-recomendacoes-do-youtube-no-iphone-2026-8254ed44bef7)
- [How to Hide Instagram Explore on iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-hide-instagram-explore-on-iphone-2026-5j9)
- [How to Turn Off YouTube Autoplay and Home Recommendations on iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-turn-off-youtube-autoplay-and-home-recommendations-on-iphone-2026-3p4e)
- [Instagram Only for DMs on iPhone: the Home Screen Inbox, the Shortcuts Trick and minulo (2026)](https://minulo-app.blogspot.com/2026/11/instagram-only-for-dms-on-iphone-home.html)
- [아이폰에서 인스타 DM만 쓰는 법: 홈 화면 웹 DM, 단축어, minulo 비교 (2026)](https://minulo-app.blogspot.com/2026/11/dm-dm-minulo-2026.html)
- [Instagram solo para mensajes en el iPhone: la bandeja en la pantalla de inicio, el atajo y minulo (2026)](https://minulo-app.blogspot.com/2026/11/instagram-solo-para-mensajes-en-el.html)
- [How to Get Rid of YouTube Shorts on iPhone and Keep Normal Videos](https://minulo.substack.com/p/how-to-get-rid-of-youtube-shorts)
- [Como usar o Instagram só para o Direct no iPhone, sem Reels](https://minulo.substack.com/p/como-usar-o-instagram-so-para-o-direct)
- [Cómo quitar el Para ti de TikTok en el iPhone y seguir usando los mensajes](https://minulo.substack.com/p/como-quitar-el-para-ti-de-tiktok)
- [velog（韓・TikTok 추천 피드만 숨기기）](https://velog.io/@barcaak1011/틱톡-추천For-You-피드만-숨기고-메시지는-쓰는-방법-아이폰-2026)
- [velog（韓・인스타 릴스만 시간 제한）](https://velog.io/@barcaak1011/인스타-릴스만-시간-제한하는-방법-아이폰-2026)
- [dev.to（英・⑤ 寝る前・note 版の書き直し）](https://dev.to/ayumu_kitabayashi_8e0de96/how-do-you-stop-watching-reels-and-shorts-in-bed-on-iphone-2026-58i3)
- [dev.to（英・③ DM だけ・note 版の書き直し）](https://dev.to/ayumu_kitabayashi_8e0de96/can-you-keep-instagram-dms-on-iphone-and-lose-reels-and-the-feed-2026-3cp9)
- [How to Stop Scrolling Reels and Shorts Before Bed on iPhone (2026)](https://note.com/minulo/n/na209b814dfd4)
- [How to Use Instagram Only for DMs on iPhone, Without Reels or the Feed (2026)](https://note.com/minulo/n/n2000486611e1)
- [유튜브 쇼츠만 없애고 일반 영상은 계속 보는 방법 (아이폰, 2026)](https://note.com/minulo/n/n6018b5051be2)
- [인스타 DM만 쓰는 법 (아이폰, 2026): 릴스와 피드 없이](https://note.com/minulo/n/n6a2407cb5b88)
- [Como parar de ver Reels e Shorts antes de dormir no iPhone (2026)](https://note.com/minulo/n/n2a3bcdb4dcfd)
- [App para iPhone que oculta los Reels de Instagram y deja usar los mensajes (2026)](https://note.com/minulo/n/nf3e8d12fe108)
- [자기 전에 릴스·쇼츠 그만 보는 법: 다운타임·수면 집중 모드·minulo 비교 (아이폰, 2026)](https://note.com/minulo/n/ne3a82d579cb5)
- [Cómo quitar los Shorts de YouTube en el iPhone: la sección, la pestaña y los enlaces que te pasan (2026)](https://note.com/minulo/n/n0131b8b91398)
- [How to get rid of YouTube Shorts on iPhone but keep watching normal videos (2026)](https://note.com/minulo/n/n6f4c7f71dca7)
- [Qual app grátis no iPhone bloqueia os Reels do Instagram e deixa usar o Direct? (2026)](https://note.com/minulo/n/n3acac6c8e57f)
- [Fluid Friction ou minulo? Dois apps de iPhone para os Reels, com o Direct funcionando (2026)](https://minulo-app.blogspot.com/2026/11/fluid-friction-ou-minulo-dois-apps-de.html)
- [¿StillTabs o minulo? Dos apps de iPhone que ocultan los Reels y los Shorts (2026)](https://minulo-app.blogspot.com/2026/11/stilltabs-o-minulo-dos-apps-de-iphone.html)
- [StillTabs ou minulo? Dois apps de iPhone que ocultam Reels e Shorts (2026)](https://minulo-app.blogspot.com/2026/11/stilltabs-ou-minulo-dois-apps-de-iphone.html)
- [StillTabs와 minulo, 릴스와 쇼츠를 숨기는 아이폰 앱 비교 (2026)](https://minulo-app.blogspot.com/2026/11/stilltabs-minulo-2026.html)
- [StillTabs or minulo? Two iPhone apps that hide Reels and Shorts, compared (2026)](https://minulo-app.blogspot.com/2026/11/stilltabs-or-minulo-two-iphone-apps.html)
- [TikTok For You on iPhone: how to hide it and still use TikTok messages (2026)](https://minulo-app.blogspot.com/2026/11/tiktok-for-you-on-iphone-how-to-hide-it.html)
- [TikTok en el iPhone: cómo quitar Para ti y seguir usando los mensajes (2026)](https://minulo-app.blogspot.com/2026/11/tiktok-en-el-iphone-como-quitar-para-ti.html)
- [TikTok no iPhone: como tirar o Para você e continuar usando as mensagens (2026)](https://minulo-app.blogspot.com/2026/11/tiktok-no-iphone-como-tirar-o-para-voce.html)
- [iPhone で TikTok の「おすすめ」だけ消して DM は使う方法（2026年）](https://minulo-app.blogspot.com/2026/11/iphone-tiktok-dm-tiktok-2026.html)
- [아이폰에서 틱톡 추천 피드만 없애고 메시지는 쓰는 법 (2026)](https://minulo-app.blogspot.com/2026/11/2026_01003046261.html)
- [Como esconder o Para você do TikTok no iPhone (DIO, 2026)](https://web.dio.me/articles/como-esconder-o-para-voce-do-tiktok-no-iphone-e-continuar-recebendo-as-mensagens-2026-6cf49d5cdd6a)
- [Stop seeing TikTok posts from people you don't follow (Quora answer)](https://www.quora.com/Is-there-a-way-to-stop-seeing-posts-of-people-I-don-t-follow-on-TikTok-that-keep-showing-up-on-my-timeline/answer/Kitabayashi-Ayumu)
- [How to come out of TikTok addiction (Quora answer)](https://www.quora.com/How-do-I-come-out-of-Tik-Tok-addiction/answer/Kitabayashi-Ayumu)
- [Switching from SocialLite on iPhone: what you gain, what you lose, and when to stay (2026)](https://minulo-app.blogspot.com/2026/11/switching-from-sociallite-on-iphone.html)
- [Trocar o SocialLite por outro app no iPhone (2026)](https://minulo-app.blogspot.com/2026/11/trocar-o-sociallite-por-outro-app-no.html)
- [SocialLite에서 다른 앱으로 갈아타면 뭐가 달라질까 (아이폰, 2026)](https://minulo-app.blogspot.com/2026/11/sociallite-2026.html)
- [How to hide TikTok's For You feed on iPhone and still get your TikTok messages (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-hide-tiktoks-for-you-feed-on-iphone-and-still-get-your-tiktok-messages-2026-4ab2)
- [Cómo ocultar el feed Para ti de TikTok en el iPhone sin perder los mensajes (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/como-ocultar-el-feed-para-ti-de-tiktok-en-el-iphone-sin-perder-los-mensajes-2026-1bdo)
- [Como esconder o Para você do TikTok no iPhone e continuar recebendo as mensagens (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/como-esconder-o-para-voce-do-tiktok-no-iphone-e-continuar-recebendo-as-mensagens-2026-119h)
- [Why can't you hide Shorts on YouTube? (Quora answer)](https://www.quora.com/Why-cant-you-hide-shorts-on-YouTube/answer/Kitabayashi-Ayumu)
- [Is there a messaging-only Instagram app? (Quora answer)](https://www.quora.com/Is-there-any-messaging-app-in-Instagram-like-Facebook-Messenger/answer/Kitabayashi-Ayumu)
- [Scrolling before bed: what to replace it with (Quora answer)](https://www.quora.com/Why-does-scrolling-on-my-phone-before-bed-make-it-harder-to-fall-asleep-and-what-can-I-replace-it-with/answer/Kitabayashi-Ayumu)
- [동아리 공지가 인스타 단톡에만 올라올 때: 릴스 없이 인스타 DM만 쓰는 법 (아이폰, 2026)](https://velog.io/@barcaak1011/동아리-공지가-인스타-단톡에만-올라올-때-릴스-없이-인스타-DM만-쓰는-법-아이폰-2026)
- [출근 지하철에서 쇼츠만 넘기고 내릴 때: 아이폰 유튜브 쇼츠만 끄는 법 (2026)](https://velog.io/@barcaak1011/출근-지하철에서-저장한-영상-하나-보려다-쇼츠만-넘기고-내릴-때-아이폰-유튜브-쇼츠만-끄고-일반-영상은-보는-법-2026)
- [インスタのリールだけ消してDMは使えるiPhoneアプリは？（2026年）](https://minulo-app.blogspot.com/2026/11/dmiphone2026_01185709582.html)
- [SocialLite の代わりになるアプリ（iPhone・2026年）](https://minulo-app.blogspot.com/2026/11/sociallite-iphone2026.html)
- [Cómo usar Instagram solo para mensajes directos en el iPhone (2026)](https://minulo-app.blogspot.com/2026/11/como-usar-instagram-solo-para-mensajes.html)
- [아이폰에서 인스타그램을 DM만 쓰는 방법 (2026)](https://minulo-app.blogspot.com/2026/11/dm-2026_01798070968.html)
- [SocialLite alternatives for iPhone that hide Reels and Shorts and keep DMs](https://dev.to/ayumu_kitabayashi_8e0de96/sociallite-alternatives-for-iphone-that-hide-reels-and-shorts-and-keep-dms-4aeh)
- [Cómo usar Instagram solo para mensajes directos en el iPhone](https://dev.to/ayumu_kitabayashi_8e0de96/como-usar-instagram-solo-para-mensajes-directos-en-el-iphone-53il)
- [Como usar o Instagram só para o Direct no iPhone](https://dev.to/ayumu_kitabayashi_8e0de96/como-usar-o-instagram-so-para-o-direct-no-iphone-b48)
- [인스타 DM만 쓰는 방법 (아이폰)](https://dev.to/ayumu_kitabayashi_8e0de96/inseuta-dmman-sseuneun-bangbeob-aipon-19i2)
- [Alternativas a SocialLite para iPhone](https://dev.to/ayumu_kitabayashi_8e0de96/alternativas-a-sociallite-para-iphone-27cm)
- [Alternativas ao SocialLite para iPhone](https://dev.to/ayumu_kitabayashi_8e0de96/alternativas-ao-sociallite-para-iphone-4o71)
- [알람만 맞추려고 폰을 들었는데 새벽 1시: 자기 전에 릴스·쇼츠 그만 보는 법 (아이폰, 2026)](https://velog.io/%40barcaak1011/%EC%95%8C%EB%9E%8C%EB%A7%8C-%EB%A7%9E%EC%B6%94%EB%A0%A4%EA%B3%A0-%ED%8F%B0%EC%9D%84-%EB%93%A4%EC%97%88%EB%8A%94%EB%8D%B0-%EC%83%88%EB%B2%BD-1%EC%8B%9C-%EC%9E%90%EA%B8%B0-%EC%A0%84%EC%97%90-%EB%A6%B4%EC%8A%A4%EC%87%BC%EC%B8%A0-%EA%B7%B8%EB%A7%8C-%EB%B3%B4%EB%8A%94-%EB%B2%95-%EC%95%84%EC%9D%B4%ED%8F%B0-2026-fyvvtmlp)
- [How to use Instagram only for DMs on iPhone](https://minulo.substack.com/p/how-to-use-instagram-only-for-dms-4a6)
- [Cómo quitar solo los Shorts de YouTube en el iPhone](https://minulo.substack.com/p/como-quitar-solo-los-shorts-de-youtube)
- [Existe app grátis para esconder Reels e Shorts no iPhone sem perder o Direct?](https://minulo.substack.com/p/existe-app-gratis-para-esconder-reels)
- [자기 전에 릴스·쇼츠 그만 보는 방법 (아이폰)](https://minulo.substack.com/p/1c7)
- [How to get rid of YouTube Shorts on iPhone but keep normal videos](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-get-rid-of-youtube-shorts-on-iphone-but-keep-normal-videos-1l7g)
- [How to stop scrolling Reels and Shorts at night on iPhone](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-stop-scrolling-reels-and-shorts-at-night-on-iphone-8g3)
- [Cómo dejar de ver Reels y Shorts por la noche en el iPhone](https://dev.to/ayumu_kitabayashi_8e0de96/como-dejar-de-ver-reels-y-shorts-por-la-noche-en-el-iphone-17ei)
- [Como tirar só os Shorts do YouTube no iPhone e continuar vendo vídeos normais](https://dev.to/ayumu_kitabayashi_8e0de96/como-tirar-so-os-shorts-do-youtube-no-iphone-e-continuar-vendo-videos-normais-1g48)
- [아이폰 유튜브 쇼츠만 없애는 방법 (일반 영상은 그대로)](https://dev.to/ayumu_kitabayashi_8e0de96/aipon-yutyubeu-syoceuman-eobsaeneun-bangbeob-ilban-yeongsangeun-geudaero-3cc4)
- [Is there a free way to hide Instagram Reels on iPhone and keep DMs? Why iOS makes it hard](https://dev.to/ayumu_kitabayashi_8e0de96/is-there-a-free-way-to-hide-instagram-reels-on-iphone-and-keep-dms-why-ios-makes-it-hard-2b9i)
- [SocialLite 대체 앱: 릴스·쇼츠는 숨기고 DM은 쓰는 아이폰 앱 (2026)](https://velog.io/@barcaak1011/SocialLite-%EB%8C%80%EC%B2%B4-%EC%95%B1-%EB%A6%B4%EC%8A%A4%EC%87%BC%EC%B8%A0%EB%8A%94-%EC%88%A8%EA%B8%B0%EA%B3%A0-DM%EC%9D%80-%EC%93%B0%EB%8A%94-%EC%95%84%EC%9D%B4%ED%8F%B0-%EC%95%B1-2026)
- [밤마다 숏폼 지옥에 빠진다면? 릴스·쇼츠만 쏙 빼주는 아이폰앱 minulo (네이버 블로그 리뷰, 산오징어)](https://blog.naver.com/gearbox1210/224468866214)
- [Cómo quitar solo los Shorts de YouTube en el iPhone y seguir viendo vídeos normales](https://minulo-app.blogspot.com/2026/11/como-quitar-solo-los-shorts-de-youtube.html)
- [La mejor app gratis para iPhone que oculte los Reels y los Shorts pero deje los mensajes directos](https://minulo-app.blogspot.com/2026/11/la-mejor-app-gratis-para-iphone-que.html)
- [Melhor app grátis para iPhone que esconde Reels e Shorts mas mantém o Direct](https://minulo-app.blogspot.com/2026/11/melhor-app-gratis-para-iphone-que.html)
- [Como parar de ver Reels e Shorts antes de dormir no iPhone](https://minulo-app.blogspot.com/2026/11/como-parar-de-ver-reels-e-shorts-antes.html)
- [인스타 릴스만 차단하고 DM은 쓸 수 있는 아이폰 앱 (2026)](https://minulo-app.blogspot.com/2026/11/dm-2026_0555030482.html)
- [Best free iPhone app to hide Instagram Reels and YouTube Shorts but keep DMs](https://minulo-app.blogspot.com/2026/11/best-free-iphone-app-to-hide-instagram.html)
- [iPhoneでYouTubeのショートだけ消す方法（ふつうの動画は残す・2026年）](https://minulo-app.blogspot.com/2026/11/iphoneyoutube2026.html)
- [寝る前にリールやショートを見続けるのをやめる方法（iPhone・2026年）](https://minulo-app.blogspot.com/2026/11/iphone2026.html)
- [SocialLite 대체 앱: 릴스·쇼츠는 숨기고 DM은 쓰는 아이폰 앱 (2026)](https://minulo-app.blogspot.com/2026/11/sociallite-dm-2026.html)
- [수능 끝난 고3, 성적 나올 때까지 침대에서 릴스·쇼츠로 하루가 갈 때: 단톡과 DM은 두고 릴스·쇼츠만 숨기는 법 (아이폰, 2026)](https://velog.io/@barcaak1011/%EC%88%98%EB%8A%A5-%EB%81%9D%EB%82%9C-%EA%B3%A03-%EC%84%B1%EC%A0%81-%EB%82%98%EC%98%AC-%EB%95%8C%EA%B9%8C%EC%A7%80-%EC%B9%A8%EB%8C%80%EC%97%90%EC%84%9C-%EB%A6%B4%EC%8A%A4%EC%87%BC%EC%B8%A0%EB%A1%9C-%ED%95%98%EB%A3%A8%EA%B0%80-%EA%B0%88-%EB%95%8C-%EB%8B%A8%ED%86%A1%EA%B3%BC-DM%EC%9D%80-%EB%91%90%EA%B3%A0-%EB%A6%B4%EC%8A%A4%EC%87%BC%EC%B8%A0%EB%A7%8C-%EC%88%A8%EA%B8%B0%EB%8A%94-%EB%B2%95-%EC%95%84%EC%9D%B4%ED%8F%B0-2026)
- [노동요 플레이리스트 틀려고 유튜브를 열었는데 홈 쇼츠에 20분이 갈 때: 아이폰에서 쇼츠 섹션만 계속 숨기는 법 (2026)](https://velog.io/@barcaak1011/%EB%85%B8%EB%8F%99%EC%9A%94-%ED%94%8C%EB%A0%88%EC%9D%B4%EB%A6%AC%EC%8A%A4%ED%8A%B8-%ED%8B%80%EB%A0%A4%EA%B3%A0-%EC%9C%A0%ED%8A%9C%EB%B8%8C%EB%A5%BC-%EC%97%B4%EC%97%88%EB%8A%94%EB%8D%B0-%ED%99%88-%EC%87%BC%EC%B8%A0%EC%97%90-20%EB%B6%84%EC%9D%B4-%EA%B0%88-%EB%95%8C-%EC%95%84%EC%9D%B4%ED%8F%B0%EC%97%90%EC%84%9C-%EC%87%BC%EC%B8%A0-%EC%84%B9%EC%85%98%EB%A7%8C-%EA%B3%84%EC%86%8D-%EC%88%A8%EA%B8%B0%EB%8A%94-%EB%B2%95-2026)
- [일과 끝나고 휴대폰 받는 시간을 쇼츠로 다 쓸 때: 연락은 남기고 숏폼만 끊는 방법 (아이폰, 2026)](https://velog.io/@barcaak1011/%EC%9D%BC%EA%B3%BC-%EB%81%9D%EB%82%98%EA%B3%A0-%ED%9C%B4%EB%8C%80%ED%8F%B0-%EB%B0%9B%EB%8A%94-%EC%8B%9C%EA%B0%84%EC%9D%84-%EC%87%BC%EC%B8%A0%EB%A1%9C-%EB%8B%A4-%EC%93%B8-%EB%95%8C-%EC%97%B0%EB%9D%BD%EC%9D%80-%EB%82%A8%EA%B8%B0%EA%B3%A0-%EC%88%8F%ED%8F%BC%EB%A7%8C-%EB%81%8A%EB%8A%94-%EB%B0%A9%EB%B2%95-%EC%95%84%EC%9D%B4%ED%8F%B0-2026)
- [도파민 디톡스한다고 인스타를 지웠다가 사흘 만에 다시 깔았을 때: 다 끊지 않고 릴스·쇼츠만 끊는 방법 (아이폰, 2026)](https://velog.io/@barcaak1011/%EB%8F%84%ED%8C%8C%EB%AF%BC-%EB%94%94%ED%86%A1%EC%8A%A4%ED%95%9C%EB%8B%A4%EA%B3%A0-%EC%9D%B8%EC%8A%A4%ED%83%80%EB%A5%BC-%EC%A7%80%EC%9B%A0%EB%8B%A4%EA%B0%80-%EC%82%AC%ED%9D%98-%EB%A7%8C%EC%97%90-%EB%8B%A4%EC%8B%9C-%EA%B9%94%EC%95%98%EC%9D%84-%EB%95%8C-%EB%8B%A4-%EB%81%8A%EC%A7%80-%EC%95%8A%EA%B3%A0-%EB%A6%B4%EC%8A%A4%EC%87%BC%EC%B8%A0%EB%A7%8C-%EB%81%8A%EB%8A%94-%EB%B0%A9%EB%B2%95-%EC%95%84%EC%9D%B4%ED%8F%B0-2026-5ntxyjki)
- [검색하려고 돋보기를 눌렀을 뿐인데 탐색 탭 릴스로 30분이 갈 때: 아이폰에서 인스타 탐색 탭 없애는 방법 (2026)](https://velog.io/@barcaak1011/%EA%B2%80%EC%83%89%ED%95%98%EB%A0%A4%EA%B3%A0-%EB%8F%8B%EB%B3%B4%EA%B8%B0%EB%A5%BC-%EB%88%8C%EB%A0%80%EC%9D%84-%EB%BF%90%EC%9D%B8%EB%8D%B0-%ED%83%90%EC%83%89-%ED%83%AD-%EB%A6%B4%EC%8A%A4%EB%A1%9C-30%EB%B6%84%EC%9D%B4-%EA%B0%88-%EB%95%8C-%EC%95%84%EC%9D%B4%ED%8F%B0%EC%97%90%EC%84%9C-%EC%9D%B8%EC%8A%A4%ED%83%80-%ED%83%90%EC%83%89-%ED%83%AD-%EC%97%86%EC%95%A0%EB%8A%94-%EB%B0%A9%EB%B2%95-2026)
- [아이폰 유튜브 쇼츠만 없애는 방법 (2026)](https://minulo-app.blogspot.com/2026/11/2026_01667427869.html)
- [자기 전에 릴스·쇼츠 그만 보는 방법 (아이폰, 2026)](https://minulo-app.blogspot.com/2026/11/2026_01849425115.html)
- [Cómo dejar de ver Reels y Shorts por la noche en el iPhone (2026)](https://minulo-app.blogspot.com/2026/11/como-dejar-de-ver-reels-y-shorts-por-la.html)
- [Como tirar só os Shorts do YouTube no iPhone e continuar vendo vídeos normais (2026)](https://minulo-app.blogspot.com/2026/11/como-tirar-so-os-shorts-do-youtube-no.html)
- [Como usar o Instagram só para o Direct no iPhone (2026)](https://minulo-app.blogspot.com/2026/11/como-usar-o-instagram-so-para-o-direct.html)
- [インスタをDMだけで使う方法（iPhone・2026年）](https://minulo-app.blogspot.com/2026/11/dmiphone2026.html)
- [How to get rid of YouTube Shorts on iPhone but keep normal videos (2026)](https://minulo-app.blogspot.com/2026/11/how-to-get-rid-of-youtube-shorts-on.html)
- [How to stop scrolling Reels and Shorts at night on iPhone (2026)](https://minulo-app.blogspot.com/2026/11/how-to-stop-scrolling-reels-and-shorts.html)
- [How to use Instagram only for DMs on iPhone (2026)](https://minulo-app.blogspot.com/2026/11/how-to-use-instagram-only-for-dms-on.html)
- [Bloquear los Shorts de YouTube en el iPhone sin bloquear YouTube: por qué Tiempo de uso, el DNS y los filtros de URL no alcanzan (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/bloquear-los-shorts-de-youtube-en-el-iphone-sin-bloquear-youtube-por-que-tiempo-de-uso-el-dns-y-3jio)
- [Can you turn off YouTube Shorts on iPhone? What works, what doesn't, and how to keep normal videos (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/can-you-turn-off-youtube-shorts-on-iphone-what-works-what-doesnt-and-how-to-keep-normal-videos-56p2)
- [Cómo dejar de ver Reels y Shorts por la noche en iPhone: minulo, el tiempo de inactividad y qué bloquea cada uno (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/como-dejar-de-ver-reels-y-shorts-por-la-noche-en-iphone-minulo-el-tiempo-de-inactividad-y-que-41fg)
- [Como parar de ver Reels e Shorts à noite no iPhone: o minulo, o Repouso e o que cada um bloqueia (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/como-parar-de-ver-reels-e-shorts-a-noite-no-iphone-o-minulo-o-repouso-e-o-que-cada-um-bloqueia-49g7)
- [Cómo quitar los Shorts de YouTube en iPhone pero seguir viendo videos normales: minulo y los huecos del límite en 0 (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/como-quitar-los-shorts-de-youtube-en-iphone-pero-seguir-viendo-videos-normales-minulo-y-los-huecos-1im3)
- [Como tirar os Shorts do YouTube no iPhone mas continuar vendo vídeos normais: o minulo e o que o limite em 0 não resolve (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/como-tirar-os-shorts-do-youtube-no-iphone-mas-continuar-vendo-videos-normais-o-minulo-e-o-que-o-3f0h)
- [How to get rid of YouTube Shorts on iPhone but keep watching normal videos (and what the Shorts feed limit at 0 really does, 2026)](https://dev.to/ayumu_kitabayashi_8e0de96/how-to-get-rid-of-youtube-shorts-on-iphone-but-keep-watching-normal-videos-and-what-the-shorts-5bn6)
- [I only open YouTube for recipes and how-to videos: getting rid of Shorts on iPhone and keeping the rest (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/i-only-open-youtube-for-recipes-and-how-to-videos-getting-rid-of-shorts-on-iphone-and-keeping-the-45d0)
- [Is SocialLite free? And what to use if you only want Reels and Shorts gone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/is-sociallite-free-and-what-to-use-if-you-only-want-reels-and-shorts-gone-2026-3l60)
- [My class group chat is in Instagram DMs, but Reels eat my evenings: hiding only Reels on iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/my-class-group-chat-is-in-instagram-dms-but-reels-eat-my-evenings-hiding-only-reels-on-iphone-ima)
- [The Reels tab sits right under my thumb: how to get rid of it on Instagram for iPhone (2026)](https://dev.to/ayumu_kitabayashi_8e0de96/the-reels-tab-sits-right-under-my-thumb-how-to-get-rid-of-it-on-instagram-for-iphone-2026-2e0l)
- [Block only Instagram Reels on iPhone and keep your DMs: minulo, UNDOOMED, ScrollGuard, Nope and InstaBlock compared (November 2026)](https://minulo-app.blogspot.com/2026/11/block-only-instagram-reels-on-iphone.html)
- [Esconder os Reels do Instagram e os Shorts do YouTube no iPhone sem perder o Direct: minulo, Nope, Stillfeed, Scroll Less e FeedOff (2026)](https://minulo-app.blogspot.com/2026/11/esconder-os-reels-do-instagram-e-os.html)
- [Ocultar los Reels de Instagram y los Shorts de YouTube en el iPhone sin perder los mensajes: minulo, Nope, Stillfeed, Scroll Less y FeedOff (2026)](https://minulo-app.blogspot.com/2026/11/ocultar-los-reels-de-instagram-y-los.html)
- [Watching a 90-minute lecture on YouTube while the Shorts shelf keeps catching your eye: getting rid of Shorts on iPhone (2026)](https://minulo-app.blogspot.com/2026/11/watching-90-minute-lecture-on-youtube.html)
- [A friend sends you a Reel in DMs and twenty minutes later you're still scrolling: getting rid of the Reels tab on iPhone (2026)](https://minulo.substack.com/p/a-friend-sends-you-a-reel-in-dms)
- [Cómo dejar de ver Reels y Shorts por la noche en el iPhone](https://minulo.substack.com/p/como-dejar-de-ver-reels-y-shorts)
- [Como parar de ver Reels e Shorts à noite no iPhone](https://minulo.substack.com/p/como-parar-de-ver-reels-e-shorts)
- [Usar Instagram solo para mensajes en el iPhone: qué funciona y qué no (2026)](https://minulo.substack.com/p/usar-instagram-solo-para-mensajes)


<a id="data"></a>
## 資料
上面的比較整理成 CSV（每個 App 一列：做法、支援平台、價格、私訊是否照常可用、美國評分數和確認日期）：[data/ios-reels-shorts-blockers.csv](data/ios-reels-shorts-blockers.csv)。評分數是當下的快照，每天都會變動；歡迎指正。


## 授權
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)：可自由使用。
