<html>
<body>
<!--StartFragment--><html><head></head><body><div><div></div><div><div><p><span>以下整理 </span><span><span>NestJS </span><span>專案從零建立、安裝依賴、開發啟動、正式打包及執行</span></span> <span>的常用指令，使用 </span><span>Node.js </span><span>22 </span><span>+ </span><span>npm。</span></p><h2><span>1. </span><span>安裝 </span><span>NestJS </span><span>CLI</span></h2><p><span>全域安裝：</span></p><div><div><pre dir="ltr"><code>npm install -g @nestjs/cli</code></pre></div></div><p><span>確認版本：</span></p><div><div><pre dir="ltr"><code>nest --version</code></pre></div></div><p><span>也可以不全域安裝，直接使用 </span><code><span>npx </span><span>@nestjs/cli</span></code><span>。</span></p><h2><span>2. </span><span>建立 </span><span>NestJS </span><span>專案</span></h2><p><span>在 </span><code><span>angular</span></code> <span>根目錄執行：</span></p><div><div><pre dir="ltr"><code>nest new backend --package-manager npm --skip-git</code></pre></div></div><p><span>這個指令會建立新的 </span><code><span>backend</span></code> <span>資料夾，所以適用於</span><span><span>尚未存在 </span><span>backend </span><span>專案</span></span><span>的情況。</span></p><p><span>如果資料夾已存在且包含 </span><code><span>package.json</span></code><span>，不要直接覆蓋；應先備份或合併現有設定。</span></p><h2><span>3. </span><span>安裝專案依賴</span></h2><div><div><pre dir="ltr"><code>cd backend
npm install</code></pre></div></div><p><span>安裝完成後，會產生或更新：</span></p><div><div><pre dir="ltr"><code>backend/
├── node_modules/
├── package.json
├── package-lock.json
├── nest-cli.json
├── tsconfig.json
└── src/
    ├── main.ts
    ├── app.module.ts
    ├── app.controller.ts
    └── app.service.ts</code></pre></div></div><h2><span>4. </span><span>啟動與打包指令</span></h2><div>
指令 | 功能 | 使用情境
-- | -- | --
npm start | 啟動 NestJS | 一般執行
npm run start:dev | 監聽程式碼變更、自動重新啟動 | 本機開發
npm run start:debug | 啟動 Debug 模式 | 除錯
npm run build | 編譯 TypeScript 成 JavaScript | 正式打包
npm run start:prod | 執行編譯後的程式 | 正式環境
npm test | 執行單元測試 | 測試
npm run test:e2e | 執行端對端測試 | API 整合測試

</div><h3><span>開發環境</span></h3><div><div><pre dir="ltr"><code>npm run start:dev</code></pre></div></div><p><span>預設服務位置：</span></p><p><span><span><a href="http://localhost:3000/"><span><span>http://localhost:3000</span></span><span></span></a></span></span></p><h3><span>正式環境</span></h3><p><span>先編譯：</span></p><div><div><pre dir="ltr"><code>npm run build</code></pre></div></div><p><span>通常會產生：</span></p><div><div><pre dir="ltr"><code>dist/
└── main.js</code></pre></div></div><p><span>執行正式版本：</span></p><div><div><pre dir="ltr"><code>npm run start:prod</code></pre></div></div><p><code><span>start:prod</span></code> <span>預設相當於：</span></p><div><div><pre dir="ltr"><code>node dist/main.js</code></pre></div></div><p><span>實際輸出路徑以專案的 </span><span>TypeScript </span><span>編譯設定為準。</span></p><h2><span>5. </span><span>常見 </span><span>NestJS </span><span>CLI </span><span>指令</span></h2><div><div><pre dir="ltr"><code># 建立 Module
nest generate module users

# 建立 Controller
nest generate controller users

# 建立 Service
nest generate service users

