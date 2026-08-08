# COSCUP 2026 — 我的議程口袋清單

依據我的興趣（LLM 應用、AI Agent 串接、公共議題應用、台灣本土新創），從 COSCUP x UbuCon Asia 2026 的 8/9（Day 2）議程中篩選出的精選清單 demo page。

## 🌐 GitHub Pages 網址

部署後即為：

```
https://jeanwang999.github.io/<repository-name>/
```

## 📁 內容

- `index.html` — 單一自包含的 demo 頁面（資料內嵌，無外部依賴）

## 🚀 發佈到 GitHub Pages 的方法

方法 A（用 GitHub CLI，最簡單）：
```bash
gh repo create <repository-name> --public --source=. --remote=origin --push
gh api repos/jeanwang999/<repository-name>/pages \
  -f 'source[branch]=main' -f 'source[path]=/' -X POST
```

方法 B（純 git + GitHub 網頁）：
1. 在 GitHub 建立新 repository（名稱例如 `coscup2026-demo`）
2. 回來執行：
```bash
git remote add origin https://github.com/jeanwang999/<repository-name>.git
git add .
git commit -m "Add COSCUP 2026 session picklist demo"
git push -u origin main
```
3. 到 GitHub → repository → **Settings → Pages**，將 **Source** 設為 `main` 分支的 `/` (root)，儲存。

## 資料來源

- https://coscup.org/2026/session?day=2026-08-09

> 這是由我個人依興趣挑選的議程清單，非 COSCUP 官方安排。
