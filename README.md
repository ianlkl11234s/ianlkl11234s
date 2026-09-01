# Hi, I'm Migu

Senior Data Analyst based in Taiwan.

我探索 GIS 與開放資料，從分散、格式各異的資料中辨識可驗證的訊號與脈絡；
透過資料處理、空間分析與互動視覺化，讓公共資訊能被看見、理解與探索。

當問題需要時，我也會嘗試資料與空間模型，驗證假設並擴展資料可以回答的問題。

我也將 AI 納入研究與開發流程，協助建立假設、串聯地理脈絡、交叉比對資料訊號，
並設計可被驗證的空間與情報分析。

I explore GIS and open data to surface verifiable signals and context.
Through data pipelines, spatial analysis, and interactive visualization,
I make public information explorable.

When useful, I prototype data and spatial models to test hypotheses
and extend what the data can answer.

I also use AI throughout research and development to form hypotheses,
connect geographic context, cross-check signals, and design verifiable
spatial and intelligence analysis.

## Focus / 關注領域

> **GIS · Open Data · Data Pipelines · Spatial Analysis · AI-assisted Intelligence · Data Visualization**
>
> 從資料處理與空間模型，到可驗證的情報分析與互動視覺化。
>
> From data pipelines and spatial models to verifiable intelligence analysis and interactive visualization.

---

## Mini Taiwan 系列 / Taiwan Open Data Products

從一個學習專案開始，逐步發展成一組從資料收集、分析到視覺化的台灣開放資料作品。

Starting as a learning project, this has grown into a collection of Taiwan open-data work spanning collection, analysis, and visualization.

