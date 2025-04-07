### 💡 概要  
タスク一覧をテーブル形式で表示。  
編集対象のタスクのみインライン編集モードに切り替え可能。

---

### 📦 Props

| 名前            | 型             | 説明                             |
|-----------------|----------------|----------------------------------|
| tasks           | Task[]         | 表示するタスク一覧               |
| editingTaskId   | number \| null | 現在インライン編集中のタスクID   |

---

### 📤 Emits

| 名前               | ペイロード       | 説明                                   |
|--------------------|------------------|----------------------------------------|
| editClicked        | number           | 更新ボタン押下時、タスクIDを emit     |
| cancelEdit         | なし             | 「戻る」ボタン押下時に emit            |
| saveTask           | TaskPatchRequest | 保存（更新）時、編集内容を emit       |
| deleteClicked      | number           | 削除ボタン押下時、タスクID を emit    |

---

### 🧱 コンポーネント構成
```
TaskTable.vue
 ├── TaskInlineEditRow（該当タスク行のみ）
 └── 通常表示のタスク行（v-forで繰り返し）
```

---

### 🖼 UI構成と動作

- 通常はタスクを1行ずつ表示（タイトル・状態・締切・操作）
- 編集対象タスクの行のみ `TaskInlineEditRow` に置き換え
- 編集中は他行の「更新」「削除」ボタンを `disabled` にする

---

### 📘 補足事項

- 締切が「今日・明日」の場合は背景色で強調
- 担当 or レビュアーの種別もアイコンやラベルで表示
- 編集完了時、`saveTask` を親へ emit（TaskPatchRequest 型）

---

### 💬 使用例（親コンポーネント：TaskSummaryPanel.vue）

```vue
<TaskTable
  :tasks="filteredTasks"
  :editingTaskId="editingTaskId"
  @editClicked="startEdit"
  @cancelEdit="cancelEdit"
  @saveTask="updateTask"
  @deleteClicked="openDeleteDialog"
/>
```