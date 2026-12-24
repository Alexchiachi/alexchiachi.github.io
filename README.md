# alexchiachi.github.io

這個倉庫只放轉址頁：把舊網址 `https://alexchiachi.github.io/happy/…` 導到 https://daoissimple.com/ 的同一頁。

網站原始碼在私人倉庫 `Alexchiachi/happy`。2026-11-30 起網站改由 Cloudflare（daoissimple.com）提供；
happy 轉為私人後，免費方案不能再用它的 GitHub Pages，所以舊網址的轉址頁改放在這個公開的帳號主站倉庫。

- `happy/`：每個舊頁面一個轉址小檔，canonical 指向新網址，導向時保留 `?查詢字串` 與 `#錨點`，沒有 JS 時用 meta refresh。
- `Dao-Is-Simple-The-Open-System-Series-/`、`happytable-digital/`：兩個已下架舊站的轉址（2026-12-24 手寫）。那兩個倉庫轉為私人後，舊網址才會由這裡接手。
- `dao-finance-108/`：首頁與 108 講各一頁，導到 https://finance.daoissimple.com/ 的同一講。
- `404.html`：其他舊網址（圖片、PDF、打錯的網址）依路徑導到新網站同一個位置（去掉 `/happy/` 與 `.html`）。
- `index.html`：帳號首頁 `alexchiachi.github.io/` 導到 daoissimple.com。

這裡的檔案由 happy 的 `tools/build_site.sh redirect`（`tools/build_redirect_pages.py`）產生，2026-12-14 產出一次後就不必再更新：
切換後新增的頁面從來沒有舊網址。**不要把任何原始碼、文件或內部資料放進這個倉庫，它是公開的。**

轉址至少保留到 2027-12（Google 建議網站搬家後轉址保留一年以上）。
