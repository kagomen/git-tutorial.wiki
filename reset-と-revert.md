## reset
未pushのコミットを取り消す
- --soft: コミット履歴だけ取り消し
- --mixed(デフォルト): 作業内容だけ残す
- --hard: 作業内容もすべて取り消し

## revert
push済みのコミットを、変更前の内容で新しいコミットとして上書きする
- 通常フロー：
  - git revert <コミットハッシュ>
  - コミット編集画面が開くので編集
  - git push
- コンフリクト発生時：
  - git revert <コミットハッシュ>
  - git status で状況確認
  - コンフリクト解消
  - git add <ファイル名>
  - git revert --continue
  - コミット編集画面が開くので編集
  - git push
- revertを中止したい：
  - git revert --abort