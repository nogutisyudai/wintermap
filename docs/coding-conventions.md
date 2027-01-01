# wintermap コーディング規約

実装とレビューで、全員が同じ書き方をするための規約。

## 1. 対象

Java、Thymeleaf、HTML、CSS、JavaScript、SQL を対象とする。

## 2. パッケージ構成

ルートパッケージは `wintermap` とする。

```
wintermap
├── controller   画面とリクエストを受け付ける。業務処理は書かない
├── service      業務処理を行う
├── repository   Spring Data JPA でデータベースにアクセスする
├── entity       テーブルに対応するクラスを置く
├── form         画面入力を受け取り、入力チェックを行う
└── config       Spring Security などの設定を置く
```

- Controller から Repository を直接呼ばない。
- Entity を画面入力の受け取りに使わない。入力は form で受け取る。
- テンプレートは `src/main/resources/templates/` に置く。
- CSS、JavaScript、Bootstrap は `src/main/resources/static/` に置く。
- 投稿画像の本体は `uploads/` に保存し、データベースにはパスだけを持つ。

## 3. 命名

Upper Camel Case は、すべての単語の先頭を大文字にする書き方で、パスカルケースとも呼ぶ。
Lower Camel Case は、最初の単語を小文字で始め、2語目以降の先頭を大文字にする書き方で、キャメルケースとも呼ぶ。

| 対象 | 規則 | 例 |
| --- | --- | --- |
| クラス | Upper Camel Case | `SpotController` |
| メソッド、変数 | Lower Camel Case | `findNearbySpots` |
| 定数 | UPPER_SNAKE_CASE | `MAX_IMAGE_COUNT` |
| パッケージ | 小文字 | `controller` |
| テーブル | 複数形の snake_case | `spots` |
| カラム | snake_case | `created_at` |
| HTMLテンプレート | 小文字とハイフン | `spot-detail.html` |
| CSSクラス | 小文字とハイフン | `spot-card` |
| JavaScriptの関数、変数 | Lower Camel Case | `loadMap` |

- 名前に使える文字は、英数字、アンダーバー、ドルマークとする。先頭を数字にしない。予約語は使わない。大文字と小文字は区別する。
- Controller は `XxxController`、Service は `XxxService`、Repository は `XxxRepository` とする。
- 入力を受け取るクラスは `XxxForm` とする。
- 真偽値は `is` または `has` で始める。

## 4. フォーマット

- 文字コードは UTF-8、改行は LF とする。
- Java の整形には [Eclipse のフォーマッタープロファイル](../config/eclipse-java-formatter.xml) を使う。Eclipse ではこの XML をインポートする。
- VS Code では、リポジトリのルートを開き、推奨拡張機能の Language Support for Java by Red Hat を入れる。ワークスペース設定で同じプロファイルが読み込まれ、Java ファイルの保存時に整形される。
- HTML、CSS、JavaScript のインデントはスペース2つとする。
- 1ファイルに置く public クラスは1つとする。そのクラスの中のメソッドは複数あってよい。ファイル名は、その public クラス名と同じにする。
- import にワイルドカードは使わない。
- 使っていない import は残さない。

## 5. 記述

- 画面の入力チェックは、Bean Validation でサーバー側でも行う。
- パスワード、データベースの接続情報、座標はログに出さない。
- データベースの接続情報は環境変数で渡し、コードに書かない。
- 例外を握りつぶさない。利用者に見せるメッセージとログに残す内容を分ける。

## 6. テストの命名

- テストクラスは、対象クラス名の後ろに `Test` を付ける。例: `SpotServiceTest`
- テストメソッドは `対象メソッド_条件_期待結果` とする。条件と期待結果は日本語にする。例: `findNearbySpots_条件なし_周辺のスポットを返す`

## 7. コメント

- コメントは日本語で書く。
- 見て分かるコードにはコメントを書かない。
- 何をしているかではなく、なぜそうしたかを書く。
- コメントには、業務ルールの根拠、外部サービスの制約、通常と異なる実装の理由、一時的な回避策を書く。
