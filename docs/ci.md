# wintermap CI運用

GitHub Actions では、ビルドとデータベースを使わないテストだけを実行する。データベースを使うテストは、Pull Request の前にローカルの PostgreSQL 17 で実行する。

今回はデプロイしない。実行はローカルだけなので、CD（自動デプロイ）は行わない。

## 1. GitHub Actions で行うこと

- `develop` 向けの Pull Request が出されたとき、または更新されたときに実行する。
- `develop` から `main` への Pull Request でも実行する。
- Draft PR でも実行する。
- Java 21 と Gradle でビルドする。
- データベースを使わないテストを実行する。
- データベースを使うテストは実行しない。Actions 上に PostgreSQL は置かない。

## 2. ローカルで行うこと

- データベースに関わる変更は、Pull Request を出す前にローカルの PostgreSQL 17（テスト用データベース）でテストする。
- その結果を Pull Request の説明に書く。
- ローカルでの実行手順は README に書く。

## 3. 結果の扱い

- Actions が失敗している Pull Request は、マージしない。
- 失敗すると、Pull Request 上のアイコンが赤くなる。
- 直して Actions が成功してからマージする。
