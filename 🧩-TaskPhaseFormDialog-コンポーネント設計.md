## 💡 概要
フェーズ追加用のダイアログ。表示順 (`nOrder`) が既存フェーズと衝突する場合は確認モードに切り替え、ユーザーに意図を確認させる設計。  
新規フェーズ追加専用で、プロジェクトIDは外部から渡される。表示順の衝突チェックも props 経由で受け取る。

---

## 📦 Props

| 名前 | 型 | 説明 |
|------|----|------|
| `modelValue` | `boolean` | ダイアログの開閉制御（v-model 連携） |
| `projectId` | `number` | 対象プロジェクトのID |
| `phases` | `Phase[]` | 既存フェーズの一覧（nOrder 重複チェック用） |

---

## 📤 Emits

| 名前 | ペイロード | 説明 |
|------|------------|------|
| `update:modelValue` | `boolean` | ダイアログの開閉切り替え |
| `submit` | `PhaseForm` | フェーズ追加時のフォームデータ送信 |

---

## 🧾 PhaseForm 型

```ts
type PhaseForm = {
  name: string;
  nOrder: number;
};
📘 UI構成（テキストラフ）
✅ 入力モード
css
コピーする
編集する
[プロジェクト名（固定）]

フェーズ名　　　：[ 単体テスト ]
表示順（nOrder）：[   3   ]

[ キャンセル ]　[ 追加 ]
nOrder が既に存在 → 確認モードに遷移（step = 'confirm'）

⚠️ 確認モード（nOrder 重複時）
css
コピーする
編集する
⚠️ 入力された表示順「3」は既に存在しています。
このフェーズを追加すると、以降の表示順が自動で更新されます。
よろしいですか？

[ 戻る ]　[ はい、追加する ]
🧱 コンポーネント構成
swift
コピーする
編集する
TaskPhaseFormDialog.vue
├── BaseDialog（共通ダイアログ）
├── BaseInput（フェーズ名入力）
├── BaseNumberInput（表示順 nOrder 入力）
├── ConfirmMessage（重複時の確認表示）
└── ActionButtons（追加/キャンセル/確認用ボタン）
🔄 状態管理（内部完結）
Vue コンポーネント内部で完結（Pinia等の store 不使用）

変数	型	内容
form	PhaseForm	入力フォームデータ
step	'input' | 'confirm'	入力 or 確認モード切替
orderConflict	boolean	nOrder 重複状態
errorMessage	string	バリデーションエラーメッセージ
existingOrders	number[]	既存フェーズの nOrder 一覧
✅ バリデーション仕様
項目名	条件
name	必須、50文字以内
nOrder	数値、1以上、既存と重複ありなら step = 'confirm' に遷移