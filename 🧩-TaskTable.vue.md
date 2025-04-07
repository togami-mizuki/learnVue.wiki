### 💡 概要  
自分のタスクをテーブル形式で一覧表示するコンポーネント。  
タスクは1行ごとに `TaskInlineEditRow.vue` を使用して表示。  
編集中のタスクがある場合、他の行の「編集」「削除」ボタン、新規追加ボタンは非活性となる。

---

### 📦 Props

| 名前              | 型         | 説明                          |
|-------------------|------------|-------------------------------|
| tasks             | Task[]     | 表示対象のタスク一覧          |

---

### 📤 Emits

| 名前             | ペイロード             | 説明                     |
|------------------|------------------------|--------------------------|
| editStarted      | taskId: number         | 編集開始時               |
| editCanceled     | なし                   | 編集キャンセル時         |
| taskSaved        | updatedTask: Task      | タスク更新時             |
| taskDeleteAsk    | taskId: number         | 削除ボタン押下時         |

---

### 💾 状態管理（内部）

| 名前           | 型        | 説明                       |
|----------------|-----------|----------------------------|
| editingTaskId  | number/null | 現在編集中のタスクID       |

---

### 🧱 コンポーネント構成
```
TaskTable.vue
 └── <table>
 └── TaskInlineEditRow (× N行)
```
---

### 🖼 UI動作

- 編集ボタン押下 → 対象行のみ `isEditing = true`
- 編集中は他の編集/削除ボタン、新規追加ボタンを `disabled` にする
- 保存後・戻る後は `editingTaskId` をリセット

---

### 💬 使用例（親コンポーネント）

```
<TaskTable
  :tasks="filteredTasks"
  @editStarted="editingTaskId = $event"
  @editCanceled="editingTaskId = null"
  @taskSaved="updateTask"
  @taskDeleteAsk="askDelete"
/>
```