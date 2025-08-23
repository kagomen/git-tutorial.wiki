## ブランチを切って新規開発～ PR 作成まで

- 1. 新しいブランチと、それに対応する worktree を作成する
  - git worktree add -b <ブランチ名> <作成するディレクトリのパス>
  - e.g. git worktree add -b feature/fix*todo*#6 ../project*todo_fix_todo*#6
- 2. 作成した worktree を新しい VSCode ウィンドウで開く
  - code <作成したディレクトリのパス>
  - e.g. code ../project*todo_fix_todo*#6
- 3. 機能追加し、コミットプッシュ
  - git add .
  - git commit -m "fix todo #6"
  - git push origin HEAD
- 4. main ブランチに戻り、最新状態にする
  - code ../project_todo
  - git pull origin HEAD

## チームメンバーが作成した PR のコードを確認する

- 1. リモートブランチを確認する
  - e.g. git branch -r
- 2. 既存のリモートブランチを worktree として作成する
  - e.g. git worktree add ../review origin/feature/fix*todo*#6
- 3. 作成した worktree を新しい VSCode のウィンドウで開く
  - e.g. code ../review

## worktree を削除する

- git worktree remove <削除したい worktree のディレクトリのパス>
