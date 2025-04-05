# 仕様

この画面はログイン後に表示されるトップページです。  
自分のタスクの確認・フィルター・進捗確認などを行います。

---

## 📁 コンポーネント構成ツリー

```
DashboardView.vue
├── AppHeader.vue
├── TaskSummaryPanel.vue
│   ├── TaskFilterControls.vue
│   └── TaskTable.vue
├── StatusPieChart.vue
└── ProjectGanttChart.vue
```

---

## ✅ DashboardView.vue

- ダッシュボードの親コンポーネント  
- 状態管理（store）やAPI呼び出しの中心  
- 各子コンポーネントにデータを渡す  

**使用するStore（例）**
- `taskStore`（自分のタスク一覧）
- `projectStore`（プロジェクトとフェーズ情報）
- `authStore`（ログインユーザー情報）

---

## ✅ TaskSummaryPanel.vue

- 自分のタスクを表示（リマインダー機能含む）
- 担当・レビュアー区別あり
- 本日/明日締切は背景強調
- タスク一覧 + 絞り込み機能

**Props**
```ts
tasks: Task[]
```

**Emits**
```ts
taskSelected(taskId: number)
```

**子コンポーネント**
- TaskFilterControls.vue
- TaskTable.vue

---

## ✅ TaskFilterControls.vue

- タスクの絞り込み項目を選択するUI  
- プロジェクト、フェーズ、状態、締切期間、種別（担当/レビュアー）など

**Props**
```ts
projects: Project[]
phases: Phase[]
statuses: string[] // ['todo', 'doing', 'done']
```

**Emits**
```ts
filterChanged(filters: TaskFilter)
```

**TaskFilter 型定義**
```ts
interface TaskFilter {
  projectId?: number;
  phaseId?: number;
  status?: string;
  deadlineRange?: 'today' | 'tomorrow' | 'week' | 'month' | 'all';
  roleType?: 'assignee' | 'reviewer' | 'all';
}
```

---

## ✅ TaskTable.vue

- タスクの一覧表示（テーブル形式）
- 締切が今日・明日の場合は背景色を変更（リマインダー）
- タスク種別（担当 / レビュアー）も表示

**Props**
```ts
tasks: Task[]
```

**Emits**
```ts
taskClicked(taskId: number)
```

---

## ✅ StatusPieChart.vue

- タスク状態の分布（todo, doing, done）を円グラフで表示

**Props**
```ts
taskCounts: {
  todo: number;
  doing: number;
  done: number;
}
```

---

## ✅ ProjectGanttChart.vue

- プロジェクトとそのフェーズ進捗をガントチャートで表示

**Props**
```ts
projects: ProjectWithProgress[]
```

**型定義**
```ts
interface ProjectWithProgress {
  id: number;
  name: string;
  phases: {
    id: number;
    name: string;
    progressPercent: number;
  }[];
}
```

---

## 💡 備考

- 全画面共通の `AppHeader.vue` に歯車アイコン（管理者のみ）  
  → 設定系画面（ユーザー管理 / プロジェクト設定）に遷移
- 必要に応じて `slots` を導入可能
- 表示タスクはログインユーザーに関係あるもののみ
