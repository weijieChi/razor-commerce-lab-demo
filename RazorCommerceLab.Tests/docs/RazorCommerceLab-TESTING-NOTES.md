# RazorCommerceLab — xUnit Testing Notes

> ASP.NET Core / .NET 10 自動化測試學習筆記（Step 16-1 ～ 16-20）  
> 完成日期：2026-12-01  
> 範圍：Unit Test、Database Integration Test、HTTP Integration Test、Razor Page Handler Test、Code Coverage。

本文件只整理測試相關知識，不包含原本網站的 CSS、JavaScript、Docker 部署或功能開發教學。程式碼以複習原理與重複使用為目的；除特別指出外，範例是依照本次實作整理的片段，不是完整測試專案逐檔備份。

## 目錄

- [1. 最終成果與學習順序](#1-最終成果與學習順序)
- [2. 測試專案與工具](#2-測試專案與工具)
- [3. xUnit 語法與測試思維](#3-xunit-語法與測試思維)
- [4. ProductFormHelper 單元測試](#4-productformhelper-單元測試)
- [5. Test Isolation 與 SQLite](#5-test-isolation-與-sqlite)
- [6. Database Integration Tests](#6-database-integration-tests)
- [7. WebApplicationFactory 與 DI Override](#7-webapplicationfactory-與-di-override)
- [8. Product API 與 Regression Test](#8-product-api-與-regression-test)
- [9. Cart API、Cookie 與 Persistence](#9-cart-apicookie-與-persistence)
- [10. Admin CRUD API](#10-admin-crud-api)
- [11. Request Validation](#11-request-validation)
- [12. Razor Page Handler](#12-razor-page-handler)
- [13. 低價值測試與測試策略](#13-低價值測試與測試策略)
- [14. Code Coverage](#14-code-coverage)
- [15. 實際 Coverage 結果](#15-實際-coverage-結果)
- [16. 常用指令與維護備忘](#16-常用指令與維護備忘)
- [17. 踩坑紀錄與複習檢查](#17-踩坑紀錄與複習檢查)

## 1. 最終成果與學習順序

### 測試結果

| 類型 | 案例數 |
|---|---:|
| Unit Tests | 7 |
| Database Integration Tests | 8 |
| HTTP Integration Tests（含 Test Host 驗證） | 39 |
| Razor Page Handler Tests | 2 |
| 合計 | 56 |

最後執行結果：56 通過、0 失敗、0 略過。ReportGenerator HTML 與文字摘要均已產生。

| Step | 主題 | 累計案例數 |
|---|---|---:|
| 16-1 | 建立 xUnit 測試專案 | — |
| 16-2 | 第一個 Unit Test | 1 |
| 16-3 | 補齊 ProductFormHelper 行為測試 | 7 |
| 16-4 | Test Isolation | 7 |
| 16-5 | 測試命名與失敗訊息 | 7 |
| 16-6 | SQLite In-Memory Test Database | 8 |
| 16-7 | Database CRUD | 12 |
| 16-8 | FK、Unique、Cascade Delete | 15 |
| 16-9 | WebApplicationFactory | 16 |
| 16-10 | DI Override 與資料庫隔離驗證 | 17 |
| 16-11 | Product GET API | 23 |
| 16-12 | Regression Test | 24 |
| 16-13 | Cart API | 33 |
| 16-14 | Cookie / State Test | 38 |
| 16-15 | Cart Persistence | 42 |
| 16-16 | Admin Product API | 43 |
| 16-17 | Request Validation | 54 |
| 16-18 | Razor Page Handler | 56 |
| 16-19 | Low-value Tests | 56 |
| 16-20 | Coverage 與整體整理 | 56 |

學習順序是先測純邏輯，再逐步增加資料庫、DI、HTTP、狀態與框架整合範圍；不是從第一天就追求覆蓋率。

## 2. 測試專案與工具

本次環境：Windows、PowerShell 7、.NET 10 (`net10.0`)、xUnit 2.9.3、EF Core SQLite、ASP.NET Core WebApplicationFactory、VSTest Adapter 3.1.4、Coverlet Collector、ReportGenerator 5.6.1。

### 專案結構

```text
razor-commerce-lab02/
├── RazorCommerceLab/
│   ├── Api/
│   ├── Domain/
│   ├── Infrastructure/
│   ├── Pages/
│   ├── Program.cs
│   └── RazorCommerceLab.csproj
├── RazorCommerceLab.Tests/
│   ├── Unit/
│   │   └── ProductFormHelperTests.cs
│   ├── Integration/
│   │   ├── SqliteDatabaseSetupTests.cs
│   │   ├── ProductDatabaseTests.cs
│   │   ├── DatabaseConstraintTests.cs
│   │   ├── WebApplicationFactoryTests.cs
│   │   ├── DatabaseOverrideTests.cs
│   │   ├── ProductApiTests.cs
│   │   ├── CartApiTests.cs
│   │   ├── AdminProductApiTests.cs
│   │   ├── ValidationApiTests.cs
│   │   └── RazorPageHandlerTests.cs
│   ├── TestInfrastructure/
│   │   ├── SqliteTestDatabase.cs
│   │   └── CustomWebApplicationFactory.cs
│   └── RazorCommerceLab.Tests.csproj
├── RazorCommerceLab.slnx
├── coverage.runsettings
├── TestResults/             # 忽略生成結果
├── coverage-report/         # 忽略生成報告
└── result.txt               # 本機測試紀錄
```

### 建立測試專案（重建時使用，現有專案不必重做）

```powershell
dotnet new xunit -n RazorCommerceLab.Tests -f net10.0
dotnet sln .\RazorCommerceLab.slnx add .\RazorCommerceLab.Tests\RazorCommerceLab.Tests.csproj
dotnet add .\RazorCommerceLab.Tests\RazorCommerceLab.Tests.csproj reference .\RazorCommerceLab\RazorCommerceLab.csproj
```

Solution 管理多個 Project；ProjectReference 讓測試專案在編譯時取得正式專案的型別。測試套件只需由測試專案引用。`dotnet test` 會建置（除非明確略過）、探索並執行測試，透過測試執行器輸出結果。

| 工具 | 功能 |
|---|---|
| xunit | Fact、Theory、Assert 等測試功能 |
| xunit.runner.visualstudio | VSTest 與 xUnit 的橋接 |
| Microsoft.NET.Test.Sdk | 測試執行基礎設施 |
| Microsoft.EntityFrameworkCore.Sqlite | 真實 SQLite relational provider |
| Microsoft.AspNetCore.Mvc.Testing | WebApplicationFactory / TestServer |
| coverlet.collector | 收集 C# Coverage |
| dotnet-reportgenerator-globaltool | 轉換 XML 為 HTML / 文字摘要 |

檢查已安裝版本：

```powershell
dotnet list .\RazorCommerceLab.Tests\RazorCommerceLab.Tests.csproj package
dotnet tool list --global
```

ASP.NET Core、EF Core 測試相關套件應配合正式專案版本，不必為了練習任意升級。本次 MVC Testing 與 EF Core SQLite 採用 10.0.10；實際最新版 `.csproj` 未在本次整理中取得，應以本機套件清單為準。

### `using Xunit;` 與 Global Using

`[Fact]`、`[Theory]`、`[InlineData]`、`[MemberData]`、`TheoryData<T>`、`Assert` 都屬於 Xunit 命名空間。`using` 匯入命名空間，不等於執行函式。

若 `.csproj` 已包含：

```xml
<ItemGroup>
    <Using Include="Xunit" />
</ItemGroup>
```

就相當於全域匯入 `global using Xunit;`。可查看 `RazorCommerceLab.Tests/obj/Debug/net10.0/RazorCommerceLab.Tests.GlobalUsings.g.cs`。有全域匯入時，個別檔案的 `using Xunit;` 可省略；沒有使用 Xunit 型別的基礎設施檔也不需要額外宣告。IDE 灰色提示通常代表不必要的 using；移除不會改善程式執行效能。

## 3. xUnit 語法與測試思維

### 測試類型

| 類型 | 被測範圍 | 本次例子 |
|---|---|---|
| Unit | 單一純邏輯單元，不啟動 DB 或 HTTP | ProductFormHelper |
| Database Integration | EF Core + 真實 SQLite | CRUD、約束 |
| HTTP Integration | TestServer + Routing + DI + DB + JSON | Minimal API |
| Page Handler Integration | PageModel + 真實 DB，直接呼叫 Handler | CreateModel |
| E2E | 瀏覽器到網站的完整流程 | 本次未做 |

### Arrange / Act / Assert（AAA）

```csharp
[Fact]
public void CreateProduct_ShouldTrimTitle_WhenInputHasSurroundingWhitespace()
{
    // Arrange：準備獨立的輸入資料。
    var input = new ProductFormInput
    {
        Title = "  Mechanical Keyboard  ",
        Description = "Test keyboard",
        Category = "electronics"
    };

    // Act：呼叫被測功能。
    var product = ProductFormHelper.CreateProduct(input);

    // Assert：驗證規格所要求的行為，而不是實作步驟。
    Assert.Equal("Mechanical Keyboard", product.Title);
}
```

命名方式：`Method_ShouldExpectedBehavior_WhenCondition`。例如 `GetProductById_ShouldReturnNotFound_WhenProductDoesNotExist`。一個 method 可以有多個重要情境；一個測試也可以有數個相互關聯的 assertion。

### Fact、Theory、InlineData、MemberData

- `[Fact]`：單一固定案例。
- `[Theory]`：同一行為套用多組測試資料，每組資料算一個案例。
- `[InlineData]`：簡單常數，適合數字、字串等。
- `[MemberData]`：由 static member 提供資料，適合複雜案例。
- `TheoryData<T1,T2,...>`：強型別資料集合。

```csharp
// 示意：同一個驗證規則的不同無效輸入。
[Theory]
[InlineData(0)]
[InlineData(100)]
public void Quantity_ShouldBeOutsideAllowedRange(int quantity)
{
    Assert.False(quantity >= 1 && quantity <= 99);
}
```

上面只示範參數化語法，不是本專案應新增的測試；正式測試要呼叫實際 API 或被測規則，不能只在測試中重寫規則。

### 常用 Assertions

| Assertion | 用途 |
|---|---|
| `Assert.Equal(expected, actual)` | 值相等、序列相等（依 overload） |
| `Assert.True` / `Assert.False` | 布林條件 |
| `Assert.Null` / `Assert.NotNull` | 是否存在 |
| `Assert.Empty` | 空集合 |
| `Assert.Single` | 恰好一個元素，並回傳該元素 |
| `Assert.Contains` / `Assert.DoesNotContain` | 集合或字串包含／不包含 |
| `Assert.IsType<T>` | 回傳型別精確符合 T，並取得轉型結果 |
| `Assert.Same` | 同一物件參考（不只是相同內容） |
| `Assert.InRange` | 值落在預期範圍 |
| `Assert.ThrowsAsync<T>` | 非同步操作拋出指定例外 |

非同步測試使用 `public async Task ...()` 並 `await` 被測操作，不使用 `async void`。

### 如何讀失敗訊息

Step 16-5 曾刻意讓字串 assertion 失敗：Expected `Wireless Mouse`，Actual `Mechanical Keyboard`。先看 expected/actual、測試名稱、Stack Trace 檔名行號，再決定是產品程式碼錯誤、測試期待值錯誤或測試環境錯誤。不要為了讓測試變綠而直接修改期待值。

## 4. ProductFormHelper 單元測試

`ProductFormHelper` 集中處理 `Product` 與 `ProductFormInput` 的轉換，不需要 DB、HTTP 或 DI。7 個案例關注以下行為（按行為整理，不強制對應完整方法名稱）：

| 功能 | 驗證內容 |
|---|---|
| CreateProduct | Title 去除前後空白 |
| CreateProduct | 其他字串欄位正規化與可編輯欄位 mapping |
| CreateProduct | 可空的 Brand、ThumbnailUrl 轉成空字串 |
| CreateProduct | ExternalId=null、ImageUrlsJson="[]"、CreatedAt 初始化 |
| FromProduct | Entity 的可編輯欄位正確轉成表單 |
| ApplyToProduct | 正確修改允許編輯的欄位 |
| ApplyToProduct | 不修改 Id、ExternalId、ImageUrlsJson、CreatedAt |

對於系統時間，不宜使用 `Assert.Equal(DateTime.UtcNow, product.CreatedAt)`；可以先記錄呼叫前後的時間，再用 `Assert.InRange` 驗證。

```csharp
var before = DateTime.UtcNow;
var product = ProductFormHelper.CreateProduct(input);
var after = DateTime.UtcNow;

Assert.Null(product.ExternalId);
Assert.Equal("[]", product.ImageUrlsJson);
Assert.InRange(product.CreatedAt, before, after);
```

這些是行為測試，不是單純測試 auto-property。可重複使用 `CreateValidInput()` factory，每次都回傳全新物件，個別測試只修改相關欄位。

## 5. Test Isolation 與 SQLite

### 測試彼此獨立

每個測試自行準備、執行、驗證資料，不依賴其他測試是否先執行。避免共享可變 static object、共用正式資料庫、假設測試順序。xUnit 可以平行執行不同測試集合，因此資料隔離尤其重要。

### EF Core InMemory vs SQLite In-Memory

EF Core InMemory Provider 不是關聯式資料庫，不能代表真實 SQL、FK、Unique 或 cascade 行為。SQLite In-Memory 是實際 SQLite engine，適合本專案（正式 DB 也是 SQLite）。若正式 DB 換成 PostgreSQL，則 SQLite 並不能保證 PostgreSQL 特有 SQL、型別或交易行為相同；應增加目標 DB 的測試。

`Data Source=:memory:` 的資料庫生命週期與 connection 相關：保持 connection 開啟，才能讓不同 DbContext 存取同一個記憶體資料庫；關閉最後對應連線後，資料消失。

### SqliteTestDatabase.cs

位置：`RazorCommerceLab.Tests/TestInfrastructure/SqliteTestDatabase.cs`。以下為本次基礎設施的整理版。

```csharp
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using RazorCommerceLab.Infrastructure.Persistence;

namespace RazorCommerceLab.Tests.TestInfrastructure;

public sealed class SqliteTestDatabase : IDisposable
{
    private readonly SqliteConnection _connection;
    private readonly DbContextOptions<AppDbContext> _options;

    public SqliteTestDatabase()
    {
        // 每個測試擁有獨立的 SQLite In-Memory Database。
        _connection = new SqliteConnection(
            "Data Source=:memory:;Foreign Keys=True");
        _connection.Open();

        // 所有由此物件建立的 Context 共用同一條已開啟的連線。
        _options = new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlite(_connection)
            .Options;

        using var context = CreateContext();
        context.Database.EnsureCreated();
    }

    public AppDbContext CreateContext() => new(_options);

    public void Dispose() => _connection.Dispose();
}
```

使用方式：

```csharp
using var database = new SqliteTestDatabase();
using var db = database.CreateContext();
// Arrange / Act ...
// 使用另一個 Context 讀取，驗證實際已持久化的資料。
using var verifyDb = database.CreateContext();
```

`using var` 在 scope 結束時 Dispose；先建立 database 再建立 context，結束時以反向順序清理。

### EnsureCreated 與 Migrate

| 方法 | 用途 |
|---|---|
| EnsureCreated() | 直接依 EF Core Model 建立 schema；快速、適合全新測試 DB |
| MigrateAsync() | 依 migration history 套用資料庫版本變更 |

本次使用 EnsureCreated，所以可驗證目前 schema 與資料規則，但不能證明 migration 升級路徑可正常執行。Migration 測試屬於另外的整合測試範圍。

## 6. Database Integration Tests

| 檔案 | 案例數 | 內容 |
|---|---:|---|
| SqliteDatabaseSetupTests.cs | 1 | DB 建立、基本可用性 |
| ProductDatabaseTests.cs | 4 | Create、Read、Update、Delete |
| DatabaseConstraintTests.cs | 3 | FK、Cascade Delete、Composite Unique |

### 透過另一個 Context 驗證持久化

```csharp
[Fact]
public async Task Product_ShouldBePersisted_WhenSaved()
{
    using var database = new SqliteTestDatabase();
    using (var db = database.CreateContext())
    {
        db.Products.Add(new Product
        {
            Title = "Mechanical Keyboard",
            Price = 1500m,
            Stock = 10,
            Category = "electronics"
        });
        await db.SaveChangesAsync();
    }

    using var verifyDb = database.CreateContext();
    var products = await verifyDb.Products.AsNoTracking().ToListAsync();
    var product = Assert.Single(products);
    Assert.True(product.Id > 0);
    Assert.Equal("Mechanical Keyboard", product.Title);
    Assert.Equal(1500m, product.Price);
}
```

此為可複習的 CRUD 範例。需要引用 EF Core、Domain 與 TestInfrastructure 命名空間。`AsNoTracking()` 不追蹤讀取到的 entity；搭配新 DbContext 避免只驗證原本記憶體中的物件。這不等於測試磁碟永久儲存或重啟後資料保存。

### 資料庫規則

- FK：不存在 ProductId 的 CartItem 不可儲存；EF Core 拋出 DbUpdateException，SQLite extended error code 為 787。
- Cascade Delete：刪除 Product 後，其相關 CartItem 一併刪除。
- Composite Unique：同一 `(CartKey, ProductId)` 不可新增重複紀錄；SQLite extended error code 為 2067。

```csharp
var exception = await Assert.ThrowsAsync<DbUpdateException>(
    () => db.SaveChangesAsync());
var sqliteException = Assert.IsType<SqliteException>(exception.InnerException);
Assert.Equal(19, sqliteException.SqliteErrorCode);
Assert.Equal(787, sqliteException.SqliteExtendedErrorCode); // FK
```

錯誤碼 assertion 能辨識真正的 constraint failure，而不是任何 DB 錯誤都算測試通過。Unique constraint 案例改驗證 2067。`Foreign Keys=True` 明確啟用 FK。

不建議為了測 EF Core 查詢而 Mock 整個 DbSet：那通常會驗證記憶體集合的 LINQ，而非資料庫翻譯與約束。也不必把每個 EF Core 內建功能獨立寫成測試；重點是應用程式所依賴的 schema 規則。

## 7. WebApplicationFactory 與 DI Override

### HTTP Integration Test 的執行路徑

```text
xUnit Test
  → HttpClient
  → WebApplicationFactory / TestServer
  → ASP.NET Core Middleware / Routing / Validation
  → Minimal API Handler
  → DI 注入 AppDbContext
  → SQLite In-Memory
  → HTTP Response / JSON / Cookie
  → Assertions
```

不需要先手動 `dotnet run`、啟動 Docker 或真的監聽 TCP port。TestServer 是測試中的 HTTP host，不代表經過真實網路、TLS 或瀏覽器。

在正式 `Program.cs` 最後，`app.Run();` 之後加入：

```csharp
public partial class Program { }
```

Top-level statements 會生成 Program 型別，此宣告使測試專案能使用 `WebApplicationFactory<Program>`。

### CustomWebApplicationFactory.cs

位置：`RazorCommerceLab.Tests/TestInfrastructure/CustomWebApplicationFactory.cs`。核心設定整理如下（保留實作中的隔離防護）。

```csharp
using System.Data.Common;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Infrastructure;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.Hosting;
using RazorCommerceLab.Infrastructure.Persistence;

namespace RazorCommerceLab.Tests.TestInfrastructure;

public sealed class CustomWebApplicationFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        base.ConfigureWebHost(builder);

        // 測試專用設定：停用 migration，替換正式資料庫連線字串。
        builder.ConfigureAppConfiguration((_, configuration) =>
        {
            configuration.AddInMemoryCollection(new Dictionary<string, string?>
            {
                ["Database:AutoMigrate"] = "false",
                ["ConnectionStrings:DefaultConnection"] = "Data Source=:memory:"
            });
        });

        builder.ConfigureTestServices(services =>
        {
            // 移除正式 DbContext 與舊 options 設定，避免舊設定殘留。
            services.RemoveAll<AppDbContext>();
            services.RemoveAll<DbContextOptions<AppDbContext>>();
            services.RemoveAll<IDbContextOptionsConfiguration<AppDbContext>>();

            // 每一個 Test Host 都有獨立的 Singleton connection。
            services.AddSingleton<DbConnection>(_ =>
            {
                var connection = new SqliteConnection(
                    "Data Source=:memory:;Foreign Keys=True");
                connection.Open();
                return connection;
            });

            // DbContext 維持 Scoped，不是 Singleton。
            services.AddDbContext<AppDbContext>((provider, options) =>
            {
                var connection = provider.GetRequiredService<DbConnection>();
                options.UseSqlite(connection);
            });
        });
    }

    protected override IHost CreateHost(IHostBuilder builder)
    {
        var host = base.CreateHost(builder);
        try
        {
            using var scope = host.Services.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
            var connection = db.Database.GetDbConnection();

            // 防止測試意外連到正式 DB。
            if (connection is not SqliteConnection sqliteConnection)
                throw new InvalidOperationException("Test database must use SQLite.");

            var settings = new SqliteConnectionStringBuilder(
                sqliteConnection.ConnectionString);
            if (settings.DataSource != ":memory:")
                throw new InvalidOperationException("Test database must use SQLite In-Memory.");

            if (sqliteConnection.State != System.Data.ConnectionState.Open)
                throw new InvalidOperationException("SQLite In-Memory connection must remain open.");

            db.Database.EnsureCreated();
        }
        catch
        {
            host.Dispose();
            throw;
        }
        return host;
    }
}
```

每個 test 建立自己的 factory；同一 factory 的各個 HTTP request 使用 scoped DbContext，但共享同一 DB connection。Factory Dispose 時由 host 清理 DI 管理的 connection。這是本次循序 HTTP 測試的設計，不能直接拿來驗證高併發 DB 存取。

曾遇到 `SqliteConnection.DataSource` 在開啟 in-memory connection 後回傳空值的情況。隔離 guard 改為以 `SqliteConnectionStringBuilder(connection.ConnectionString).DataSource` 判斷 `:memory:`，並驗證連線已開啟。

### 最初的兩個 HTTP 測試

- `WebApplicationFactoryTests`：未知路由應回傳 404，證明 Host、routing、middleware 可用。
- `DatabaseOverrideTests`：透過 DI 取得 DbContext，驗證 SQLite in-memory、已開啟、CanConnect、初始 Products 為空及 API 可回應。避免後續測試誤用正式 DB。

## 8. Product API 與 Regression Test

`ProductApiTests.cs`：共 7 個測試。每個測試建立 factory、client 並 seed 獨立測試資料；透過 `factory.Services.CreateScope()` 取得 DbContext，寫入資料後 `SaveChangesAsync()`。

測試資料：30 筆商品；ID 1 Mechanical Keyboard、2 Wireless Mouse（描述含 Keyboard）、3 Laptop Stand（品牌 KeyboardWorks）、4～6 beauty 類商品、7～30 furniture。

| 案例 | 主要驗證 |
|---|---|
| GetProducts_ShouldReturnDefaultPage | page=1、pageSize=12、total=30、totalPages=3、IDs 1～12 |
| GetProducts_ShouldReturnRequestedPage | page=2、pageSize=10、IDs 11～20 |
| GetProducts_ShouldFilterByKeyword | keyword=Keyboard，Title/Description/Brand 對應 IDs 1、2、3 |
| GetProducts_ShouldFilterByCategory | category=beauty，IDs 4、5、6 |
| GetProductById_ShouldReturnProduct_WhenProductExists | HTTP 200、DTO 欄位 |
| GetProductById_ShouldReturnNotFound_WhenProductDoesNotExist | HTTP 404、錯誤訊息 |
| GetProducts_ShouldUseDefaultPagination_WhenOnlyCategoryIsProvided | 只帶 category 時仍套用預設分頁 |

典型寫法（假設已 seed 測試資料）：

```csharp
using var response = await client.GetAsync("/api/products?category=beauty");
Assert.Equal(HttpStatusCode.OK, response.StatusCode);
var result = await response.Content.ReadFromJsonAsync<PagedResult<ProductDto>>();
Assert.NotNull(result);
Assert.Equal(1, result.Page);
Assert.Equal(12, result.PageSize);
Assert.Equal(3, result.TotalItems);
Assert.Equal(1, result.TotalPages);
Assert.Equal(new[] { 4, 5, 6 }, result.Items.Select(p => p.Id));
```

HTTP 200 不足以證明資料正確，還應驗證分頁 metadata、排序及實際回傳項目。

Regression Test（回歸測試）不是特定技術，而是將曾經發生的 bug 轉為可重複的測試。本次 Product API 曾有只傳 category 而未提供分頁參數的問題，因此特別保留該 request，不只測有明確 page/pageSize 的正常情況。

## 9. Cart API、Cookie 與 Persistence

`CartApiTests.cs` 共 18 個測試（9 個基本功能、5 個 Cookie/State、4 個 Persistence）。測試資料包括 ID 1 Mechanical Keyboard（1500m、庫存 10）與 ID 2 Wireless Mouse（800m、庫存 20）。

### API 基本行為（Step 16-13，9 個）

| Request / 情境 | 預期 |
|---|---|
| GET /api/cart，無購物車 | 空 Items、TotalQuantity=0、TotalAmount=0 |
| POST /api/cart/items，商品存在 | 加入商品並回傳更新後的 CartResponse |
| POST 同商品 | 合併數量，不增加不同商品項目 |
| PUT /api/cart/items/1 | 以指定數量取代舊數量，不是累加 |
| DELETE /api/cart/items/1 | 只移除指定商品 |
| DELETE /api/cart | 清空購物車 |
| POST 不存在的商品 | 404 |
| POST 數量超過庫存 | 400 |
| POST 原本數量加新數量超過庫存 | 400，原數量不變 |

```csharp
// 同一 client 會保留 Cart Cookie；先加入 2，再加入 3。
using var first = await client.PostAsJsonAsync("/api/cart/items",
    new AddCartItemRequest { ProductId = 1, Quantity = 2 });
Assert.Equal(HttpStatusCode.OK, first.StatusCode);

using var second = await client.PostAsJsonAsync("/api/cart/items",
    new AddCartItemRequest { ProductId = 1, Quantity = 3 });
Assert.Equal(HttpStatusCode.OK, second.StatusCode);
var cart = await second.Content.ReadFromJsonAsync<CartResponse>();
Assert.NotNull(cart);
var item = Assert.Single(cart.Items);
Assert.Equal(1, item.ProductId);
Assert.Equal(5, item.Quantity);
Assert.Equal(7500m, item.LineTotal);
Assert.Equal(5, cart.TotalQuantity);
Assert.Equal(7500m, cart.TotalAmount);
```

可使用 `ReadCartResponseAsync`、`AddItemAsync`、`GetCartAsync`、`AssertEmptyCart` 等 helper 減少重複；helper 仍需明確驗證 HTTP Status Code，不要只反序列化 JSON。

### Cookie / State Test（Step 16-14，5 個）

購物車使用 `razor_commerce_cart` Cookie 識別匿名使用者，資料存於 SQLite。Cookie 並非完整購物車資料。

| 案例 | 驗證 |
|---|---|
| GET 空購物車 | 不產生 Cart Cookie |
| 首次 POST，HTTP | Cookie Secure=false |
| 首次 POST，HTTPS | Cookie Secure=true |
| 同 client 再 POST | 沿用 Cookie，不重新發出 Cart Cookie |
| 同 factory、不同 client | A/B 購物車隔離；清空 A 不影響 B |

Cookie 檢查：Name、GUID N 格式、HttpOnly、SameSite=Lax、Secure、Path=/、Expires 約 30 天。

```csharp
// 用 Theory 針對 HTTP / HTTPS 的不同 Request Scheme 驗證 Secure。
using var client = factory.CreateClient(new WebApplicationFactoryClientOptions
{
    BaseAddress = new Uri(baseAddress),
    HandleCookies = true
});
// 發送 POST 後取得真正的 Set-Cookie response header。
var cookie = Assert.Single(response.Headers.GetValues("Set-Cookie")
    .Select(SetCookieHeaderValue.Parse)
    .Where(c => c.Name.ToString() == "razor_commerce_cart"));
Assert.True(cookie.HttpOnly);
Assert.Equal(Microsoft.Net.Http.Headers.SameSiteMode.Lax, cookie.SameSite);
Assert.Equal(expectedSecure, cookie.Secure);
Assert.Equal("/", cookie.Path.ToString());
Assert.True(Guid.TryParseExact(cookie.Value.ToString(), "N", out _));
```

上面是 Cookie assertion 片段；需要 `Microsoft.AspNetCore.Mvc.Testing` 與 `Microsoft.Net.Http.Headers`。Expires 應使用合理時間範圍，例如執行當下 +29 到 +31 天，不應與當下精確時間相等。

TestServer 的 HTTPS BaseAddress 模擬 request scheme，不代表驗證真實 TLS 握手。`IsEssential` 是 ASP.NET Core CookieOptions 的行為設定，不是 Set-Cookie header 的屬性。

### Persistence（Step 16-15，4 個）

API 回傳正確 JSON 不代表 DB 一定正確。使用另一個 DI scope / DbContext、`AsNoTracking()` 讀取 CartItems：

```csharp
private static async Task<List<CartItem>> ReadCartItemsFromDatabaseAsync(
    CustomWebApplicationFactory factory)
{
    using var scope = factory.Services.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    return await db.CartItems.AsNoTracking()
        .OrderBy(item => item.Id).ToListAsync();
}
```

| 案例 | DB Assertions |
|---|---|
| MergeQuantityWithoutCreatingDuplicateRecords | 相同商品只存在一筆，Id、CartKey、ProductId、CreatedAt 不變，Quantity 2→5 |
| UpdateExistingRecord_WhenQuantityIsChanged | 原紀錄數量變成 4，不另外新增，保留識別欄位 |
| DeleteRecordsWithoutRemovingProducts | 刪除指定 CartItem、清空 CartItems，Products 保留 |
| PreserveRecord_WhenStockValidationFails | 原數量 8；POST +3 與 PUT 11 皆失敗，所有原紀錄欄位及時間不變 |

對成功更新可檢查 UpdatedAt 不早於原值（時間精度可能相同）；對被拒絕的操作則應保持原紀錄不變。使用真實資料庫 assertion 驗證 side effect，而非只測 response。

## 10. Admin CRUD API

`AdminProductApiTests.cs`：1 個 lifecycle integration test，依序 POST → GET → PUT → GET → DELETE → GET。

| 步驟 | HTTP / DB 檢查 |
|---|---|
| POST /api/admin/products | 201 Created、新 Id、Location、trim、optional 欄位 fallback、DB 存在 |
| GET /api/admin/products/{id} | 200、DTO 與新增結果一致 |
| PUT /api/admin/products/{id} | 200、所有可編輯欄位更新、Id 與 CreatedAt 不變 |
| GET 更新後資料 | 200、DTO 與更新結果一致 |
| DELETE /api/admin/products/{id} | 204、空 response body、DB 紀錄移除 |
| GET 已刪除 Id | 404 |

`ExternalId`、`ImageUrlsJson`、`CreatedAt` 屬於不應被後台表單任意覆寫的系統資料。本次同時驗證 API contract 與 DB 資料一致性。

一個 lifecycle test 可以依序呼叫多個 API（同一情境內有因果關係），但不應將步驟拆成互相依賴、需要固定執行順序的不同 xUnit tests。這個測試也不代表已覆蓋所有不存在 Id、權限或 cascade 情境。

## 11. Request Validation

`ValidationApiTests.cs`：11 個案例。

| 類型 | 無效輸入 / 行為 |
|---|---|
| POST Admin 商品（7 組） | Title 空、Title 121 字元、Price=-100、Stock=-1、Rating=6、DiscountPercentage=101、Category 空 |
| PUT Admin 商品（1 組） | 無效 Price，驗證原有商品完整保留 |
| POST Cart（3 組） | ProductId=0、Quantity=0、Quantity=100 |

### Request validation vs Business rule

- Request validation：資料形狀、Required、StringLength、Range 等；由 DTO / framework 驗證。
- Business rule：商品存在、庫存是否足夠、同購物車總量等；需要查詢狀態，由業務邏輯判斷。

Cart validation test 將商品庫存 seed 為 200，避免 `Quantity=100` 同時觸發庫存不足，才能清楚驗證 DTO 的 1～99 規則。每次只修改一個無效欄位，讓錯誤原因可辨識。

### TheoryData 與 JSON request

本次複雜商品資料使用 `TheoryData<string, string, string>`：預期欄位、預期訊息、序列化後的 JSON。這樣可避免 xUnit v2 discovery 對自訂物件參數的序列化限制。

```csharp
// 摘錄示意：CreateProductRequest() 為共用有效 request factory。
public static TheoryData<string, string, string> InvalidProductRequests => new()
{
    {
        nameof(AdminProductWriteRequest.Title),
        "title 為必填欄位。",
        JsonSerializer.Serialize(CreateProductRequest(title: ""), JsonSerializerOptions.Web)
    },
    {
        nameof(AdminProductWriteRequest.Price),
        "price 必須介於 0 到 99999999。",
        JsonSerializer.Serialize(CreateProductRequest(price: -100m), JsonSerializerOptions.Web)
    }
};
```

序列化完成的 JSON 應使用 `new StringContent(requestJson, Encoding.UTF8, "application/json")` 搭配 `PostAsync`。不能再使用 `PostAsJsonAsync(url, requestJson)`，否則字串會被再次序列化，而不是送出原本 JSON object。

### 驗證錯誤 response 的 helper

```csharp
private static async Task AssertValidationErrorAsync(
    HttpResponseMessage response, string expectedField, string expectedMessage)
{
    Assert.Equal(HttpStatusCode.BadRequest, response.StatusCode);
    Assert.Equal("application/json", response.Content.Headers.ContentType?.MediaType);

    var body = await response.Content.ReadAsStringAsync();
    var problem = JsonSerializer.Deserialize<HttpValidationProblemDetails>(
        body, JsonSerializerOptions.Web);
    Assert.NotNull(problem);

    // 本次實際 response 未必有 status 屬性；HTTP status 才是主要依據。
    if (problem!.Status.HasValue)
        Assert.Equal(400, problem.Status.Value);

    var error = Assert.Single(problem.Errors);
    var actualField = error.Key.Split('.').Last();
    Assert.Equal(expectedField, actualField, ignoreCase: true);
    Assert.Contains(expectedMessage, error.Value);
}
```

本次實際格式（簡化）：

```json
{
  "title": "One or more validation errors occurred.",
  "errors": {
    "Quantity": ["quantity 必須介於 1 到 99。"]
  }
}
```

最初 11 個新測試皆失敗，原因是測試假定 Content-Type 為 `application/problem+json` 且 body 必須含 `status=400`，但現有 `AddValidation()` 設定實際回傳 `application/json`，且未提供 status。原先 43 個測試仍通過。修正測試預期後，11/11 與全專案 54/54 通過，沒有為了通過測試修改正式 API。

這不代表所有 ASP.NET Core Validation Response 都固定為 `application/json`；應依專案 middleware、ProblemDetails 設定與 API contract 判斷。

最後也要驗證 DB：無效 POST 不新增紀錄，無效 PUT 不修改任何原商品欄位。精確中文字串 assertion 適合有固定錯誤文案契約時；若文字只是顯示用途，未來可考慮更穩定的錯誤代碼或欄位驗證。

## 12. Razor Page Handler

`RazorPageHandlerTests.cs`：2 個案例，針對 `Pages/Admin/Products/Create.cshtml.cs` 的 `CreateModel.OnPostAsync`，直接實例化 PageModel，不啟動 TestServer。

- 有效 ModelState：新增 Product、保存 DB、設定 TempData StatusMessage、RedirectToPageResult 指向 `/Admin/Products/Index`。
- 無效 ModelState：回傳 PageResult、保留表單輸入與錯誤、不寫入 DB、不設定成功訊息。

### 建立 PageContext 與 TempData

```csharp
private static CreateModel CreatePageModel(AppDbContext db)
{
    var httpContext = new DefaultHttpContext();
    var modelState = new ModelStateDictionary();
    var actionContext = new ActionContext(httpContext, new RouteData(),
        new PageActionDescriptor(), modelState);
    var viewData = new ViewDataDictionary(new EmptyModelMetadataProvider(), modelState);
    var pageContext = new PageContext(actionContext) { ViewData = viewData };
    var tempData = new TempDataDictionary(httpContext, new TestTempDataProvider());

    return new CreateModel(db) { PageContext = pageContext, TempData = tempData };
}

private sealed class TestTempDataProvider : ITempDataProvider
{
    public IDictionary<string, object> LoadTempData(HttpContext context)
        => new Dictionary<string, object>();

    public void SaveTempData(HttpContext context, IDictionary<string, object> values)
    {
        // 測試只需要本次 Handler 的 TempData，不做跨 request 保存。
    }
}
```

相關命名空間：`Microsoft.AspNetCore.Http`、`.Mvc`、`.Mvc.ModelBinding`、`.Mvc.RazorPages`、`.Mvc.ViewFeatures`、`Microsoft.AspNetCore.Routing`。PageContext 與 ViewData 共用同一 ModelStateDictionary，避免手動加入的錯誤無法反映在 Handler。

```csharp
// 假設已建立 database、db、pageModel，並設定有效 Input。
var result = await pageModel.OnPostAsync(CancellationToken.None);
var redirect = Assert.IsType<RedirectToPageResult>(result);
Assert.Equal("/Admin/Products/Index", redirect.PageName);
Assert.Equal("商品「Mechanical Keyboard」已新增。", pageModel.TempData.Peek("StatusMessage"));
// 另用 fresh DbContext 驗證資料。
```

無效 ModelState 模擬：

```csharp
// 在另一個獨立測試中。
pageModel.Input.Title = string.Empty;
pageModel.ModelState.AddModelError("Input.Title", "請輸入商品名稱。");
Assert.False(pageModel.ModelState.IsValid);
var result = await pageModel.OnPostAsync(CancellationToken.None);
Assert.IsType<PageResult>(result);
Assert.False(pageModel.ModelState.IsValid);
Assert.Null(pageModel.TempData.Peek("StatusMessage"));
// 確認原輸入保留，並以 fresh DbContext 驗證 Products.CountAsync() == 0。
```

### Handler 不等於 HTML 測試

直接呼叫 `OnPostAsync` 不會自動執行 model binding、DataAnnotations validation、anti-forgery 或完整 Razor rendering；手動 ModelState 是模擬框架已判定輸入錯誤。本次也沒有驗證真正 redirect 後的 HTTP response 或 TempData 跨 request 保存。

若要測 HTML，可使用 WebApplicationFactory 發送 GET，再透過 HTML parser（如 AngleSharp）驗證 DOM 結構與資料。若需要瀏覽器操作、JavaScript、表單提交或視覺驗證，可另做 Playwright E2E。這些工具沒有加入本次專案。

## 13. 低價值測試與測試策略

Step 16-19 不增加測試，而是學習評估風險與維護成本。

| 通常低價值 | 更有價值的測試 |
|---|---|
| 單純 DTO / Entity getter、setter、constructor | mapping、輸入正規化、API contract |
| List.Add 或 LINQ Where 的框架行為 | 購物車合併、搜尋及分頁業務行為 |
| EF Core 內建方法本身 | 專案的 FK、Unique、Cascade 與持久化 |
| 只呼叫方法、沒有 assertion | 明確驗證輸出、錯誤及 side effect |
| 依賴 private method 或 implementation details | 公開行為、重要不變條件 |

`Assert.Same` 會限制物件參考必須一致；如果真正需求只是表單內容不變，直接驗證內容通常更合理。精確比對錯誤文案也要看是否屬於穩定契約。測試有重疊不一定要刪除：Unit 可快速定位問題，Integration 則驗證多個元件的契約；這次為學習保留現有案例。

Mock / Stub 應用於外部依賴、時間、外部 API 等不穩定因素，而非把所有東西都替換掉。本次使用真實 SQLite 與輕量 TempData Stub，沒有新增全面 Mock framework。

## 14. Code Coverage

### 指標

| 指標 | 意義 |
|---|---|
| Line Coverage | 執行過的可測量程式碼行 / 可測量行總數 |
| Branch Coverage | 執行過的分支 / 可測量分支總數 |
| Method Coverage | 至少部分執行的方法 / 可測量方法總數 |
| Full Method Coverage | 所有可測量行均執行的方法 / 可測量方法總數（本次 ReportGenerator） |

空白、註解不等於可測量行；實際計數由編譯器 sequence points 與工具決定。100% Line Coverage 不代表 100% Branch Coverage；兩者都 100% 也不能證明所有輸入、狀態、並行操作或 assertion 都正確。

### 工具流程

```text
 dotnet test + xUnit
     → Coverlet Collector (XPlat Code Coverage)
     → coverage.cobertura.xml
     → ReportGenerator
     → index.html + Summary.txt
```

先檢查是否已有 `coverlet.collector`，缺少時才安裝：

```powershell
dotnet add .\RazorCommerceLab.Tests\RazorCommerceLab.Tests.csproj package coverlet.collector
```

### coverage.runsettings

位置：Repository Root，與 `RazorCommerceLab.slnx` 同一層。完整路徑為 `D:\csharp-learning-lab\razor-commerce-lab02\coverage.runsettings`。本次採用已成功解析的 XML 形式，省略可選的 XML declaration。

```xml
<RunSettings>
    <DataCollectionRunSettings>
        <DataCollectors>
            <DataCollector friendlyName="XPlat Code Coverage">
                <Configuration>
                    <!-- Cobertura XML 格式 -->
                    <Format>cobertura</Format>
                    <!-- 只測量正式網站 Assembly -->
                    <Include>[RazorCommerceLab]*</Include>
                    <!-- 排除測試 Assembly -->
                    <IncludeTestAssembly>false</IncludeTestAssembly>
                </Configuration>
            </DataCollector>
        </DataCollectors>
    </DataCollectionRunSettings>
</RunSettings>
```

第一次建立 baseline 不額外排除 Migrations、Razor Pages 或自動產生的程式碼；實際納入項目還受 Coverlet 預設設定影響。

### 收集 Coverage（PowerShell，Repository Root）

```powershell
$runId = Get-Date -Format "yyyyMMdd-HHmmss"
$resultsDir = ".\TestResults\coverage-$runId"

dotnet test .\RazorCommerceLab.Tests\RazorCommerceLab.Tests.csproj `
    --collect:"XPlat Code Coverage" `
    --settings .\coverage.runsettings `
    --results-directory $resultsDir > .\result.txt

$testExitCode = $LASTEXITCODE
Get-Content .\result.txt -Tail 20
if ($testExitCode -ne 0) { throw "Tests failed: $testExitCode" }

$coverageFiles = @(Get-ChildItem -Path $resultsDir -Recurse -Filter coverage.cobertura.xml)
if ($coverageFiles.Count -ne 1) { throw "Expected exactly one coverage XML." }
$coverageFile = $coverageFiles[0].FullName
```

不同 run 使用不同資料夾，避免合併不同版本程式的 coverage。若已關閉 Terminal，變數不再存在，需要重新指定 XML 路徑，而不是重新跑全部測試才能產生 HTML。

### ReportGenerator

本次成功安裝 Global Tool 5.6.1。尚未安裝才執行：

```powershell
dotnet tool install --global dotnet-reportgenerator-globaltool
Get-Command reportgenerator
```

同一 Terminal 接續：

```powershell
$reportDir = ".\coverage-report\$runId"
reportgenerator `
    "-reports:$coverageFile" `
    "-targetdir:$reportDir" `
    "-reporttypes:Html;TextSummary" `
    "-title:RazorCommerceLab Code Coverage"

Invoke-Item (Join-Path $reportDir "index.html")
Get-Content (Join-Path $reportDir "Summary.txt")
```

本次實際 XML：`TestResults/coverage-20261201-022551/5cc2bd3e-86c1-4afb-8fe2-56320599fcdf/coverage.cobertura.xml`。

報告目錄：`coverage-report/20261201-022551/`。HTML 可以直接在瀏覽器開啟，不必啟動網站。ReportGenerator 只讀既有 XML，不需要重新執行 xUnit。

### 如何閱讀及排除 Coverage

先看整體統計，再看重要 Class / Method / Source line；綠色代表曾執行、紅色代表未執行、黃色通常表示部分分支尚未執行（以報告圖例為準）。不要為了刷百分比把重要程式碼排除。

未來若需要排除 generated files，可在 Configuration 加入（本次未套用）：

```xml
<ExcludeByFile>**/obj/**/*.cs,**/Migrations/*.Designer.cs,**/Migrations/*ModelSnapshot.cs</ExcludeByFile>
```

若特定 class 或 method 確實不需統計，也可考慮 `System.Diagnostics.CodeAnalysis.ExcludeFromCodeCoverageAttribute`；應記錄排除理由，並確認工具支援範圍。不要把尚未測試的真正商業邏輯標為排除。改變設定後必須重新收集才能得到新的基準。

## 15. 實際 Coverage 結果

本次 56 個測試全數通過。兩套工具的整體統計略有差異，保留原始數字，不混用分母。

| 指標 | Coverlet XML | ReportGenerator 5.6.1 |
|---|---:|---:|
| Line Coverage | 46.04% | 46.9% |
| Covered / Coverable lines | 1274 / 2767 | 1324 / 2822 |
| Uncovered lines | 1493 | 1498 |
| Branch Coverage | 25.26% | 26.5% |
| Covered / total branches | 97 / 384 | 104 / 392 |
| Method Coverage | 未直接提供 | 56.9% (155/272) |
| Full Method Coverage | 未直接提供 | 52.2% (142/272) |

ReportGenerator 顯示 1 assembly、52 classes、45 files；兩工具彙整統計差異的確切原因未確認。

### 核心檔案（原始 XML，依 filename 與 line number 彙整）

| 檔案 | Lines covered / total | Line % | Branches covered / total | Branch % |
|---|---:|---:|---:|---:|
| ProductFormHelper.cs | 87/87 | 100% | 8/8 | 100% |
| ProductEndpoints.cs | 135/145 | 93.10% | 11/14 | 78.57% |
| CartEndpoints.cs | 337/366 | 92.08% | 25/30 | 83.33% |
| AdminProductEndpoints.cs | 203/217 | 93.55% | 16/22 | 72.73% |
| 三個核心 Endpoint 合計 | 675/728 | 92.72% | 52/66 | 78.79% |
| AppDbContext.cs | 76/76 | 100% | 0/0 | N/A |
| Create.cshtml.cs | 22/34 | 64.71% | 2/2 | 100% |
| SeedEndpoints.cs | 8/186 | 4.30% | 0/16 | 0% |

核心 Endpoint 是上述 Product、Cart、Admin 三個檔案，並非所有 API 或整個網站。ReportGenerator 的 Class Summary 顯示 Product 93.1%、Cart 92.0%、Admin 93.5%、Helper 100%；因顯示精度不同，百分比小數位略有差異。

### Coverage 缺口與優先順序

- Product / Cart / Admin API 已涵蓋主要成功與失敗流程，但仍有未執行分支；例如 Update/Delete 查無紀錄、購物車不存在等情境可依風險補強。
- ProductFormHelper：本次行與分支全覆蓋，但不能證明所有輸入組合都正確。
- CreateModel：只測 OnPostAsync，OnGet 沒測，因此整個 Class 不是 100%。
- Razor PageModels：多數為 0%，包括購物車、前台商品列表、詳細資料、後台編輯／刪除。API 測試不會自動涵蓋各自獨立的 Page Handler 邏輯。
- SeedEndpoints、DummyJsonProductClient：外部商品匯入流程未完整測試。未來可以用替代 HttpMessageHandler 模擬外部 response，而非依賴真實外部網路。
- EF Core Migrations：使用 EnsureCreated，未執行 migration history。
- Source Generator：Validation 自動產生的程式碼被統計進 Assembly，不值得為了 100% 特別測框架生成的每個分支。
- JavaScript、CSS、瀏覽器互動不在本次 .NET Coverage 範圍內。

若未來重構，可將 Cart API 和 Razor PageModel 共通商業邏輯抽成 CartService；先測共同規則，再測各入口的整合行為。這只是後續方向，不是本次已實作的功能。

本次學習已完成，不必為了達到 100% 追加大量測試。若網站將來用於正式商業用途，仍應依權限、資料完整性、錯誤處理等風險補足測試，而非僅依本次成果宣稱 production-ready。

## 16. 常用指令與維護備忘

### 執行測試

```powershell
# 在 Repository Root 執行全部測試
dotnet test .\RazorCommerceLab.slnx

# 只測指定 Class
dotnet test .\RazorCommerceLab.Tests\RazorCommerceLab.Tests.csproj `
    --filter "FullyQualifiedName~CartApiTests"

# 只測指定 Method（名稱部分比對）
dotnet test .\RazorCommerceLab.Tests\RazorCommerceLab.Tests.csproj `
    --filter "FullyQualifiedName~GetProducts_ShouldUseDefaultPagination_WhenOnlyCategoryIsProvided"

# 列出可執行的測試
dotnet test .\RazorCommerceLab.Tests\RazorCommerceLab.Tests.csproj --list-tests

# 文字測試紀錄：stdout 覆蓋或附加
dotnet test .\RazorCommerceLab.slnx > .\result.txt
dotnet test .\RazorCommerceLab.slnx >> .\result.txt
Get-Content .\result.txt -Tail 20
```

`>`/`>>` 是 Success Stream；`*>`/`*>>` 是所有可重導向 stream。在 PowerShell 7.4+，原生指令的 stdout 直接重導向可保留原始 bytes；合併 stderr 等 stream 則可能經過文字解碼／編碼，造成中文亂碼。這是本次使用 `>>` 正常、`*>` 可能亂碼的原因之一，不是已確定本機的 code page 問題。

可檢查 `[Console]::OutputEncoding`、`$OutputEncoding`、`chcp`。若確定外部程式使用 UTF-8，可嘗試設定 `[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)`；`$OutputEncoding` 主要控制 PowerShell 傳給外部程式的文字編碼。單純重寫成 UTF-8 無法復原已錯誤解碼的字元。

### Git / Docker 中與測試相關的忽略規則

`.gitignore` 應保留測試原始碼、`.csproj`、`coverage.runsettings` 與學習文件，只忽略產物。以下是測試部分，不是完整 ignore 檔案：

```gitignore
TestResults/
*.trx
coverage/
coverage-report/
CoverageReport/
coverage.json
coverage.xml
coverage.*.xml
coverage.info
*.coverage
*.coveragexml
/result.txt
/result(*).txt
/error.txt
/test-result*.txt
```

`.dockerignore`（目前 Dockerfile 只 restore/publish 正式網站專案）：

```dockerignore
RazorCommerceLab.Tests/
**/TestResults
**/coverage-report
**/coverage
**/CoverageReport
**/*.trx
**/coverage.*.xml
result.txt
result(*).txt
error.txt
```

若未來 Docker build 內需要執行測試，就不能排除測試專案。這次不需要將生成 HTML、XML、暫存測試結果提交 Git。若報告作為正式發布 artifact，可由 CI/CD 留存而非提交至 source repository。

```powershell
git check-ignore -v result.txt
git check-ignore -v coverage-report/index.html
git ls-files -ci --exclude-standard
```

`.gitignore` 不會取消已追蹤檔案；若需取消追蹤特定結果檔，可用 `git rm --cached -- result.txt`，本機檔案保留。避免為單一檔案重新索引整個 repository。

### 維護流程

修改程式 → 執行相關測試 → 執行全套測試 → 確認通過 → Git Commit。Coverage 視需要在完整測試後執行，並保留一致統計範圍作比較。本次尚未確認本機最新 README / Git Commit 的實際狀態。

## 17. 踩坑紀錄與複習檢查

| 問題 | 原因 / 處理方式 |
|---|---|
| 刪除 using Xunit 仍可編譯 | 可能已全域匯入；確認 csproj 或 GlobalUsings.g.cs |
| Assert.Equal 字串不同 | 先查看 expected / actual 與 stack trace，不盲目改 assertion |
| In-memory DB 在 Context 換掉後消失 | 維持同一 open SqliteConnection |
| Test Host 的 DB 隔離 guard 判斷失敗 | 使用 SqliteConnectionStringBuilder 解析 ConnectionString，而非只看 DataSource property |
| 11 個 Validation tests 同時失敗 | 預期 Content-Type 不符合實際；body status 也不是必有欄位 |
| JSON 字串再次序列化 | 已序列化 JSON 使用 StringContent + PostAsync |
| Terminal 中文亂碼 | 檢查 native output / PowerShell stream 的 encoding，不等於 API response 損壞 |
| `Unexpected XML declaration` | XML declaration 前有空白；移至第一個字元或省略 declaration |
| ReportGenerator 找不到 ValidatableInfoResolver.g.cs | Source Generator 程式碼未必寫入硬碟；統計仍可生成，無法顯示該原始碼逐行內容 |
| Coverlet 與 ReportGenerator 百分比不同 | 彙整計數有差異；保留各自統計，不混用分母；成因尚未核實 |
| 56/56 Passed 但整體 Coverage 不到 50% | 測試通過率與程式碼覆蓋率不同；Razor、Migration、Seed 等不在主要測試範圍 |

### 自我複習問題

1. 為何測試專案需要 ProjectReference，但正式專案不需要引用 Xunit？
2. 一個 method 是否一定只需要一個 test？如何選擇測試情境？
3. 為何不能讓測試 B 依賴測試 A 的資料？
4. SQLite In-Memory 與 EF Core InMemory 有何差異？
5. 為何 DbContext 是 scoped，而 SQLite connection 在單一 Test Host 中是 singleton？
6. EnsureCreated 能否證明 Migration History 正確？
7. 為何不能只 Assert HTTP 200？何時要增加 DB Assertion？
8. 如何測試 Cookie 是否隔離兩個使用者？
9. Request Validation 與 Business Rule Validation 有何差異？
10. 直接呼叫 Razor Page Handler 是否會執行 model binding 和完整 HTML rendering？
11. 為何測試過所有程式碼行不代表所有分支都正確？
12. 哪些 Coverage 缺口應補測，哪些是合理排除或暫不納入的範圍？

答案分別位於前面第 2～15 節。最重要的原則：**測試重要行為、隔離環境、驗證副作用，使用 Coverage 找出風險，而非追求漂亮的數字。**

---

### 整理依據與限制

- `規劃xUnit測試.txt`：實際採用的 Step 16-1～16-20 順序。
- `dotnet-core-unit-test.md`：前一個網站開發討論串的測試交接；早期 Step 編號與最終計畫不同，本筆記採用後者。
- `razor-commerce-lab02(1).zip`：正式網站原始碼的較早快照，不含最後的測試專案。
- 本討論串中的實作與執行紀錄、`result.txt`、`result(1).txt` ～ `result(10).txt`、兩份貼上的測試紀錄：確認實際階段與測試結果。
- `Step-16-19-Low-value-Tests.md`：低價值測試觀念。
- `coverage.cobertura.xml` 與 `20261201-022551.zip` 內 `Summary.txt`：最終 Coverage 資料；核心檔案行數與分支數已從 XML 重新彙整。

本次未取得最後版本完整測試原始碼，未重新編譯或執行範例；故本文件是測試專用複習筆記，而非可保證逐檔還原的原始碼備份。未加入新功能、修改原有專案檔案或新增測試。
