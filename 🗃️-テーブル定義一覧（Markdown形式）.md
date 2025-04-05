
<!--StartFragment-->
<h3 data-start="142" data-end="154" class="">🔐 users</h3>

カラム名 | 型 | 説明
-- | -- | --
nId | int | PK
vcUsername | varchar | ユーザー名（ユニーク）
vcPasswordHash | varchar | パスワード（ハッシュ済）
cRole | char | admin or normal
dtCreated | datetime | 作成日時
vcCreatedUser | varchar | 登録者
dtModify | datetime | 編集日時
vcModifyUser | varchar | 編集者

<!--EndFragment-->

<!--StartFragment-->
<h3 data-start="476" data-end="501" class="">📁 categories（プロジェクト）</h3>

カラム名 | 型 | 説明
-- | -- | --
nId | int | PK
vcName | varchar | プロジェクト名
nOwnerUserId | int | 担当者（FK→users）
dtCreated | datetime | 作成日時
vcCreatedUser | varchar | 登録者
dtModify | datetime | 編集日時
vcModifyUser | varchar | 編集者

<!--EndFragment-->

<!--StartFragment-->
<h3 data-start="771" data-end="795" class="">🧱 phases（カテゴリのフェーズ）</h3>

カラム名 | 型 | 説明
-- | -- | --
nId | int | PK
nCategoryId | int | プロジェクトID（FK→categories）
vcName | varchar | フェーズ名
dtCreated | datetime | 作成日時
vcCreatedUser | varchar | 登録者
dtModify | datetime | 編集日時
vcModifyUser | varchar | 編集者

<!--EndFragment-->

<!--StartFragment-->
<h3 data-start="1072" data-end="1088" class="">✅ tasks（タスク）</h3>

カラム名 | 型 | 説明
-- | -- | --
nId | int | PK
nPhaseId | int | フェーズID（FK→phases）
vcTitle | varchar | タイトル
vcDescription | text | 詳細説明
dtDue | datetime | 期限
nPlannedHours | int | 予定工数（時間）
nAssigneeUserId | int | 担当者（FK→users）
cStatus | char | todo, in_progress, done
dtCreated | datetime | 作成日時
vcCreatedUser | varchar | 登録者
dtModify | datetime | 編集日時
vcModifyUser | varchar | 編集者

<!--EndFragment-->

<!--StartFragment-->
<h3 data-start="1542" data-end="1569" class="">👥 taskReviewers（レビュアー）</h3>

カラム名 | 型 | 説明
-- | -- | --
nTaskId | int | FK→tasks
nReviewerUserId | int | FK→users
PRIMARY KEY | (nTaskId, nReviewerUserId)

<!--EndFragment-->
