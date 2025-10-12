一個完整的 CMS 通常包含兩大部分：

1.  **公開網站 (Public Site)**：給一般訪客瀏覽內容的介面，例如部落格文章列表、文章內頁等。
2.  **後台管理 (Admin Dashboard)**：給管理員或編輯登入後，進行內容建立、修改、刪除 (CRUD) 的操作介面。

這個專案將會深度應用到路由、表單、狀態管理、使用者認證與效能優化。我們將完全採用最新的 Angular 特性來打造這個現代化的 CMS。

-----

### **專案目標：打造一個基於 Angular v20+ 的現代化內容管理系統**

**核心功能**：

  * **公開網站**：文章列表、文章詳情頁。
  * **後台管理**：
      * 使用者登入/登出。
      * 受保護的儀表板。
      * 文章管理 (列表、新增、編輯、刪除)。
      * 富文本編輯器 (Rich Text Editor) 整合。

### **前期準備 (Prerequisites)**

  * **最新版 Angular CLI**：`npm install -g @angular/cli`
  * **模擬後端 API**：強烈建議使用 `json-server`。你可以建立一個更複雜的 `db.json` 來模擬 `articles` 和 `users` 兩個資源。
    ```json
    {
      "articles": [
        { "id": 1, "title": "Angular Signals 深入解析", "slug": "angular-signals-deep-dive", "content": "<p>...", "author": "Admin", "status": "published" }
      ],
      "users": [
        { "id": 1, "email": "admin@example.com", "password": "password", "role": "admin" }
      ]
    }
    ```
    執行 `json-server --watch db.json` 來啟動 API 伺服器。

-----

### **Phase 1：專案初始化與核心架構 (Initialization & Core Architecture)**

此階段目標是建立一個清晰、可擴展的專案結構，並完成認證基礎。

#### **步驟 1：建立專案**

```bash
ng new angular-cms --routing --style=scss
```

#### **步驟 2：規劃資料夾結構與延遲載入路由**

為了區分公開網站和後台，我們採用「功能模組」的資料夾結構，並使用延遲載入 (Lazy Loading) 來優化效能。

1.  **建立功能資料夾**：
      * `src/app/features/public`
      * `src/app/features/admin`
2.  **設定主路由 (`app.routes.ts`)**：設定延遲載入，當使用者訪問特定路徑時，才去載入對應的功能模組。
    ```typescript
    import { Routes } from '@angular/router';

    export const routes: Routes = [
      {
        path: 'admin',
        loadChildren: () => import('./features/admin/admin.routes').then(m => m.ADMIN_ROUTES)
      },
      {
        path: '',
        loadChildren: () => import('./features/public/public.routes').then(m => m.PUBLIC_ROUTES)
      },
      { path: '**', redirectTo: '' } // 404 頁面可以之後再加
    ];
    ```
    你需要分別在 `admin` 和 `public` 資料夾下建立 `admin.routes.ts` 和 `public.routes.ts` 檔案。

#### **步驟 3：建立核心服務與認證基礎**

1.  **`AuthService`**：`ng g s core/services/auth`
      * 管理使用者登入、登出邏輯。
      * 使用 `signal` 來存放當前使用者狀態和 JWT Token。
    <!-- end list -->
    ```typescript
    currentUser = signal<User | null | undefined>(undefined); // undefined: 初始狀態, null: 未登入
    ```
2.  **`ContentService`**：`ng g s core/services/content`
      * 負責所有與文章內容相關的 API 請求 (CRUD)。
3.  **設定 `HttpClient` 與認證攔截器**
      * 在 `app.config.ts` 中 `provideHttpClient(withInterceptors([authInterceptor]))`。
      * 建立 `authInterceptor` (`ng g interceptor core/interceptors/auth`)，它會自動在每個送出的請求 Header 中夾帶 JWT Token。

-----

### **Phase 2：公開網站實作 (Public-Facing Site Implementation)**

此階段目標是完成使用者看得到的網站介面。

#### **步驟 4：文章列表頁**

1.  **建立元件**：`ng g c features/public/pages/article-list`
2.  **設定路由** (`public.routes.ts`): `{ path: '', component: ArticleListComponent }`
3.  **獲取與顯示資料**：
      * 在 `ArticleListComponent` 中注入 `ContentService`。
      * 使用 `toSignal` 將 `contentService.getArticles()` 的 `Observable` 轉換為 `signal`。
      * 在範本中，使用 `@for` 迴圈顯示文章列表，並透過 `[routerLink]` 連接到文章詳情頁。

#### **步驟 5：文章詳情頁**

1.  **建立元件**：`ng g c features/public/pages/article-detail`
2.  **設定路由** (`public.routes.ts`): `{ path: 'article/:slug', component: ArticleDetailComponent }`
3.  **獲取路由參數**：注入 `ActivatedRoute`，取得文章的 `slug`。
4.  **顯示內容**：呼叫 `ContentService` 取得單一文章資料。如果文章內容包含 HTML，你需要使用 `[innerHTML]` 來渲染，並搭配 Angular 的 `DomSanitizer` 來避免 XSS 攻擊。

