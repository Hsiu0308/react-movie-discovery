# 🎬 React Movie Discovery 電影搜尋應用

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=Vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Appwrite](https://img.shields.io/badge/Appwrite-FD366E?style=for-the-badge&logo=appwrite&logoColor=white)

這是一個現代化、響應式的電影搜尋網站，讓使用者可以輕鬆瀏覽熱門電影、搜尋特定影片，並即時查看電影詳情。
本專案串接了 **TMDB API** 獲取全球電影資料，並結合 **Appwrite** 後端服務來分析與追蹤使用者的熱門搜尋趨勢。

## 🔗 線上展示 (Live Demo)
👉 **立即體驗：** [https://react-movie-discovery-ncvhxdi97-hensels-projects-5319021c.vercel.app/](https://react-movie-discovery-ncvhxdi97-hensels-projects-5319021c.vercel.app/)

## ✨ 核心功能 (Features)
* 🔍 **即時電影搜尋**：透過關鍵字快速查找最新的電影資訊。
* ⚡ **效能優化**：實作 **Debounce (防抖)** 機制，避免 API 過度請求，提升搜尋流暢度。
* 📈 **熱門搜尋趨勢**：整合 **Appwrite Database**，即時計算並顯示最常被搜尋的前五名電影。
* 📱 **響應式設計 (RWD)**：使用 Tailwind CSS 打造，完美支援桌機、平板與手機介面。
* 🎨 **優質使用者體驗**：包含 Loading 載入動畫、錯誤狀態處理與動態電影卡片展示。

## 🛠 技術堆疊 (Tech Stack)
* **前端框架：** React 19 + Vite
* **樣式設計：** Tailwind CSS
* **後端服務：** Appwrite (Database & SDK)
* **資料來源：** TMDB API (The Movie Database)
* **部署平台：** Vercel

## 📦 如何在本地執行 (Getting Started)

如果你想要在自己的電腦上執行此專案，請按照以下步驟操作：

### 1. 複製專案 (Clone)
```bash
git clone [https://github.com/Hsiu0308/react-movie-discovery.git](https://github.com/Hsiu0308/react-movie-discovery.git)
cd react-movie-discovery
```

### 2. 安裝套件 (Install)

```Bash
npm install
```

### 3. 設定環境變數 (.env)

請在專案根目錄建立一個 .env 檔案，並填入你自己的 API 金鑰：

```程式碼片段
VITE_TMDB_API_KEY=你的_TMDB_API_Key
VITE_APPWRITE_ENDPOINT=[https://sgp.cloud.appwrite.io/v1](https://sgp.cloud.appwrite.io/v1)
VITE_APPWRITE_PROJECT_ID=你的_Appwrite_Project_ID
```

### 4. 啟動開發伺服器 (Run)

```Bash
npm run dev
```

啟動後，請在瀏覽器打開 http://localhost:5173 即可看到畫面。

## 📂 專案結構 (Project Structure)

```
src/
├── components/      # UI 元件
│   ├── MovieCard.jsx  # 電影卡片元件
│   ├── Search.jsx     # 搜尋欄元件
│   └── Spinner.jsx    # 載入動畫元件
├── appwrite.js      # Appwrite 客戶端設定
├── App.jsx          # 主應用程式邏輯 (API 呼叫與狀態管理)
└── main.jsx         # 程式入口點
```
## 👤 Author

Created by Hensel Huang.
