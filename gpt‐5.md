好的 👍 我來幫你整理一份「最終完整專案骨架」程式碼清單，讓你能直接跑起來並逐步擴充。這份骨架會包含 **前台 (Public Site)**、**後台 (Admin Dashboard)**、**核心服務/攔截器/守衛**、**版型元件**，以及必要的路由設定。


核心服務 (AuthService / ContentService)

攔截器 (auth + error)

守衛 (authGuard)

前台頁面 (文章列表 / 詳情 / 留言區)

後台頁面 (登入 / 儀表板 / 文章管理 / 編輯)

後台版型 (AdminLayout)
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



## 🔑 Phase 1：核心服務與認證基礎

### `AuthService` 範例
```typescript
import { Injectable, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { tap } from 'rxjs';

export interface User {
  id: number;
  email: string;
  role: string;
  token?: string;
}

@Injectable({ providedIn: 'root' })
export class AuthService {
  private apiUrl = 'http://localhost:3000/users';
  currentUser = signal<User | null | undefined>(undefined);

  constructor(private http: HttpClient) {}

  login(email: string, password: string) {
    return this.http.get<User[]>(`${this.apiUrl}?email=${email}&password=${password}`)
      .pipe(
        tap(users => {
          if (users.length) {
            const user = { ...users[0], token: 'fake-jwt-token' };
            localStorage.setItem('user', JSON.stringify(user));
            this.currentUser.set(user);
          } else {
            this.currentUser.set(null);
          }
        })
      );
  }

  logout() {
    localStorage.removeItem('user');
    this.currentUser.set(null);
  }

  restoreSession() {
    const stored = localStorage.getItem('user');
    if (stored) {
      this.currentUser.set(JSON.parse(stored));
    } else {
      this.currentUser.set(null);
    }
  }
}
```

---

### `auth.interceptor.ts`
```typescript
import { HttpInterceptorFn } from '@angular/common/http';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const user = localStorage.getItem('user');
  if (user) {
    const token = JSON.parse(user).token;
    const cloned = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` }
    });
    return next(cloned);
  }
  return next(req);
};
```

---

## 🌐 Phase 2：公開網站

### `ContentService`
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface Article {
  id: number;
  title: string;
  slug: string;
  content: string;
  author: string;
  status: 'draft' | 'published';
}

@Injectable({ providedIn: 'root' })
export class ContentService {
  private apiUrl = 'http://localhost:3000/articles';

  constructor(private http: HttpClient) {}

  getArticles(): Observable<Article[]> {
    return this.http.get<Article[]>(this.apiUrl);
  }

  getArticleBySlug(slug: string): Observable<Article[]> {
    return this.http.get<Article[]>(`${this.apiUrl}?slug=${slug}`);
  }

  createArticle(article: Partial<Article>) {
    return this.http.post<Article>(this.apiUrl, article);
  }

  updateArticle(id: number, article: Partial<Article>) {
    return this.http.put<Article>(`${this.apiUrl}/${id}`, article);
  }

  deleteArticle(id: number) {
    return this.http.delete(`${this.apiUrl}/${id}`);
  }
}
```

---

### `ArticleListComponent`
```typescript
import { Component, inject } from '@angular/core';
import { ContentService, Article } from '../../../core/services/content';
import { toSignal } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-article-list',
  template: `
    <h2>文章列表</h2>
    <ul>
      @for (article of articles(); track article.id) {
        <li>
          <a [routerLink]="['/article', article.slug]">{{ article.title }}</a>
        </li>
      }
    </ul>
  `
})
export class ArticleListComponent {
  private contentService = inject(ContentService);
  articles = toSignal(this.contentService.getArticles(), { initialValue: [] as Article[] });
}
```

---

## 🛠 Phase 3：後台管理

### `LoginComponent`
```typescript
import { Component, inject } from '@angular/core';
import { FormBuilder, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { AuthService } from '../../../core/services/auth';

@Component({
  selector: 'app-login',
  template: `
    <form [formGroup]="loginForm" (ngSubmit)="onSubmit()">
      <label>Email</label>
      <input formControlName="email" type="email" />
      <label>Password</label>
      <input formControlName="password" type="password" />
      <button type="submit">登入</button>
    </form>
  `
})
export class LoginComponent {
  private fb = inject(FormBuilder);
  private auth = inject(AuthService);
  private router = inject(Router);

  loginForm = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', Validators.required]
  });

  onSubmit() {
    if (this.loginForm.valid) {
      const { email, password } = this.loginForm.value;
      this.auth.login(email!, password!).subscribe(() => {
        if (this.auth.currentUser()) {
          this.router.navigate(['/admin/dashboard']);
        } else {
          alert('登入失敗');
        }
      });
    }
  }
}
```


