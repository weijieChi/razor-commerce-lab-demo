# Step 16-19：辨識低價值測試（Low-value Tests）

## 1. 學習目標

RazorCommerceLab 已完成 56 個測試（7 個 Unit Tests、8 個 Database Integration Tests、39 個 HTTP Integration Tests、2 個 Razor Page Handler Tests），全部通過。本階段不新增測試，重點是判斷測試能降低多少風險，以及需要付出多少維護成本。

測試不是為了證明每一行程式碼都能執行，而是要保障重要行為在程式變更後仍然正確。

## 2. 通常不值得獨立測試的內容

### 2.1 Auto-property

```csharp
[Fact]
public void Product_ShouldSetTitle()
{
    var product = new Product();
    product.Title = "Keyboard";
    Assert.Equal("Keyboard", product.Title);
}
```

這只是驗證 C# 自動屬性的 Getter / Setter。除非屬性包含自訂驗證、轉換或其他規則，否則不必獨立測試。

### 2.2 單純 DTO Constructor

以下是簡化的 DTO 範例，並非正式專案完整的 ProductDto 定義：

```csharp
public record ProductInfo(int Id, string Title, decimal Price);

[Fact]
public void ProductInfo_ShouldStoreConstructorValues()
{
    var dto = new ProductInfo(1, "Keyboard", 1500m);
    Assert.Equal(1, dto.Id);
    Assert.Equal("Keyboard", dto.Title);
    Assert.Equal(1500m, dto.Price);
}
```

這主要在驗證 record 的語言特性。若測試的是自訂 mapping、欄位轉換或對外 JSON 契約，則具有不同的價值。

### 2.3 框架內建功能

| 不必特別測試 | 值得測試的專案行為 |
|---|---|
| List.Add() 可以新增元素 | 購物車合併相同商品，不建立重複紀錄 |
| LINQ Where() 能過濾 | 商品搜尋、分類與分頁符合需求 |
| EF Core 能執行 SaveChangesAsync() | API 成功後，正確的資料確實持久化 |
| EF Core 支援 Cascade Delete | 專案設定的 Product / CartItem 外鍵關聯正確 |
| Results.Ok() 會回傳 200 | 合法與非法請求回傳符合 API 契約的狀態 |
| DataAnnotations 的 Range 能比較數字 | DTO 規則已接入 HTTP 驗證流程，非法請求被拒絕 |
| DI Container 支援建構子注入 | 測試環境確實注入 SQLite In-Memory，未使用正式資料庫 |

重點：不需要替框架維護者測試框架本身，但需要驗證自己的設定、規則和整合方式。

## 3. 優先測試的五種情境

1. 重要商業規則：購物車金額、數量合併、庫存限制。
2. 容易出錯的邊界：分頁預設值、非法價格、數量上限。
3. 錯誤影響大：資料被誤刪、非法更新寫入資料庫、不同使用者的購物車互相干擾。
4. 曾經出現的 Bug：分類查詢沒有指定 page / pageSize 時的 Regression Test。
5. 跨元件整合：HTTP Request、DTO Validation、DI、EF Core、Cookie 與資料庫之間的行為。

## 4. 用 RazorCommerceLab 的既有測試評估價值

以下依照先前實作的測試設計評估，並非重新逐行審查本機最新版測試原始碼。

| 測試群組 | 價值與建議 |
|---|---|
| ProductFormHelperTests（7） | 保留有意義的 Trim、null fallback、mapping、系統欄位保護；單純逐欄 mapping 可適度合併。 |
| Database Integration Tests（8） | 保留測試資料庫初始化及 FK、Unique Index、Cascade Delete；基本 CRUD 與 HTTP CRUD 有部分重疊，成熟專案可再評估。 |
| WebApplicationFactory / Database Override | 保留必要的測試基礎設施防護，確認資料庫覆寫；單純測未知路由回傳 404 的 smoke test 價值相對有限。 |
| ProductApiTests | 保留預設分頁、搜尋、分類與商品詳細資料契約；尤其是已建立的分類預設分頁 Regression Test。 |
| CartApiTests | 高優先：數量合併、庫存拒絕、金額計算、Cookie 隔離及失敗後資料不變。 |
| AdminProductApiTests | 保留完整 CRUD 生命週期及資料庫狀態；不必為所有成功回應重複大量測試。 |
| ValidationApiTests | 保留代表性規則與非法請求不寫入資料庫；精確中文錯誤文字和 Content-Type 是否需要固定，取決於是否為對外契約。 |
| RazorPageHandlerTests（2） | 保留合法與非法 ModelState 的分支、儲存結果與 Redirect；Input 物件參考相同等細節可以評估是否過度限制實作。 |

HTTP Integration Tests 共 39 個，含上述 WebApplicationFactory、Database Override、Product、Cart、Admin、Validation 等測試群組。

### 4.1 Regression Test

既有的 `GetProducts_ShouldUseDefaultPagination_WhenOnlyCategoryIsProvided` 使用：

```text
GET /api/products?category=beauty
```

