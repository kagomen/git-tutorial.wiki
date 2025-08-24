---

## 特定のコミットのみ取り消したい
- rebase
  - 履歴を変えるので、未pushのブランチに限る
  - git rebase -i HEAD~5
  - 取り消したいコミットをpick → dropに変更
    ```
    pick a1b2c3d 1番目のコミット
    pick d4e5f6g 2番目のコミット  
    pick h7i8j9k 3番目のコミット
    drop l1m2n3o 4番目のコミット
    pick p4q5r6s 5番目のコミット
    ```
- revert
  - 前述を参考
