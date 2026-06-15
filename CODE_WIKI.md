# nopCommerce Code Wiki

## 项目概述

nopCommerce 是一个基于 **.NET 9** 的开源电子商务平台，自2008年起由专业团队持续开发和维护。

### 关键特性

| 特性 | 说明 |
|------|------|
| **跨平台** | 支持 Windows、Linux、Mac |
| **数据库支持** | MS SQL Server 2012+、PostgreSQL、MySQL |
| **Docker** | 原生支持 Docker 部署 |
| **Web Farm** | 完全支持 Web Farm 架构 |
| **异步编程** | 所有方法均为异步实现 |
| **多因素认证** | 原生支持多因素认证 |

### 项目版本

```csharp
// 当前版本
public const string CURRENT_VERSION = "5.00";
public const string FULL_VERSION = "5.00.0";
```

---

## 整体架构

nopCommerce 采用经典的 **分层架构**，遵循 DDD（领域驱动设计）原则。

### 架构层次图

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                       │
│  ┌───────────────┐  ┌─────────────────────────────────────┐ │
│  │   Nop.Web     │  │       Nop.Web.Framework             │ │
│  │ (MVC/Web API) │  │ (基础控制器、视图组件、模型工厂)     │ │
│  └───────────────┘  └─────────────────────────────────────┘ │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────┐
│                      Services Layer                          │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Nop.Services                           │    │
│  │ (业务逻辑、验证、计算、缓存、事件处理)               │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────┐
│                        Data Layer                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Nop.Data                               │    │
│  │ (数据访问、仓储模式、数据库迁移、ORM)                 │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────┐
│                       Core Layer                            │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Nop.Core                               │    │
│  │ (实体基类、领域模型、通用工具、基础设施)               │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### 模块依赖关系

```
Nop.Web
    ├── Nop.Web.Framework
    │       ├── Nop.Core
    │       ├── Nop.Data
    │       └── Nop.Services
    ├── Nop.Core
    ├── Nop.Data
    └── Nop.Services
            ├── Nop.Core
            └── Nop.Data
                    └── Nop.Core
```

---

## 核心模块详解

### 1. Nop.Core（核心层）

**职责**：提供核心基础类、领域模型、通用工具和基础设施服务。

#### 1.1 核心类

