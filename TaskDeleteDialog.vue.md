### 💡 概要
タスク削除用のアラートダイアログコンポーネント。  
「削除」ボタン押下時に確認ダイアログを表示し、ユーザーが「はい」を選択した場合に削除処理を実行する。

---

### 📦 Props

| 名前 | 型 | 説明 |
|------|----|------|
| `modelValue` | `boolean` | ダイアログの開閉制御（v-model 連携） |
| `taskId` | `number` | 削除対象のタスクID |

---

### 📤 Emits

| 名前 | ペイロード | 説明 |
|------|------------|------|
| `update:modelValue` | `boolean` | ダイアログの開閉状態を親に通知 |
| `confirmDelete` | `number` | 削除確定時に対象タスクIDを emit |

---

### 📘 UI構成（テキストラフ）
```
📌 このタスクを削除してもよろしいですか？

[キャンセル]　[はい]
```

---

### 🧱 コンポーネント構成

```
TaskDeleteDialog.vue
├── BaseDialog（共通ダイアログ）
├── BaseMessage（確認メッセージ）
└── ActionButtons（キャンセル / はい）
```

### 🔄 状態管理
内部完結（store 不使用）

```
v-model で開閉制御

「はい」ボタン押下時に confirmDelete(taskId) emit
```

### 💬 使用例（親コンポーネント）
```
<TaskDeleteDialog
  v-model="dialogStore.isTaskDeleteDialogOpen"
  :taskId="selectedTaskId"
  @confirmDelete="handleDeleteTask"
/>
```