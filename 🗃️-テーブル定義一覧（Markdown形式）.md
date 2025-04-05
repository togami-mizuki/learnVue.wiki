<html>
<body>
<!--StartFragment--><h3 data-start="142" data-end="154" class="">🔐 users</h3>
<div class="overflow-x-auto contain-inline-size">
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

</div><!--EndFragment-->
</body>
</html>