| 类名 | 职责 | 位置 |
|------|------|------|
| `BaseEntity` | 所有实体的基类，提供Id字段 | [BaseEntity.cs](file:///workspace/src/Libraries/Nop.Core/BaseEntity.cs) |
| `NopException` | 自定义异常类 | [NopException.cs](file:///workspace/src/Libraries/Nop.Core/NopException.cs) |
| `CommonHelper` | 通用工具方法 | [CommonHelper.cs](file:///workspace/src/Libraries/Nop.Core/CommonHelper.cs) |
| `HashHelper` | 哈希计算工具 | [HashHelper.cs](file:///workspace/src/Libraries/Nop.Core/HashHelper.cs) |
| `XmlHelper` | XML处理工具 | [XmlHelper.cs](file:///workspace/src/Libraries/Nop.Core/XmlHelper.cs) |
| `MimeTypes` | MIME类型常量 | [MimeTypes.cs](file:///workspace/src/Libraries/Nop.Core/MimeTypes.cs) |

#### 1.2 接口定义

| 接口 | 职责 |
|------|------|
| `IWorkContext` | 工作上下文，获取当前用户信息 |
| `IStoreContext` | 商店上下文，获取当前商店信息 |
| `IPagedList<T>` | 分页列表接口 |

#### 1.3 领域模型目录结构

```
Nop.Core/Domain/
    ├── Security/          # 安全相关实体（权限、ACL、验证码）
    ├── Discounts/         # 折扣相关实体
    ├── Shipping/          # 配送相关实体
    ├── Customers/         # 客户相关实体
    ├── Media/             # 媒体相关实体
    ├── Seo/               # SEO相关实体
    ├── Stores/            # 商店相关实体
    ├── PriceLists/        # 价格列表相关实体
    ├── ScheduleTasks/     # 定时任务实体
    └── Gdpr/              # GDPR相关实体
```

---

### 2. Nop.Data（数据访问层）

**职责**：提供数据访问抽象、仓储模式实现、数据库迁移和多数据库支持。

#### 2.1 核心接口

| 接口 | 职责 | 位置 |
|------|------|------|
| `IRepository<TEntity>` | 通用仓储接口，定义CRUD操作 | [IRepository.cs](file:///workspace/src/Libraries/Nop.Data/IRepository.cs) |
| `INopDataProvider` | 数据提供者接口，抽象数据库操作 | [INopDataProvider.cs](file:///workspace/src/Libraries/Nop.Data/INopDataProvider.cs) |
| `IDataProviderManager` | 数据提供者管理器 | [IDataProviderManager.cs](file:///workspace/src/Libraries/Nop.Data/IDataProviderManager.cs) |

#### 2.2 仓储模式实现

`EntityRepository<TEntity>` 是 `IRepository<TEntity>` 的核心实现：

```csharp
public class EntityRepository<TEntity> : IRepository<TEntity> 
    where TEntity : BaseEntity
{
    // 核心依赖
    protected readonly IEventPublisher _eventPublisher;
    protected readonly INopDataProvider _dataProvider;
    protected readonly IShortTermCacheManager _shortTermCacheManager;
    protected readonly IStaticCacheManager _staticCacheManager;
    
    // 主要方法
    Task<TEntity> GetByIdAsync(int? id, ...);
    Task<IList<TEntity>> GetByIdsAsync(IList<int> ids, ...);
    Task<IList<TEntity>> GetAllAsync(Func<IQueryable<TEntity>, ...);
    Task<IPagedList<TEntity>> GetAllPagedAsync(...);
    Task InsertAsync(TEntity entity, bool publishEvent = true);
    Task UpdateAsync(TEntity entity, bool publishEvent = true);
    Task DeleteAsync(TEntity entity, bool publishEvent = true);
}
```

**关键特性**：
- **缓存支持**：支持静态缓存和短期缓存
- **软删除**：自动处理 `ISoftDeletedEntity` 接口实体
- **事件发布**：CRUD操作自动发布领域事件

#### 2.3 数据库提供者

| 提供者 | 类名 | 说明 |
|--------|------|------|
| MS SQL | `MsSqlDataProvider` | 支持 SQL Server 2012+ |
| MySQL | `MySqlDataProvider` | 支持 MySQL 数据库 |
| PostgreSQL | `PostgreSqlDataProvider` | 支持 PostgreSQL 数据库 |

#### 2.4 数据库迁移

使用 **FluentMigrator** 进行数据库版本管理：

```
Nop.Data/Migrations/
    ├── Installation/          # 初始安装迁移
    ├── UpgradeTo440/         # 4.40版本升级
    ├── UpgradeTo450/         # 4.50版本升级
    ├── UpgradeTo460/         # 4.60版本升级
    ├── UpgradeTo470/         # 4.70版本升级
    ├── UpgradeTo480/         # 4.80版本升级
    ├── UpgradeTo490/         # 4.90版本升级
    └── UpgradeTo500/         # 5.00版本升级
```

---

### 3. Nop.Services（业务服务层）

**职责**：实现业务逻辑、验证规则、计算逻辑、缓存管理和事件处理。

#### 3.1 服务模块分类

| 模块 | 服务类 | 职责 |
|------|--------|------|
| **安全服务** | `PermissionService`, `AclService`, `EncryptionService` | 权限管理、访问控制列表、加密服务 |
| **折扣服务** | `DiscountService`, `DiscountPluginManager` | 折扣规则管理、折扣验证 |
| **配送服务** | `ShippingService`, `ShipmentService`, `WarehouseService` | 配送计算、包裹管理、仓库管理 |
| **SEO服务** | `UrlRecordService` | URL记录管理、SEO优化 |
| **GDPR服务** | `GdprService` | GDPR合规管理 |
| **价格列表服务** | `PriceListService` | 价格列表管理 |

#### 3.2 核心服务接口

**IPermissionService** - 权限服务接口：

```csharp
public interface IPermissionService
{
    Task<bool> AuthorizeAsync(PermissionRecord permission, Customer customer);
    Task<bool> AuthorizeAsync(string permissionSystemName, Customer customer);
    Task<IList<PermissionRecord>> GetAllPermissionRecordsAsync();
    Task InsertPermissionRecordAsync(PermissionRecord permission);
    Task UpdatePermissionRecordAsync(PermissionRecord permission);
    Task DeletePermissionRecordAsync(PermissionRecord permission);
}
```

**IDiscountService** - 折扣服务接口：

```csharp
public interface IDiscountService
{
    Task<IList<Discount>> GetAllDiscountsAsync(bool showHidden = false);
    Task<Discount> GetDiscountByIdAsync(int discountId);
    Task InsertDiscountAsync(Discount discount);
    Task UpdateDiscountAsync(Discount discount);
    Task DeleteDiscountAsync(Discount discount);
    Task<DiscountValidationResult> ValidateDiscountAsync(Customer customer, Discount discount);
}
```

---

### 4. Nop.Web.Framework（Web框架层）

**职责**：提供Web层的基础组件，包括控制器基类、视图组件、模型工厂、验证器等。

#### 4.1 核心组件

| 组件类型 | 示例 | 职责 |
|----------|------|------|
| **控制器基类** | `BaseController`, `BasePluginController`, `BasePaymentController` | 提供通用控制器功能 |
| **视图组件** | `NopViewComponent` | 视图组件基类 |
| **模型工厂** | `ILocalizedModelFactory`, `IWidgetModelFactory`, `IDiscountSupportedModelFactory` | 模型转换工厂 |
| **验证器** | `BaseNopValidator`, `EmailPropertyValidator`, `PasswordPropertyValidator` | 模型验证 |
| **事件** | `PageRenderingEvent`, `ModelPreparedEvent`, `ModelReceivedEvent` | 页面渲染事件 |

#### 4.2 基础设施启动

```
Nop.Web.Framework/Infrastructure/
    ├── NopStartup.cs              # 启动配置
    ├── NopMvcStartup.cs           # MVC配置
    ├── NopRoutingStartup.cs       # 路由配置
    ├── NopSecurityStartup.cs      # 安全配置
    ├── NopEndpoints.cs            # 端点配置
    ├── NopStaticFilesStartup.cs   # 静态文件配置
    └── NopWebMarkupMinStartup.cs  # HTML压缩配置
```

---

### 5. Nop.Web（Web应用层）

**职责**：ASP.NET Core Web应用，包含前端展示、管理后台、API端点等。

#### 5.1 项目结构

```
Nop.Web/
    ├── Components/              # 视图组件（Header、Footer、ShoppingCart等）
    ├── Controllers/             # MVC控制器
    ├── Factories/               # 模型工厂实现
    ├── Infrastructure/          # 基础设施配置
    ├── wwwroot/                 # 静态资源
    ├── App_Data/                # 应用数据（GeoLite、browscap等）
    └── Program.cs               # 应用入口
```

#### 5.2 视图组件示例

| 组件 | 职责 |
|------|------|
| `HeaderLinksViewComponent` | 头部链接（登录、注册等） |
| `FlyoutShoppingCartViewComponent` | 悬浮购物车 |
| `MainMenuViewComponent` | 主菜单 |
| `SearchBoxViewComponent` | 搜索框 |
| `CategoryNavigationViewComponent` | 分类导航 |
| `OrderSummaryViewComponent` | 订单摘要 |

#### 5.3 应用入口

```csharp
public class Program
{
    public static async Task Main(string[] args)
    {
        var builder = WebApplication.CreateBuilder(args);
        
        // 配置加载
        builder.Configuration.AddJsonFile("appsettings.json", true, true);
        builder.Configuration.AddEnvironmentVariables();
        
        // 服务配置
        builder.Services.ConfigureApplicationSettings(builder);
        
        // 依赖注入容器选择（Autofac或默认）
        if (useAutofac)
            builder.Host.UseServiceProviderFactory(new AutofacServiceProviderFactory());
        
        // 应用服务配置
        builder.Services.ConfigureApplicationServices(builder);
        
        var app = builder.Build();
        
        // 请求管道配置
        app.ConfigureRequestPipeline();
        await app.PublishAppStartedEventAsync();
        
        await app.RunAsync();
    }
}
```

---

## 插件系统

nopCommerce 采用插件化架构，支持动态加载和卸载功能模块。

### 插件类型分类

| 类型 | 插件示例 | 职责 |
|------|----------|------|
| **支付插件** | `PayPalCommerce`, `CheckMoneyOrder`, `Manual` | 支付处理 |
| **配送插件** | `UPS`, `FixedByWeightByTotal`, `PickupInStore` | 配送计算 |
| **认证插件** | `Facebook`, `GoogleAuthenticator` | 外部认证、多因素认证 |
| **税务插件** | `Avalara`, `FixedOrByCountryStateZip` | 税务计算 |
| **搜索插件** | `Lucene` | 搜索服务 |
| **短信插件** | `Twilio` | 短信通知 |
| **邮件插件** | `Brevo` | 邮件发送 |
| **小部件插件** | `GoogleAnalytics`, `FacebookPixel`, `Swiper` | 页面小部件 |
| **杂项插件** | `AzureBlob`, `CloudflareImages`, `PowerBI` | 其他功能 |

### 插件结构

每个插件包含以下文件：

| 文件 | 说明 |
|------|------|
| `plugin.json` | 插件元数据配置 |
| `logo.png` | 插件图标 |
| `*.csproj` | 项目文件 |
| `*Plugin.cs` | 插件主类 |
| `*Settings.cs` | 插件设置类 |
| `*Defaults.cs` | 常量定义 |

**plugin.json 示例**：

```json
{
  "Group": "Misc",
  "FriendlyName": "Azure Blob Storage",
  "SystemName": "Misc.AzureBlob",
  "Version": "5.00.0",
  "SupportedVersions": [ "5.00" ],
  "Author": "nopCommerce team",
  "DisplayOrder": 1,
  "FileName": "Nop.Plugin.Misc.AzureBlob.dll",
  "Description": "This plugin enables storing pictures in Azure Blob storage."
}
```

---

## 依赖关系总览

### 项目依赖关系

```
┌─────────────────────────────────────────────────────────────────┐
│                        项目引用关系                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Nop.Web (ASP.NET Core Web App)                                │
│       │                                                         │
│       ├── Nop.Web.Framework (Web框架)                           │
│       │       │                                                 │
│       │       ├── Nop.Core (核心层)                             │
│       │       ├── Nop.Data (数据层)                             │
│       │       │       └── Nop.Core                              │
│       │       └── Nop.Services (服务层)                         │
│       │               ├── Nop.Core                              │
│       │               └── Nop.Data                             │
│       │                                                         │
│       ├── Nop.Core                                              │
│       ├── Nop.Data                                              │
│       └── Nop.Services                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 核心NuGet依赖

| 项目 | 关键依赖 | 版本 |
|------|----------|------|
| **Nop.Core** | Autofac, AutoMapper, StackExchangeRedis | 10.0.0, 14.0.0, 9.0.9 |
| **Nop.Data** | FluentMigrator, linq2db, Npgsql, MySqlConnector | 8.0.1, 6.2.1, 10.0.2, 2.5.0 |
| **Nop.Services** | MailKit, MaxMind.GeoIP2, SkiaSharp, ClosedXML | 4.13.0, 5.3.0, 3.119.4, 0.105.0 |
| **Nop.Web.Framework** | FluentValidation, WebMarkupMin, DeepL.net | 12.1.1, 2.20.0, 1.15.0 |

---

## 项目运行方式

### 环境要求

- **.NET SDK**: 9.0+
- **数据库**: MS SQL Server 2012+, PostgreSQL, 或 MySQL
- **操作系统**: Windows, Linux, macOS

### 开发环境运行

```bash
# 1. 克隆仓库
git clone https://github.com/nopSolutions/nopCommerce.git

# 2. 进入项目目录
cd nopCommerce/src/Presentation/Nop.Web

# 3. 还原依赖
dotnet restore

# 4. 配置数据库连接（appsettings.json）
# 修改 ConnectionStrings:NopCommerceEntities

# 5. 运行项目
dotnet run
```

### Docker 部署

项目提供了多个 Docker Compose 配置：

```bash
# 使用 SQL Server
docker-compose up

# 使用 MySQL
docker-compose -f mysql-docker-compose.yml up

# 使用 PostgreSQL
docker-compose -f postgresql-docker-compose.yml up
```

### 项目构建

```bash
# 构建整个解决方案
dotnet build NopCommerce.sln

# 发布 Web 项目
dotnet publish src/Presentation/Nop.Web/Nop.Web.csproj -c Release -o ./publish
```

---

## 关键设计模式

### 1. 仓储模式 (Repository Pattern)

```csharp
// 接口定义
public interface IRepository<TEntity> where TEntity : BaseEntity
{
    Task<TEntity> GetByIdAsync(int? id, ...);
    Task<IList<TEntity>> GetAllAsync(...);
    Task<IPagedList<TEntity>> GetAllPagedAsync(...);
    Task InsertAsync(TEntity entity, bool publishEvent = true);
    Task UpdateAsync(TEntity entity, bool publishEvent = true);
    Task DeleteAsync(TEntity entity, bool publishEvent = true);
}
```

### 2. 服务模式 (Service Pattern)

业务逻辑封装在服务层，通过依赖注入供控制器和其他组件使用。

### 3. 观察者模式 (Observer Pattern)

通过事件发布/订阅机制实现领域事件：

```csharp
// 事件发布
await _eventPublisher.EntityInsertedAsync(entity);
await _eventPublisher.EntityUpdatedAsync(entity);
await _eventPublisher.EntityDeletedAsync(entity);

// 事件订阅
public class DiscountCacheEventConsumer : IConsumer<EntityInsertedEvent<Discount>>
{
    public Task HandleEventAsync(EntityInsertedEvent<Discount> eventMessage)
    {
        // 清除缓存
        return _staticCacheManager.RemoveByPrefixAsync(NopDiscountDefaults.DiscountsPrefixCacheKey);
    }
}
```

### 4. 工厂模式 (Factory Pattern)

模型工厂负责将领域实体转换为视图模型：

```csharp
public interface IProductModelFactory
{
    Task<ProductDetailsModel> PrepareProductDetailsModelAsync(Product product, ...);
    Task<ProductOverviewModel> PrepareProductOverviewModelAsync(Product product, ...);
}
```

---

## 缓存策略

nopCommerce 实现了多层次缓存体系：

### 缓存类型

| 缓存类型 | 说明 | 生命周期 |
|----------|------|----------|
| **静态缓存** | 应用级缓存，存储不常变化的数据 | 较长（小时级） |
| **短期缓存** | 请求级缓存，存储单次请求数据 | 较短（秒级/分钟级） |
| **分布式缓存** | Redis/SQL Server 分布式缓存 | 可配置 |

### 缓存键管理

```csharp
// 缓存键定义示例
public static class NopEntityCacheDefaults<TEntity>
{
    public static CacheKey ByIdCacheKey => new("Nop.{0}.ById.{1}");
    public static CacheKey ByIdsCacheKey => new("Nop.{0}.ByIds.{1}");
    public static CacheKey AllCacheKey => new("Nop.{0}.All");
}
```

---

## 安全机制

### 1. 权限系统

基于角色的访问控制（RBAC）：

```csharp
public class PermissionRecord
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string SystemName { get; set; }
    public string Category { get; set; }
}
```

### 2. 访问控制列表 (ACL)

支持基于客户角色的细粒度权限控制：

```csharp
public interface IAclService
{
    Task ApplyAclPermissionsAsync<T>(T entity, int[] customerRoleIds) where T : BaseEntity, IAclSupported;
    Task<bool> AuthorizeAsync<T>(T entity) where T : BaseEntity, IAclSupported;
}
```

### 3. 加密服务

```csharp
public interface IEncryptionService
{
    string EncryptText(string plainText);
    string DecryptText(string cipherText);
    string CreateSaltKey(int size);
    string CreatePasswordHash(string password, string saltkey);
}
```

---

## 测试框架

### 测试项目

```
src/Tests/Nop.Tests/
    ├── BaseNopTest.cs          # 测试基类
    ├── NopTestConfiguration.cs # 测试配置
    ├── SqLiteNopDataProvider.cs # SQLite数据提供者（测试用）
    └── TestDataProviderManager.cs # 测试数据管理器
```

### 测试运行

```bash
# 运行测试
dotnet test src/Tests/Nop.Tests/Nop.Tests.csproj
```

---

## 扩展开发指南

### 创建新插件

1. **创建插件项目**：在 `src/Plugins/` 目录下创建新目录
2. **配置 plugin.json**：定义插件元数据
3. **实现插件主类**：继承 `BasePlugin`
4. **添加设置模型**：创建 `*Settings` 类
5. **注册服务**：在插件主类中配置依赖注入

### 添加新实体

1. **创建实体类**：继承 `BaseEntity`
2. **创建实体构建器**：实现 `IEntityBuilder`
3. **创建仓储接口**（可选）
4. **创建服务类**：实现业务逻辑
5. **添加数据库迁移**：使用 FluentMigrator

---

## 总结

nopCommerce 是一个架构清晰、模块化设计的电子商务平台，具有以下特点：

1. **分层架构**：清晰的 Core → Data → Services → Presentation 层次
2. **插件化设计**：支持动态扩展功能模块
3. **缓存优化**：多层次缓存策略提升性能
4. **事件驱动**：领域事件机制实现解耦
5. **多数据库支持**：SQL Server、PostgreSQL、MySQL
6. **异步优先**：所有方法均为异步实现

项目代码结构规范，遵循 DDD 原则，便于开发者进行二次开发和定制化。