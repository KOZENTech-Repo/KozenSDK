# KozenSDK

KozenSDK 为 Android 应用提供 Kozen 终端的硬件、金融交易和设备管理接口。可按需下载各模块的 AAR 文件。

## 模块说明

### 当前版本

| 模块 | 功能 | 最新 AAR 版本 | 文件 |
| --- | --- | --- | --- |
| [ComponentLib](Component/libs/) | 基础组件与硬件接口 | 1.6.2 | [ComponentLib_1.6.2_release.aar](Component/libs/ComponentLib_1.6.2_release.aar) |
| [FinancialLib](Financial/libs/) | 支付与金融交易 | 1.8.0 | [FinancialLib_1.8.0_release.aar](Financial/libs/FinancialLib_1.8.0_release.aar) |
| [TerminalManagerLib](TerminalManager/libs/) | 终端、设备与系统管理 | 1.7.0 | [TerminalManagerLib_1.7.0_release.aar](TerminalManager/libs/TerminalManagerLib_1.7.0_release.aar) |

点击模块名可查看该模块的全部 AAR。表中的版本号对应仓库内的文件，Maven 依赖请使用已发布的版本号。

## Android 版本要求

当前各模块的 Android 构建配置一致：

| 配置项 | 版本 |
| --- | --- |
| compileSdk | 34 |
| minSdk | 23 |
| targetSdk | 34 |

## 使用示例

### 本地 AAR

从上表下载所需的 AAR，放入应用模块的 `libs/` 目录（例如 `app/libs/`），然后在该模块的 `build.gradle` 中添加对应的依赖。以下示例引入全部三个模块。

```gradle
dependencies {
    implementation files('libs/ComponentLib_1.6.2_release.aar')
    implementation files('libs/FinancialLib_1.8.0_release.aar')
    implementation files('libs/TerminalManagerLib_1.7.0_release.aar')
}
```

升级时请同步替换 AAR 文件和依赖中的文件名，避免同时引入同一模块的多个版本。

### Maven 依赖

已配置 JitPack 的项目可按以下格式引用已发布的模块。将每行的 `<version>` 替换为该模块在 JitPack 上可用的版本号。同一模块只需选择一种接入方式。

```gradle
dependencies {
    implementation 'com.github.KOZENTech-Repo.KozenSDK:ComponentLib:<version>'
    implementation 'com.github.KOZENTech-Repo.KozenSDK:FinancialLib:<version>'
    implementation 'com.github.KOZENTech-Repo.KozenSDK:TerminalManagerLib:<version>'
}
```

## 版本说明

### 历史版本

#### ComponentLib

- 1.1.0
- 1.2.2
- 1.2.3
- 1.2.4
- 1.2.5
- 1.2.6
- 1.3.0
- 1.3.1
- 1.3.2
- 1.4.0
- 1.5.0
- 1.5.1
- 1.6.0
- 1.6.1
- 1.6.2

#### FinancialLib

- 1.0.1
- 1.0.2
- 1.0.3
- 1.0.4
- 1.1.0
- 1.1.2
- 1.1.4
- 1.2.0
- 1.2.1
- 1.2.2
- 1.3.0
- 1.3.2
- 1.3.3
- 1.3.4
- 1.4.0
- 1.4.1
- 1.4.2
- 1.5.0
- 1.5.1
- 1.5.2
- 1.6.0
- 1.6.1
- 1.7.0
- 1.7.1
- 1.7.2
- 1.8.0

#### TerminalManagerLib

- 1.0.2
- 1.0.4
- 1.0.5
- 1.1.0
- 1.1.1
- 1.1.2
- 1.2.0
- 1.3.0
- 1.3.2
- 1.3.3
- 1.4.0
- 1.4.1
- 1.5.1
- 1.5.2
- 1.6.0
- 1.7.0