# 一次建立 CRUD Resource
nest generate resource users</code></pre></div></div><p><span>可以縮寫為：</span></p><div><div><pre dir="ltr"><code>nest g mo users
nest g co users
nest g s users
nest g resource users</code></pre></div></div><h2><span>6. </span><span>正式部署時需要哪些檔案？</span></h2><p><span>一般 </span><span>Node.js </span><span>部署至少需要：</span></p><div><div><pre dir="ltr"><code>backend/
├── dist/
├── package.json
├── package-lock.json
└── node_modules/</code></pre></div></div><p><span>如果是部署到新環境，通常不需要複製本機 </span><code><span>node_modules</span></code><span>，而是重新安裝正式依賴：</span></p><div><div><pre dir="ltr"><code>npm ci --omit=dev
npm run start:prod</code></pre></div></div><p><span>注意：</span><code><span>npm </span><span>ci</span></code> <span>需要有效的 </span><code><span>package-lock.json</span></code><span>；建置階段仍需先安裝 </span><span>TypeScript </span><span>等開發依賴，完成編譯後再準備正式環境依賴。</span></p><div></div><h2><span>7. </span><span>最常用的完整流程</span></h2><div><p><span>第一次建立專案</span></p><div><div><pre dir="ltr"><code>npm install -g @nestjs/cli
nest new backend --package-manager npm --skip-git
cd backend</code></pre></div></div><div></div><p><span>平常開發</span></p><div><div><pre dir="ltr"><code>npm install
npm run start:dev</code></pre></div></div><div></div><p><span>正式打包與執行</span></p><div><div><pre dir="ltr"><code>npm run build
npm run start:prod</code></pre></div></div></div><p><span>對你目前已成功啟動的 </span><code><span>angular/backend</span></code><span>，</span><span><span>直接從「平常開發」開始即可，不需要重新執行 </span><code><span>nest </span><span>new</span></code><span>。</span></span></p></div></div></div></body></html><!--EndFragment-->
</body>
</html>以下整理 NestJS 專案從零建立、安裝依賴、開發啟動、正式打包及執行 的常用指令，使用 Node.js 22 + npm。

## 1. 安裝 NestJS CLI

全域安裝：

```
npm install -g @nestjs/cli
```

確認版本：

```
nest --version
```

也可以不全域安裝，直接使用 `npx @nestjs/cli`。

## 2. 建立 NestJS 專案

在 `angular` 根目錄執行：

```
nest new backend --package-manager npm --skip-git
```

這個指令會建立新的 `backend` 資料夾，所以適用於尚未存在 backend 專案的情況。

如果資料夾已存在且包含 `package.json`，不要直接覆蓋；應先備份或合併現有設定。

## 3. 安裝專案依賴

```
cd backend
npm install
```

安裝完成後，會產生或更新：

```
backend/
├── node_modules/
├── package.json
├── package-lock.json
├── nest-cli.json
├── tsconfig.json
└── src/
    ├── main.ts
    ├── app.module.ts
    ├── app.controller.ts
    └── app.service.ts
```

## 4. 啟動與打包指令

| 指令                    | 功能                         | 使用情境     |
| --------------------- | -------------------------- | -------- |
| `npm start`           | 啟動 NestJS                  | 一般執行     |
| `npm run start:dev`   | 監聽程式碼變更、自動重新啟動             | 本機開發     |
| `npm run start:debug` | 啟動 Debug 模式                | 除錯       |
| `npm run build`       | 編譯 TypeScript 成 JavaScript | 正式打包     |
| `npm run start:prod`  | 執行編譯後的程式                   | 正式環境     |
| `npm test`            | 執行單元測試                     | 測試       |
| `npm run test:e2e`    | 執行端對端測試                    | API 整合測試 |

### 開發環境

```
npm run start:dev
```

預設服務位置：

[http://localhost:3000/](http://localhost:3000)

### 正式環境

先編譯：

```
npm run build
```

通常會產生：

```
dist/
└── main.js
```

執行正式版本：

```
npm run start:prod
```

`start:prod` 預設相當於：

```
node dist/main.js
```

實際輸出路徑以專案的 TypeScript 編譯設定為準。

## 5. 常見 NestJS CLI 指令

```
# 建立 Module
nest generate module users

# 建立 Controller
nest generate controller users

# 建立 Service
nest generate service users

# 一次建立 CRUD Resource
nest generate resource users
```

可以縮寫為：

```
nest g mo users
nest g co users
nest g s users
nest g resource users
```

## 6. 正式部署時需要哪些檔案？

一般 Node.js 部署至少需要：

```
backend/
├── dist/
├── package.json
├── package-lock.json
└── node_modules/
```

如果是部署到新環境，通常不需要複製本機 `node_modules`，而是重新安裝正式依賴：

```
npm ci --omit=dev
npm run start:prod
```

注意：`npm ci` 需要有效的 `package-lock.json`；建置階段仍需先安裝 TypeScript 等開發依賴，完成編譯後再準備正式環境依賴。

## 7. 最常用的完整流程

第一次建立專案

```
npm install -g @nestjs/cli
nest new backend --package-manager npm --skip-git
cd backend
```

平常開發

```
npm install
npm run start:dev
```

正式打包與執行

```
npm run build
npm run start:prod
```

對你目前已成功啟動的 `angular/backend`，直接從「平常開發」開始即可，不需要重新執行 `nest new`。