#### **步驟 6：使用 `@defer` 優化效能**

文章下方通常有留言區或相關推薦文章，這些都不是首要內容。我們使用 `@defer` 來延遲載入它們。

1.  **建立 `CommentsComponent`**：`ng g c features/public/components/comments`
2.  **在 `ArticleDetailComponent` 中使用**：
    ```html
    <div [innerHTML]="sanitizedContent"></div>

    <hr>

    @defer (on viewport) {
      <app-comments [articleId]="article().id"></app-comments>
    } @placeholder {
      <p>留言區塊載入中...</p>
    }
    ```

-----

### **Phase 3：後台管理系統實作 (Admin Dashboard Implementation)**

此階段是 CMS 的核心，包含登入、權限控制與內容管理。

#### **步驟 7：登入頁與路由守衛**

1.  **建立 `LoginComponent`**：`ng g c features/admin/pages/login`
2.  **建立路由守衛 (AuthGuard)**：`ng g guard core/guards/auth`
      * 守衛邏輯：注入 `AuthService` 和 `Router`。如果 `authService.currentUser()` 是 `null` (未登入)，則導向 `/login` 頁面並回傳 `false`。
3.  **設定後台路由 (`admin.routes.ts`)**：
    ```typescript
    export const ADMIN_ROUTES: Routes = [
      { path: 'login', component: LoginComponent },
      {
        path: '',
        canActivate: [authGuard], // 保護所有子路由
        component: AdminLayoutComponent, // 使用一個共用的後台版型
        children: [
          { path: 'dashboard', component: DashboardComponent },
          { path: 'articles', component: ArticleManagementComponent },
          { path: 'articles/new', component: ArticleEditComponent },
          { path: 'articles/edit/:id', component: ArticleEditComponent },
          { path: '', redirectTo: 'dashboard', pathMatch: 'full' }
        ]
      }
    ];
    ```

#### **步驟 8：文章管理列表**

1.  **建立 `ArticleManagementComponent`**。
2.  從 `ContentService` 獲取所有文章 (包含草稿)。
3.  使用 `@for` 渲染成一個 HTML `<table>`，每行包含「編輯」、「刪除」按鈕。

#### **步驟 9：文章新增/編輯表單 (Reactive Forms)**

這是最複雜也最關鍵的部分。

1.  **建立 `ArticleEditComponent`**。
2.  **整合富文本編輯器**：
      * 安裝一個函式庫，例如 `ngx-quill` 或 `tinymce-angular`。
      * `npm install ngx-quill`
3.  **建立響應式表單 (Reactive Forms)**：
      * 注入 `FormBuilder` 來建立 `FormGroup`。
      * 表單欄位包含：`title` (text input), `content` (Quill editor), `status` (select dropdown)。
      * 設定驗證器，例如 `Validators.required`。
    <!-- end list -->
    ```typescript
    articleForm = this.fb.group({
      title: ['', [Validators.required, Validators.minLength(5)]],
      content: ['', Validators.required],
      status: ['draft', Validators.required]
    });
    ```
4.  **處理編輯模式**：在 `ngOnInit` 中，檢查路由是否有 `id`。如果有，就呼叫 `ContentService` 取得文章資料，並用 `patchValue` 填入表單。
5.  **處理表單提交**：根據是新增還是編輯，呼叫 `ContentService` 中對應的 `createArticle()` 或 `updateArticle()` 方法。

-----

### **Phase 4：進階功能與 Production-Ready 優化**

#### **步驟 10：全域狀態管理 (Signals in Service)**

`AuthService` 中的 `currentUser` signal 就是一個輕量級的全域狀態。任何元件都可以注入 `AuthService` 並讀取這個 signal 來改變自己的顯示。

  * **`HeaderComponent`**：
    ```typescript
    authService = inject(AuthService);
    currentUser = this.authService.currentUser;
    // 範本中
    @if (currentUser()) {
      <span>歡迎, {{ currentUser()?.email }}</span>
      <button (click)="logout()">登出</button>
    } @else {
      <a routerLink="/admin/login">登入</a>
    }
    ```

#### **步驟 11：全域錯誤處理**

建立一個 `HttpErrorInterceptor` 來攔截所有 HTTP 錯誤。

  * 如果收到 `401 Unauthorized`，表示 token 失效，應自動登出並導向登入頁。
  * 如果收到 `403 Forbidden`，表示無權限，可以顯示提示訊息。
  * 如果收到 `500` 系列錯誤，可以顯示一個通用的錯誤提示。

#### **步驟 12：最終建置**

完成所有功能後，執行 `ng build`。它會將你的應用程式編譯打包到 `dist/` 目錄，這些檔案就可以被部署到任何網頁伺服器上了。

-----

### **結論**

遵循以上步驟，你將能打造出一個功能完整、結構清晰、效能優異的現代化 CMS。這個專案不僅讓你實踐了 Angular 的所有最新特性——從 Signals 到新的控制流，再到延遲載入——更讓你掌握了開發真實世界複雜應用程式所需的架構思維與最佳實踐。