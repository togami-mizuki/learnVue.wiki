### 💡 概要
タスク削除時に表示される確認用ダイアログ。対象タスク名を表示し、ユーザーに削除の意図を確認させる。
BaseDialog をベースに構成し、シンプルな警告表示＋確認ボタンのみ。

---

### 📦 Props

名前 | 型 | 説明
-- | -- | --
modelValue | Boolean | ダイアログの表示制御（v-model）
taskTitle | String | 対象タスクのタイトル表示用

---

### 📤 Emits

名前 | ペイロード | 説明
-- | -- | --
update:modelValue | Boolean | v-model の双方向バインディング
confirm | なし | 「はい」押下時に削除処理を親に通知
cancel | なし | キャンセル or ✕ 押下時


---

### 📘 UI構成（テキストラフ）
```
📌 タイトル：タスクを削除してもよろしいですか？

⚠️ タスク「単体テストの実装」は完全に削除されます。
この操作は元に戻せません。

[ キャンセル ] [ はい、削除する ]
```

---

### 🧱 コンポーネント構成

```
TaskDeleteDialog.vue
└── BaseDialog（共通ダイアログコンポーネント）
```

### 🔄 状態管理
内部完結（store 不使用）

- v-model（modelValue）で開閉を制御（外部制御）
- 削除対象の taskId / taskTitle は外から渡す想定
- store は使用せず、親コンポーネントでの管理前提

### 💬 使用例（親コンポーネント）
```
<TaskDeleteDialog
  v-model="dialogStore.isTaskDeleteDialogOpen"
  :taskTitle="selectedTask.title"
  @confirm="handleDeleteTask"
  @cancel="dialogStore.close('TaskDelete')"
/>
```