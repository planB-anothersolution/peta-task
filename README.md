# ペタタスク

共有フォルダだけで動く、1HTMLのタスク管理アプリ（サンプル）。
付箋、タスク、ホワイトボードなどが1つの画面でつながる、ワークスペースのようなアプリへ育てる構想があり、その1機能（タスクタブ）として組み込むことを想定しています。

<table>
<tr>
<td width="50%"><img src="docs/1-problem.png" alt="仕事を振ったあとが見えない。伝わった？ 空いてる人は？ 止まってない？"></td>
<td width="50%"><img src="docs/2-catch.png" alt="「キャッチ！」で伝わったとわかる。振る、キャッチ、動く、できた、ありがとうの5段階"></td>
</tr>
<tr>
<td width="50%"><img src="docs/3-lift.png" alt="受け取れる人ほど高く浮く。仕事が多い人は低くなる"></td>
<td width="50%"><img src="docs/4-simple.png" alt="HTML 1つと共有フォルダだけで部署のボードになる。サーバー0、インストール0"></td>
</tr>
</table>

## 使い方

- 開く：`peta-task.html` をPCのChromeで開く。サーバーもインストールも不要
- デモ：左メニューの「デモを見る」。URLの末尾に `#demo` を付けると自動で始まる
- 保存：共有フォルダを画面にドラッグすると、`peta-tasks/events/年-月/` に1操作1ファイルで追記する

## ほかのアプリに組み込むとき

画面は `#petatask` の中で完結しています。入口は `PetaTask` です。

| 呼び出し | 内容 |
|---|---|
| `PetaTask.addFromSticky({id, text, author})` | 付箋をタスクにする（同じ付箋は二重登録しない） |
| `PetaTask.connect(directoryHandle)` | 許可済みのフォルダを渡す |
| `PetaTask.setUser("名前")` | 使う人の名前を渡す |
| `PetaTask.demo()` | デモを始める |

お知らせの件数が変わると、`#petatask` に `petatask:badge` イベント（`detail.count`）が飛びます。

## まだ確認できていないこと・制限

- 実際のUNCフォルダでの動作は未確認
- 祝日と年末年始は平日として数える
- 名前は自己申告で、閲覧や編集の権限分けはない
- 通知は画面の中とブラウザのタブの件数だけ
