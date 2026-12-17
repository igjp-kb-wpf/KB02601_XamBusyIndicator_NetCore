# .NET Core 3 で XamBusyIndicator を利用する

.NET Core 3.1 の WPF アプリケーションで XamBusyIndicator を使うサンプルです。
XamBusyIndicator は NuGet パッケージ `Infragistics.WPF` に含まれるため、Infragistics の NuGet フィードからこのパッケージをインストールして使います。

詳しい解説は、KB 記事「[.NET Core 3 で XamBusyIndicator を利用する](https://kb.jp.infragistics.com/?p=2601)」を参照してください。

## ポイント

- [NetCore_BusyIndicator.csproj](NetCore_BusyIndicator/NetCore_BusyIndicator.csproj): `Infragistics.WPF` 19.2.186 を `PackageReference` で参照しています。
- [MainWindow.xaml](NetCore_BusyIndicator/MainWindow.xaml): `XamBusyIndicator` を `IsBusy="True"` で表示しています。

## 実行方法

Visual Studio でソリューション `NetCore_BusyIndicator.sln` を開いて実行してください。
ターゲットフレームワークは netcoreapp3.1 です。パッケージの復元には、Infragistics の NuGet フィード (`https://packages.infragistics.com/nuget/licensed`) が必要です。作成時点の版のまま保存してあり、`dotnet build` が通ることを確認しています。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