預期 page=1、pageSize=12，且回傳正確分類的商品。它保護一個曾被注意到的實際問題；即使其他測試已覆蓋同一行分頁程式碼，也不代表應刪除這個測試。

### 4.2 購物車庫存與資料完整性

```text
Stock = 10
原本 Quantity = 8
再次加入 Quantity = 3
```

預期 HTTP 400，資料庫仍只有原本的購物車項目，Quantity 維持 8，總金額不變。

僅檢查 HTTP 400 不夠：程式可能先錯誤寫入資料庫，再回傳 400。HTTP Response 與 Database State 驗證的是不同風險。

### 4.3 避免綁死內部實作

測試商品搜尋應驗證回傳的商品、順序及分頁資訊，而非強制要求內部使用某種 LINQ 寫法或完全相同的 SQL 字串。若 SQL 是效能或安全性契約的一部分，才另作針對性驗證。

相同概念也適用於 Razor Pages：如果重建一個內容相同的 Input 物件不影響使用者可見行為，`Assert.Same()` 就可能比必要條件更嚴格。

## 5. 重複測試是否一定沒有價值？

不是。要看測試是否保護不同層次的失敗模式。

- Unit Test：ProductFormHelper 不覆寫系統管理欄位。
- Database Integration Test：資料庫關聯、唯一性、資料儲存行為。
- HTTP Integration Test：路由、JSON、Validation、商業邏輯和資料庫是否整合正確。
- Page Handler Test：Razor Pages 收到有效或無效 ModelState 後的處理分支。

如果兩個測試在相同層次驗證相同行為，且其中一個失敗時另一個幾乎必定失敗，才優先考慮合併。初學階段保留基礎 CRUD 測試仍有複習價值。

## 6. Razor Pages：要不要測整個 HTML？

不必對每一個 HTML Tag、CSS Class、DOM 結構寫測試。版面調整可能造成大量與商業功能無關的測試失敗。

| 需求 | 測試方式 |
|---|---|
| Handler 的成功與失敗分支 | 直接呼叫 PageModel |
| Server 是否輸出必要表單、商品資料 | WebApplicationFactory / HTML parser |
| 瀏覽器能否操作購物車 | Playwright E2E |
| 版面、RWD、CSS | 人工驗證或針對性的 Visual Regression |

現有兩個 Page Handler Tests 不會執行 Razor HTML rendering、Model Binding、Anti-forgery、實際 Redirect 或 TempData 跨 Request 保存。不能將這些功能視為已測試。未來有需求再補少量關鍵使用流程測試即可。

## 7. 測試設計檢查清單

- [ ] 這個測試保護哪一項需求或風險？
- [ ] 若這項功能壞掉，是否真的會影響使用者或資料？
- [ ] 測試失敗能否提供有用的診斷資訊？
- [ ] 是否只測試自己的程式、設定及整合，而非框架本身？
- [ ] 是否已有其他測試保護相同的失敗模式？
- [ ] 不改變對外行為的重構，是否仍能通過測試？
- [ ] 測試維護成本是否合理？

## 8. 判斷練習

| 情境 | 建議判斷 |
|---|---|
| Product.Title 可以設定值 | 低價值：C# 自動屬性 |
| Id property 可以讀取 | 低價值：沒有專案規則 |
| DTO constructor 把值存進 property | 低價值：語言行為 |
| 相同商品加入兩次後數量合併 | 高價值：購物車商業規則 |
| 庫存不足回傳 400，且資料不變 | 高價值：錯誤處理與資料完整性 |
| 不同 Cookie 的購物車完全隔離 | 高價值：使用者資料隔離 |
| 每一個 HTML CSS Class 完全不變 | 通常低價值：易受無關排版變動影響 |
| 商品表單非法時不執行儲存 | 高價值：Handler 行為 |
| 每個 Validation 中文錯誤字串都不能改 | 視契約而定：文案若非固定規格則可簡化 |

## 9. 本階段完成與下一步

- 不新增測試程式碼、不修改正式專案、不要求刪除現有測試。
- 已確認最近一次完整測試紀錄：56 Passed、0 Failed、0 Skipped。
- 測試設計練習進度：19 / 20（95%）。
- 本階段無程式碼異動，因此沒有必要額外建立 test commit。若將本筆記納入 Repository，可依實際變更建立 docs commit。

下一步：Step 16-20 — Code Coverage 與整體整理。

Coverage 用來找出沒有被測試的重要程式區域，而不是追求 100% 的數字。測試覆蓋某行程式碼，不代表已驗證該行的所有情境，也不代表 Assertion 足夠有效。

## 參考基礎

- `規劃xUnit測試.txt`：Step 16-19、Step 16-20。
- 原始 RazorCommerceLab 專案：Product、ProductFormHelper、ProductEndpoints、CartEndpoints、CreateModel。
- 歷次 Step 16 測試實作討論及 `result(9).txt` 的完整測試結果。

本筆記的測試價值評估屬於學習建議；目前未取得本機最新完整測試原始碼，因此不是逐行審查後的刪除清單。
