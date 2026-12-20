---
title: "类 ElementProcessingException"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.ElementProcessingException 类。当批处理操作的某个元素失败时记录的异常，例如获取一组中的一条消息时失败，而其他元素仍继续处理。"
type: docs
weight: 16130
url: /zh/net/aspose.email/elementprocessingexception/
---
## ElementProcessingException class

当批处理操作的某个元素失败时记录的异常，例如获取一组中的一条消息；其余元素仍会继续处理。

```csharp
public class ElementProcessingException : AsposeException
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ElementProcessingException](elementprocessingexception/)(int, Exception) | 为指定索引处的元素初始化 `ElementProcessingException` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ElementIndex](../../aspose.email/elementprocessingexception/elementindex/) { get; } | 获取失败元素的零基索引。 |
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


