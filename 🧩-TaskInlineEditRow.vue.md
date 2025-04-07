### 💡 概要  
タスクテーブルの1行に対応し、タイトル・状態・締切をインライン編集できるコンポーネント。  
編集中は各項目が入力 UI に変わり、「更新」「戻る」ボタンを表示。  
他行と同時に編集不可とし、同時編集時はボタン非活性。

---

### 📦 Props

| 名前             | 型         | 説明                              |
|------------------|------------|-----------------------------------|
| task             | Task       | 表示対象のタスクオブジェクト     |
| isEditing        | Boolean    | この行が現在編集中かどうか       |
| isEditingLocked  | Boolean    | 他行が編集中かどうか             |

---

### 📤 Emits

| 名前             | ペイロード                                                   | 説明                         |
|------------------|--------------------------------------------------------------|------------------------------|
| updateClicked    | taskId: number                                               | 編集ボタン押下時             |
| cancelClicked    | taskId: number                                               | 戻るボタン押下時             |
| saveClicked      | { taskId: number, title: string, status: string, dtDue: string } | 更新ボタン押下時      |
| deleteClicked    | taskId: number                                               | 削除ボタン押下時             |

---

### 💾 状態管理（内部）

- `inputTitle: string`
- `inputStatus: string`
- `inputDtDue: string`（ISO形式 or `YYYY-MM-DD` 形式）

---

### 🧱 コンポーネント構成
```
TaskInlineEditRow.vue
 └── <tr>
 ├── <td> タイトル → テキスト or input[type=text]
 ├── <td> 状態 → テキスト or select
 ├── <td> 締切 → テキスト or date picker
 └── <td> 操作 → 編集 / 戻る or 更新・削除ボタン
```

---

### 🖼 UI構成（テキストラフ）

#### 通常時

| [単体テストの実装] | doing | 2025-04-11 | [ 編集 ] [ 削除 ] |

#### 編集時

| [ input ] | [ select ] | [ datepicker ] | [ 更新 ] [ 戻る ] |

---

### 💬 使用例（親コンポーネント）

```
<TaskInlineEditRow
  :task="task"
  :isEditing="editingTaskId === task.id"
  :isEditingLocked="editingTaskId !== null && editingTaskId !== task.id"
  @updateClicked="startEdit(task.id)"
  @cancelClicked="cancelEdit"
  @saveClicked="saveTask"
  @deleteClicked="askDelete(task.id)"
/>
```