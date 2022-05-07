Welcome to the udonarium wiki!

## How to publish
1. Change the current branch
    ```sh
    git checkout release
    ```

2. Cherry-pick commits to be deployed
    ```sh
    git cherry-pick <commit to be deployed>
    ```

3. Build for production and publish it
    ```sh
    ng build --prod && ngh --dir=dist/udonarium
    ```

## Feature Requests
* 山札を自分だけ見れるようにする
* 山札のカード一覧画面でカーソル合わせたときに拡大表示
* 複数カードを選択して一括処理
* 山札からN枚引く
