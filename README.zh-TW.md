# ghlearning-libphonenumber-sample

[English](README.md) | **繁體中文**

使用 [`libphonenumber-csharp`](https://github.com/twcclegg/libphonenumber-csharp)（Google libphonenumber 的 C# 移植版）驗證與格式化電話號碼的精簡 .NET Web API 範例。

## 端點

`GET /phone/Validate?phone={phone}&defaultRegion={region}`

- `phone`：要解析的號碼，可使用常見格式（`0912345678`、`+886 912 345 678` 等）
- `defaultRegion`：號碼未含國碼時使用的 ISO 3166-1 地區代碼（預設 `TW`）

可解析的號碼會回傳 `200 OK`，並以 `E164`、`International`、`National`、`RFC3966` 格式輸出；空值或無法解析的號碼回傳 `400 Bad Request` 與錯誤訊息。

API 文件透過 OpenAPI + Scalar 提供。

## 專案架構

```
ghlearning-libphonenumber-sample/
└─ src/
   └─ GHLearning.LibPhoneNumberSample.WebApi/   Minimal API（Program.cs）
```

- 專案檔：`src/GHLearning.LibPhoneNumberSample.WebApi/GHLearning.LibPhoneNumberSample.WebApi.csproj`
- 目標框架：`net11.0`；已啟用 `Nullable` 與 `ImplicitUsings`

## 相依套件

- `libphonenumber-csharp`：解析與格式化電話號碼。
- `Microsoft.AspNetCore.OpenApi`：產生 OpenAPI 文件。
- `Scalar.AspNetCore`：提供 OpenAPI 文件的互動式 API 參考介面。

## 快速啟動

需求：[.NET 11 SDK](https://dotnet.microsoft.com/download)。在專案根目錄執行：

```bash
dotnet restore
dotnet build
dotnet run --project src/GHLearning.LibPhoneNumberSample.WebApi
```

## 給 AI agent

儲存庫慣例與指令請見 [AGENTS.md](AGENTS.md)。
