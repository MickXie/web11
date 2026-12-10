# 學生資訊管理系統

網頁程式設計 Exercise 11：用 Node.js + Express + MongoDB 做的學生資料 CRUD，前端是單頁 HTML，透過 fetch 呼叫 REST API。

## 功能

- 列出、新增、修改、刪除學生（姓名、年齡、年級）
- 刪除或修改時，ID 格式錯誤或找不到資料會回傳對應的錯誤訊息

## API

| 方法 | 路徑 | 說明 |
|---|---|---|
| GET | `/students` | 取得所有學生 |
| POST | `/students` | 新增學生，body：`{ name, age, grade }` |
| PUT | `/students/:id` | 修改學生 |
| DELETE | `/students/:id` | 刪除學生 |

## 執行

```bash
npm install
cp .env.example .env   # 填入自己的 MongoDB 連線字串
npm start              # http://localhost:3000
```

## 技術

Node.js · Express 5 · Mongoose 9 · MongoDB Atlas · dotenv