[![Mini Taiwan Pulse: an overview of Taiwan's live movement and infrastructure](https://raw.githubusercontent.com/ianlkl11234s/mini-taiwan-pulse/master/docs/images/all-layers-facilities.png)](https://mini-taiwan-pulse.itsmigu.com)

### [mini-taiwan-pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse)

在同一張地圖上，可以看見公車如何穿過城市、船舶駛向哪裡、航班如何飛越台灣；也能把農田、水庫、實價登錄、基礎建設、衛星雲圖與警報放在同一個視野中。

這不是把圖層堆在一起而已。Mini Taiwan Pulse 持續整理與整合不同來源、不同更新頻率的資料，將官方共機活動區（非精確航跡）、CWA 氣象衛星影像與事件資料放進可回放的時間脈絡，拼出可再查證的情勢線索，幫助理解台灣此刻正在發生什麼事。Monitor 體驗仍在持續開發與驗證中。

On one map, see buses moving through cities, vessels crossing surrounding waters, and flights passing over Taiwan—then layer in farmland, reservoirs, property transactions, infrastructure, weather-satellite imagery, and alerts.

Mini Taiwan Pulse continuously brings together heterogeneous sources with different update cycles. It places official PLA activity areas—not precise flight tracks—CWA weather-satellite imagery, and event data in a replayable temporal context to form traceable situation leads for understanding what is happening across Taiwan. The Monitor experience is still being developed and validated.

### [mini-taiwan-learning-project](https://github.com/ianlkl11234s/mini-taiwan-learning-project)

把日期與時間往前推進，就能在地圖上看見列車如何沿著台灣鐵路網前行：從站點出發、穿過路線，抵達下一站。

它以真實時刻表驅動列車位置模擬，結合路線、城市與時間篩選，以及 2D／3D 地圖、列車跟隨與趨勢圖，讓原本靜態的時刻表變成可重播、可探索的鐵路運行畫面。

Move the date and clock forward to see trains travel across Taiwan's rail network—from one station, along a route, to the next.

The project uses real timetables to simulate train positions, with route, city, and time filters, 2D/3D map views, train following, and trend charts. It turns a static schedule into an explorable, replayable view of rail operations.

### [mini-taiwan-info](https://github.com/ianlkl11234s/mini-taiwan-info)

從一個主題出發，先看它在全台 22 個縣市如何分布，再點進單一縣市，理解數字背後的在地差異。

這是一個把縣市開放資料整理成比較脈絡的互動儀錶板；它讓使用者不只查一筆資料，而能在全台尺度與地方尺度之間來回探索。

Start with a topic, see how it is distributed across Taiwan's 22 cities and counties, then drill into one place to understand the local variation behind the numbers.

This interactive dashboard organizes city and county open data into a comparative context, moving between nationwide patterns and local detail rather than treating every dataset as an isolated lookup.

## 單主題視覺化 / Focused Visualizations

從單一資料源出發，探索資料的結構、動態與視覺敘事可能。

Each project starts with a focused data source and explores its structure, movement, and visual storytelling potential.

### [flight-arc-graph](https://github.com/ianlkl11234s/flight-arc-graph)

一條條航線從機場升起、交會、離開，把原本看不見的空中移動畫成一張會流動的圖。

專案以 138 座機場與 41,766 筆航班軌跡為素材，從真實飛行資料中尋找航網結構與移動節奏，並將它們轉化為生成式視覺化。

Routes rise from airports, intersect, and fade away, turning otherwise invisible movement through the air into a flowing map.

Using 41,766 trajectories across 138 airports, the project looks for structure and rhythm in real flight data and translates them into a generative visualization.

### [tw-ship-viz](https://github.com/ianlkl11234s/tw-ship-viz)

從台灣海岸向外看，AIS 訊號讓海面上的船舶不再只是看不見的航線，而是持續變動的移動網絡。

專案聚焦台灣周邊海域的船舶動態，將位置資料轉為能夠閱讀、比較與探索的海上視覺脈絡。

Looking outward from Taiwan's coast, AIS signals turn unseen routes at sea into a changing network of vessel movement.

The project focuses on vessel dynamics around Taiwan, transforming position data into a maritime context that can be read, compared, and explored.

### [satellite-arc](https://github.com/ianlkl11234s/satellite-arc)

抬頭看天空時，地圖上的軌道也在移動：衛星繞行、交錯，並在地球與太陽系的尺度上展開。

它在瀏覽器中即時計算約 67,000 筆 TLE 軌道資料，結合 3D 衛星追蹤與太陽系模擬，讓龐大的軌道資料成為可探索的空間畫面。

Look up at the sky and the orbits on the map move too: satellites circle, intersect, and unfold across Earth and the solar system.

The project calculates roughly 67,000 TLEs in the browser, combining 3D satellite tracking with solar-system simulation to make orbital data spatially explorable.

### [taiwan-weather-timelapse](https://github.com/ianlkl11234s/taiwan-weather-timelapse)

把時間軸拉過去，一個月的溫度、濕度與氣壓變化便在台灣上空推進，讓天氣不只是一個瞬間數值。

專案將網格化氣象資料整理成可播放的時間序列，幫助觀察不同氣象要素如何在時間與空間中一起變化。

Scrub through time and a month of temperature, humidity, and pressure shifts across Taiwan, making weather more than a single momentary reading.

The project turns gridded weather data into a playable time series for observing how multiple atmospheric variables change together through time and space.

## GIS 基礎設施 / GIS Infrastructure

### [gis-data-collectors](https://github.com/ianlkl11234s/gis-data-collectors)

地圖上的即時畫面，從來不是一個 API 回應就能完成；它需要持續收集、整理、保存與檢查不同格式的資料。

這組資料管線將 TDX、AIS、CWA 與 OpenSky 等即時與地理資料持續寫入 Supabase 與 S3，為上層的回放、空間分析與互動視覺化建立可追溯的資料基礎。

The live view on a map is never just one API response. It depends on continuously collecting, normalizing, storing, and checking data in many formats.

These pipelines ingest real-time and geospatial data from sources including TDX, AIS, CWA, and OpenSky into Supabase and S3, creating a traceable foundation for replay, spatial analysis, and interactive visualization.

## AI Automation 探索 / AI Automation Experiments

每個專案都讓 AI-assisted 與 agentic workflows 參與研究、分析、設計與開發；
我負責界定問題、選擇資料來源、驗證結果與產品判斷。

Every project uses AI-assisted and agentic workflows across research, analysis, design, and development.
I remain responsible for problem framing, source selection, result validation, and product decisions.

### [dev-orchestrator](https://github.com/ianlkl11234s/dev-orchestrator)

當多個資料專案同時推進時，真正困難的不只是寫程式，而是讓每個環境、服務與工作上下文都能被有秩序地接續。

這是一個管理本地多專案開發環境並整合 Claude MCP 的實驗，探索如何讓 AI agent 在清楚的工具邊界與專案脈絡中協助開發工作。

When several data projects move forward at once, the challenge is not only writing code—it is keeping environments, services, and working context coherent.

This experiment manages local multi-project development environments with Claude MCP integration, exploring how AI agents can assist development within clear tool boundaries and project context.

---

Reach me — ianlk11234s@gmail.com
