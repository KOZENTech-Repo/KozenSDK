# KozenSDK

KozenSDK 是面向 Java / Android 开发者的 Android SDK 集合，提供 Kozen 终端相关能力的封装，方便业务应用快速集成硬件、金融和终端管理能力。

本仓库当前包含 3 个 Android Library 模块：

- `Component`：基础组件与硬件组件能力封装。
- `Financial`：金融支付、交易及相关终端金融能力封装。
- `TerminalManager`：终端管理、设备管理及相关系统能力封装。

## 模块说明

### ComponentLib

- 模块目录：`Component/`
- Maven artifactId：`ComponentLib`
- 当前发布版本：`1.6.0`
- 当前 AAR：`Component/libs/ComponentLib_1.6.0_release.aar`

依赖方式：

```gradle
implementation 'com.github.KOZENTech-Repo.KozenSDK:ComponentLib:1.6.0'
```

### FinancialLib

- 模块目录：`Financial/`
- Maven artifactId：`FinancialLib`
- 当前发布版本：`1.6.1`
- 当前 AAR：`Financial/libs/FinancialLib_1.6.1_release.aar`

依赖方式：

```gradle
implementation 'com.github.KOZENTech-Repo.KozenSDK:FinancialLib:1.6.1'
```

### TerminalManagerLib

- 模块目录：`TerminalManager/`
- Maven artifactId：`TerminalManagerLib`
- 当前发布版本：`1.4.0`
- 当前 AAR：`TerminalManager/libs/TerminalManagerLib_1.4.0_release.aar`

依赖方式：

```gradle
implementation 'com.github.KOZENTech-Repo.KozenSDK:TerminalManagerLib:1.4.0'
```

## Android 版本要求

当前各模块的 Android 构建配置一致：

| 配置项 | 版本 |
| --- | --- |
| compileSdk | 34 |
| minSdk | 23 |
| targetSdk | 34 |

## 使用示例

在 Android 应用模块的 `build.gradle` 中按需引入对应库：

```gradle
dependencies {
    implementation 'com.github.KOZENTech-Repo.KozenSDK:ComponentLib:1.6.0'
    implementation 'com.github.KOZENTech-Repo.KozenSDK:FinancialLib:1.6.1'
    implementation 'com.github.KOZENTech-Repo.KozenSDK:TerminalManagerLib:1.4.0'
}
```

如果只需要部分能力，可以只引入对应模块。例如只使用金融能力时，仅引入：

```gradle
implementation 'com.github.KOZENTech-Repo.KozenSDK:FinancialLib:1.6.1'
```

## 版本说明

### 当前版本

| 模块 | 当前版本 | 说明 |
| --- | --- | --- |
| ComponentLib | 1.6.0 | 当前 Component 发布版本 |
| FinancialLib | 1.6.1 | 当前 Financial 发布版本 |
| TerminalManagerLib | 1.4.0 | 当前 TerminalManager 发布版本 |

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
