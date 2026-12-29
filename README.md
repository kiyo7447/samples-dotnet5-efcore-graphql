> [!IMPORTANT]
> このリポジトリは [samples-dotnet](https://github.com/kiyo7447/samples-dotnet/tree/main/efcore-graphql) に統合しました。今後の更新は統合先で行います。

# .NET 5 Web アプリケーションのサンプル

.NET 5のWebアプリケーションで、Entity Framework CoreとGraphQLを試したサンプルです。

## 構成

- `EntityFrameworkCoreWebApplication/`: Entity Framework CoreでMySQLに接続するWeb API。Swaggerに対応
- `GraphQLWebApplication/`: GraphQLのAPI。GraphQL Playgroundを使用

## 環境

- .NET 5
- MySQL（`Pomelo.EntityFrameworkCore.MySql` を使用）

## 注意

実行する前に、`appsettings.json` などの接続文字列を自分の環境に合わせて変更してください。
