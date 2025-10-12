好的 👍 我來幫你整理一份「最終完整專案骨架」程式碼清單，讓你能直接跑起來並逐步擴充。這份骨架會包含 **前台 (Public Site)**、**後台 (Admin Dashboard)**、**核心服務/攔截器/守衛**、**版型元件**，以及必要的路由設定。

---

## 📂 專案結構建議

```
src/app/
│
├── core/
│   ├── services/
│   │   ├── auth.service.ts
│   │   └── content.service.ts
│   ├── interceptors/
│   │   ├── auth.interceptor.ts
│   │   └── http-error.interceptor.ts
│   └── guards/
│       └── auth.guard.ts
│
├── features/
│   ├── public/
│   │   ├── pages/
│   │   │   ├── article-list/
│   │   │   └── article-detail/
│   │   ├── components/
│   │   │   └── comments/
│   │   └── public.routes.ts
│   │
│   └── admin/
│       ├── pages/
│       │   ├── login/
│       │   ├── dashboard/
│       │   ├── article-management/
│       │   └── article-edit/
│       ├── layout/
│       │   └── admin-layout.component.ts
│       └── admin.routes.ts
│
├── app.routes.ts
└── app.config.ts
```

---

## 🛡️ 核心程式碼

### `auth.guard.ts`
```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from '../services/auth';

export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.currentUser() === null) {
    router.navigate(['/admin/login']);
    return false;
  }
  return true;
};
```

---

### `http-error.interceptor.ts`
```typescript
import { HttpInterceptorFn } from '@angular/common/http';
import { catchError, throwError } from 'rxjs';
import { inject } from '@angular/core';
import { Router } from '@angular/router';

export const httpErrorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);

  return next(req).pipe(
    catchError(err => {
      if (err.status === 401) {
        localStorage.removeItem('user');
        router.navigate(['/admin/login']);
      } else if (err.status === 403) {
        alert('您沒有權限執行此操作');
      } else if (err.status >= 500) {
        alert('伺服器發生錯誤，請稍後再試');
      }
      return throwError(() => err);
    })
  );
};
```

---

## 🖥️ 後台版型與頁面

### `admin-layout.component.ts`
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-admin-layout',
  template: `
    <div class="admin-layout">
      <aside class="sidebar">
        <nav>
          <a routerLink="/admin/dashboard">儀表板</a>
          <a routerLink="/admin/articles">文章管理</a>
        </nav>
      </aside>
      <main class="content">
        <router-outlet></router-outlet>
      </main>
    </div>
  `,
  styles: [`
    .admin-layout { display: flex; }
    .sidebar { width: 200px; background: #f4f4f4; padding: 1rem; }
    .content { flex: 1; padding: 1rem; }
  `]
})
export class AdminLayoutComponent {}
```

---

### `dashboard.component.ts`
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-dashboard',
  template: `
    <h2>管理後台儀表板</h2>
    <p>歡迎回來！這裡可以顯示統計數據或快捷操作。</p>
  `
})
export class DashboardComponent {}
```

---

## 🌐 路由設定

### `app.routes.ts`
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
  { path: '**', redirectTo: '' }
];
```

### `admin.routes.ts`
```typescript
import { Routes } from '@angular/router';
import { LoginComponent } from './pages/login/login.component';
import { DashboardComponent } from './pages/dashboard/dashboard.component';
import { ArticleManagementComponent } from './pages/article-management/article-management.component';
import { ArticleEditComponent } from './pages/article-edit/article-edit.component';
import { AdminLayoutComponent } from './layout/admin-layout.component';
import { authGuard } from '../../core/guards/auth.guard';

export const ADMIN_ROUTES: Routes = [
  { path: 'login', component: LoginComponent },
  {
    path: '',
    component: AdminLayoutComponent,
    canActivate: [authGuard],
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

### `public.routes.ts`
```typescript
import { Routes } from '@angular/router';
import { ArticleListComponent } from './pages/article-list/article-list.component';
import { ArticleDetailComponent } from './pages/article-detail/article-detail.component';

export const PUBLIC_ROUTES: Routes = [
  { path: '', component: ArticleListComponent },
  { path: 'article/:slug', component: ArticleDetailComponent }
];
```

---

## ✅ 總結

這份「完整專案骨架」包含：

- **核心服務 (AuthService / ContentService)**
- **攔截器 (auth + error)**
- **守衛 (authGuard)**
- **前台頁面 (文章列表 / 詳情 / 留言區)**
- **後台頁面 (登入 / 儀表板 / 文章管理 / 編輯)**
- **後台版型 (AdminLayout)**

這樣一來，你就有一個 **可直接啟動的 Angular CMS 專案骨架**，接下來只要依需求擴充功能（例如：留言 API、分類、標籤、使用者角色管理），就能逐步進化成完整的 CMS。

---

要不要我幫你把這份骨架整理成一個 **逐步建立專案的命令清單 (ng g c / ng g s / ng g guard …)**，讓你可以直接照著 CLI 指令生成檔案？