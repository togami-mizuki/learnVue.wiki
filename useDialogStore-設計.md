## 💡 概要
ガントチャート内の各種ダイアログ表示状態を一元管理する Pinia ストア。  
タスク・フェーズの「追加」「削除」操作に対応。更新処理はインライン編集想定のため対象外。

---

## 🧱 ストア構成

```ts
// stores/useDialogStore.ts
import { defineStore } from 'pinia';

export const useDialogStore = defineStore('dialog', {
  state: () => ({
    isTaskAddDialogOpen: false,
    isTaskDeleteDialogOpen: false,
    isPhaseAddDialogOpen: false,
    isPhaseDeleteDialogOpen: false,
    targetTaskId: null as number | null,
    targetPhaseId: null as number | null,
  }),
  actions: {
    open(dialog: DialogType) {
      this[`is${dialog}DialogOpen`] = true;
    },
    close(dialog: DialogType) {
      this[`is${dialog}DialogOpen`] = false;
    },
  },
});
```

## ✅ DialogType 型
```
type DialogType =
  | 'TaskAdd'
  | 'TaskDelete'
  | 'PhaseAdd'
  | 'PhaseDelete';
```

## 💬 利用例（コンポーネント側）
```
const dialogStore = useDialogStore();

// 開く
dialogStore.open('TaskAdd');

// 閉じる
dialogStore.close('TaskAdd');

// 状態参照（v-model連携など）
dialogStore.isTaskAddDialogOpen
```

## ✅ 管理対象ダイアログ一覧
ダイアログ種別 | 対象画面 | 操作内容
-- | -- | --
isTaskAddDialogOpen | ガントチャート・自分のタスク | タスク追加
isTaskDeleteDialogOpen | ガントチャート・自分のタスク | タスク削除
isPhaseAddDialogOpen | ガントチャート | フェーズ追加
isPhaseDeleteDialogOpen | ガントチャート | フェーズ削除

## 🎯 利用例

```
// 例：タスク削除ダイアログを開くと同時に ID を指定
dialogStore.targetTaskId = 101
dialogStore.open('TaskDelete')

// 例：フェーズ削除ダイアログを開くと同時に ID を指定
dialogStore.targetPhaseId = 3
dialogStore.open('PhaseDelete')
```

## ♻️ ユーティリティ（任意）
ID を初期化する補助関数も追加できます：

```
resetTargets() {
  this.targetTaskId = null
  this.targetPhaseId = null
}
```