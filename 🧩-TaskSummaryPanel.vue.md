### 💡 概要  
自分に割り当てられたタスクを表示・管理するセクション。  
絞り込みフィルター、タスク一覧（`TaskTable`）、新規追加ボタン、更新中制御を含む。

---

### 📦 Props

| 名前     | 型         | 説明                 |
|----------|------------|----------------------|
| tasks    | Task[]     | ログインユーザーのタスク一覧 |

---

### 📤 Emits

| 名前             | ペイロード             | 説明                               |
|------------------|------------------------|------------------------------------|
| taskAddClicked   | なし                   | 「＋タスク追加」押下時に親へ通知   |

---

### 💾 状態管理（内部）

| 名前               | 型               | 説明                                 |
|--------------------|------------------|--------------------------------------|
| filters            | TaskFilter       | 現在の絞り込み条件                   |
| editingTaskId      | number \| null   | 現在編集中のタスクID（TaskTableに渡す） |

---

### 🧱 コンポーネント構成
```
TaskSummaryPanel.vue
 ├── TaskFilterControls
 └── TaskTable
```

---

### 🖼 UI構成と動作

- 上部：絞り込み UI（`TaskFilterControls.vue`）
- 中部：タスク一覧（`TaskTable.vue`）
- 下部：＋新規タスクボタン（編集中は非活性）

---

### ✅ 機能概要

- フィルター変更時、内部で `filteredTasks` を更新
- 「＋タスク追加」押下時、`taskAddClicked` を emit
- `TaskTable` に編集中タスクIDを渡し、制御を連動
- 編集中は `＋タスク追加` ボタンを `disabled` にする

---

### 💬 使用例（親コンポーネント）

```
<TaskSummaryPanel
  :tasks="taskStore.tasks"
  @taskAddClicked="openTaskForm"
/>
```