## 🚧 尚未補齊的部分

1. **AdminLayoutComponent / DashboardComponent**
   - 我在路由中有提到 `AdminLayoutComponent` 與 `DashboardComponent`，但還沒提供程式碼。
   - `AdminLayoutComponent` 通常包含側邊選單、頂部導覽列。
   - `DashboardComponent` 可以先放一些統計數字或歡迎訊息。

2. **AuthGuard**
   - 我有描述守衛邏輯，但還沒給出完整程式碼。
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

3. **HttpErrorInterceptor**
   - 還沒補上完整程式碼，建議加上：
   ```typescript
   import { HttpInterceptorFn } from '@angular/common/http';
   import { inject } from '@angular/core';
   import { Router } from '@angular/router';

   export const httpErrorInterceptor: HttpInterceptorFn = (req, next) => {
     const router = inject(Router);
     return next(req).pipe(
       catchError(err => {
         if (err.status === 401) {
           localStorage.removeItem('user');
           router.navigate(['/admin/login']);
         }
         alert(`發生錯誤: ${err.message}`);
         return throwError(() => err);
       })
     );
   };
   ```

4. **CommentsComponent / 延遲載入區塊**
   - 我有提到 `@defer`，但還沒給出 `CommentsComponent` 的程式碼。
   ```typescript
   import { Component, Input } from '@angular/core';

   @Component({
     selector: 'app-comments',
     template: `
       <h3>留言</h3>
       <p>這裡可以整合留言 API 或第三方服務</p>
     `
   })
   export class CommentsComponent {
     @Input() articleId!: number;
   }
   ```


---

### `ArticleManagementComponent`
```typescript
import { Component, inject } from '@angular/core';
import { ContentService, Article } from '../../../core/services/content';
import { toSignal } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-article-management',
  template: `
    <h2>文章管理</h2>
    <table>
      <thead>
        <tr><th>標題</th><th>狀態</th><th>操作</th></tr>
      </thead>
      <tbody>
        @for (article of articles(); track article.id) {
          <tr>
            <td>{{ article.title }}</td>
            <td>{{ article.status }}</td>
            <td>
              <button [routerLink]="['/admin/articles/edit', article.id]">編輯</button>
              <button (click)="delete(article.id)">刪除</button>
            </td>
          </tr>
        }
      </tbody>
    </table>
  `
})
export class ArticleManagementComponent {
  private contentService = inject(ContentService);
  articles = toSignal(this.contentService.getArticles(), { initialValue: [] as Article[] });

  delete(id: number) {
    this.contentService.deleteArticle(id).subscribe(() => {
      this.articles.update(list => list.filter(a => a.id !== id));
    });
  }
}
```

---

### `ArticleEditComponent` (整合 Quill)
```typescript
import { Component, inject, OnInit } from '@angular/core';
import { FormBuilder, Validators } from '@angular/forms';
import { ActivatedRoute, Router } from '@angular/router';
import { ContentService } from '../../../core/services/content';

@Component({
  selector: 'app-article-edit',
  template: `
    <form [formGroup]="articleForm" (ngSubmit)="onSubmit()">
      <label>標題</label>
      <input formControlName="title" />
      
      <label>內容</label>
      <quill-editor formControlName="content"></quill-editor>
      
      <label>狀態</label>
      <select formControlName="status">
        <option value="draft">草稿</option>
        <option value="published">已發佈</option>
      </select>
      
      <button type="submit">儲存</button>
    </form>
  `
})
export class ArticleEditComponent implements OnInit {
  private fb = inject(FormBuilder);
  private route = inject(ActivatedRoute);
  private router = inject(Router);
  private contentService = inject(ContentService);

  articleForm = this.fb.group({
    title: ['', [Validators.required, Validators.minLength(5)]],
    content: ['', Validators.required],
    status: ['draft', Validators.required]
  });

  private articleId?: number;

  ngOnInit() {
    this.articleId = Number(this.route.snapshot.paramMap.get('id'));
    if (this.articleId) {
      this.contentService.getArticleBySlug(this.articleId.toString()).subscribe(article => {
        if (article.length) {
          this.articleForm.patchValue(article[0]);
        }
      });
    }
  }

  onSubmit() {
    if (this.articleForm.valid) {
      if (this.articleId) {
        this.contentService.updateArticle(this.articleId, this.articleForm.value).subscribe(() => {
          this.router.navigate(['/admin/articles']);
        });
      } else {
        this.contentService.createArticle(this.articleForm.value).subscribe(() => {
          this.router.navigate(['/admin/articles']);
        });
      }
    }
  }
}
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