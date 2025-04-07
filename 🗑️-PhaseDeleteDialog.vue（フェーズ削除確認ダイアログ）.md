## 💡 概要
フェーズ削除確認用のダイアログ。対象フェーズにタスクが存在する場合は削除できない旨を表示し、操作を制限する。
`BaseDialog`を使用し、通常の削除確認と、ブロックメッセージの2パターンに対応。

---

## 📦 Props

名前 | 型 | 説明
-- | -- | --
modelValue | Boolean | ダイアログの表示制御（v-model）
phaseTitle | String | 対象フェーズの名前
hasTasks | Boolean | フェーズにタスクが存在するかどうかの判定

## 📤 Emits

名前 | ペイロード | 説明
-- | -- | --
update:modelValue | Boolean | v-model の双方向バインディング
confirm | なし | 「はい」押下時に削除処理を親に通知（タスクなし時のみ）
cancel | なし | キャンセル or ✕ 押下時

---

<h2 data-start="920" data-end="935" class="">🧱 コンポーネント構成</h2>

```
PhaseDeleteDialog.vue
└── BaseDialog（共通ダイアログコンポーネント）
```

---

## 📘 UI構成（テキストラフ）
### ✅ 削除可能な場合（<code data-start="1038" data-end="1058">hasTasks === false</code>）
```
📌 タイトル：フェーズを削除してもよろしいですか？

⚠️ フェーズ「単体テスト」は完全に削除されます。
この操作は元に戻せません。

[ キャンセル ][ はい、削除する ]
```

### ❌ タスクあり（<code data-start="1173" data-end="1192">hasTasks === true</code>）
```
📌 タイトル：フェーズを削除できません

⚠️ フェーズ「単体テスト」にはタスクが存在するため、削除できません。
すべてのタスクを削除してから再度お試しください。

[ 閉じる ]
```
---

## 🔄 状態管理
- <code data-start="1315" data-end="1324">v-model</code>（<code data-start="1325" data-end="1337">modelValue</code>）で開閉を制御（外部制御）
- <code data-start="1353" data-end="1363">hasTasks</code> により表示内容・ボタン制御を切り替える
- store は使用せず、親コンポーネントでの管理前提

---

## ✅ 使用例（親コンポーネント側）
```
<PhaseDeleteDialog
  v-model="dialogStore.isPhaseDeleteDialogOpen"
  :phaseTitle="selectedPhase.name"
  :hasTasks="selectedPhase.taskCount &gt; 0"
  @confirm="handleDeletePhase"
  @cancel="dialogStore.close('PhaseDelete')"
>
```