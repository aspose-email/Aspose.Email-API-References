---
title: "类 SSPIException"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.SSPIException 类。当 Windows 集成身份验证 SSPI 失败时抛出的异常。"
type: docs
weight: 18920
url: /zh/net/aspose.email/sspiexception/
---
## SSPIException class

当 Windows 集成身份验证 (SSPI) 失败时抛出的异常。

```csharp
public class SSPIException : AsposeException
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SSPIException](sspiexception/#constructor)() | 初始化 `SSPIException` 类的新实例。 |
| [SSPIException](sspiexception/#constructor_1)(Exception) | 使用导致它的异常的引用初始化 `SSPIException` 类的新实例。 |
| [SSPIException](sspiexception/#constructor_2)(string) | 使用指定的错误消息初始化 `SSPIException` 类的新实例。 |
| [SSPIException](sspiexception/#constructor_3)(string, Exception) | 使用指定的错误消息和导致它的异常的引用初始化 `SSPIException` 类的新实例。 |
| [SSPIException](sspiexception/#constructor_4)(string, params object[]) | 使用由复合格式字符串构建的错误消息初始化 `SSPIException` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ErrorCode](../../aspose.email/sspiexception/errorcode/) { get; } | 获取错误的 SSPI 状态码。 |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | 获取有关错误的附加信息（如果操作提供的话）。 |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | 获取描述错误的消息。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | 返回异常的类型、消息和堆栈跟踪。 |

### 另请参见

* class [AsposeException](../asposeexception/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


