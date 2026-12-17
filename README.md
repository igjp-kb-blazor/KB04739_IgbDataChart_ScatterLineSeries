# DataChart 散布折れ線チャートのサンプル

Ignite UI for Blazor の IgbDataChart で、散布折れ線チャート (`IgbScatterLineSeries`) を表示するサンプルです。
X 軸と Y 軸に `IgbNumericXAxis` と `IgbNumericYAxis` を置き、`IgbScatterLineSeries` の `XMemberPath` と `YMemberPath` で、データの `X` と `Y` のプロパティを割り当てています。
表示するデータは、起動時に乱数で 100 点を生成しています。

詳しい解説は、KB 記事「[DataChart 散布折れ線チャートのサンプル](https://kb.jp.infragistics.com/?p=4739)」を参照してください。

## ポイント

- [Components/Pages/Home.razor](Components/Pages/Home.razor): `IgbDataChart` に、2 つの軸と `IgbScatterLineSeries` を配置しています。データの生成も、このファイルの `OnInitialized` にあります。
- [Models/DataPoint.cs](Models/DataPoint.cs): チャートのデータ点 (`X` と `Y`) を表すクラスです。
- [Program.cs](Program.cs): `AddIgniteUIBlazor()` で Ignite UI for Blazor を登録しています。

## 実行方法

.NET SDK が必要です (`KB4739-SampleApp1.csproj` のターゲットフレームワークは net11.0)。以下のコマンドで実行できます。

```powershell
dotnet run
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
