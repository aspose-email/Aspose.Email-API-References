---
title: "类 BounceResult"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Bounce.BounceResult 类。表示将消息检查为退回消息的结果。"
type: docs
weight: 380
url: /zh/net/aspose.email.bounce/bounceresult/
---
## BounceResult class

表示对消息检查的结果为退回（bounce）消息。

```csharp
public class BounceResult
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [BounceResult](bounceresult/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Action](../../aspose.email.bounce/bounceresult/action/) { get; } | 指示因尝试投递消息而执行的操作。 |
| [IsBounced](../../aspose.email.bounce/bounceresult/isbounced/) { get; } | 如果电子邮件是投递失败或投递延迟报告，则为 true。 |
| [OriginalMessage](../../aspose.email.bounce/bounceresult/originalmessage/) { get; } | 包含原始消息。 |
| [Reason](../../aspose.email.bounce/bounceresult/reason/) { get; } | 对于 "failed" 或 "delayed" 的收件人，包含邮件传输发出的实际诊断代码。 |
| [Recipient](../../aspose.email.bounce/bounceresult/recipient/) { get; } | 指示发送者为其发出投递失败报告的消息所指定的原始收件人地址。 |
| [Status](../../aspose.email.bounce/bounceresult/status/) { get; } | 包含一个与传输无关的状态代码，指示该消息对该收件人的投递状态。 |

### 另请参见

* namespace [Aspose.Email.Bounce](../../aspose.email.bounce/)
* assembly [Aspose.Email](../../)


