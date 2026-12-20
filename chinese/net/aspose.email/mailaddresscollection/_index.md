---
title: "类 MailAddressCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.MailAddressCollection 类。一个电子邮件地址列表，例如消息的收件人"
type: docs
weight: 16590
url: /zh/net/aspose.email/mailaddresscollection/
---
## MailAddressCollection class

电子邮件地址列表，例如消息的收件人。

```csharp
public class MailAddressCollection : Collection<MailAddress>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MailAddressCollection](mailaddresscollection/)() | 默认构造函数。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email/mailaddresscollection/add/#add)(MailAddress) | 向集合中添加一个地址。 |
| [Add](../../aspose.email/mailaddresscollection/add/#add_2)(string) | 向集合中添加一个或多个地址。 |
| [AddRange](../../aspose.email/mailaddresscollection/addrange/#addrange_1)(IEnumerable&lt;MailAddress&gt;) | 添加一系列地址。 |
| [AddRange](../../aspose.email/mailaddresscollection/addrange/#addrange)(MailAddressCollection) | 添加另一个集合中的地址。 |
| [Copy](../../aspose.email/mailaddresscollection/copy/)() | 创建该集合的副本。 |
| override [ToString](../../aspose.email/mailaddresscollection/tostring/)() | 以逗号分隔的列表形式返回地址，正如在标题中所写。 |
| [implicit operator](../../aspose.email/mailaddresscollection/op_implicit/#op_implicit) | 执行从 [`MailAddress`](../mailaddress/) 到 `MailAddressCollection` 的隐式转换。（2 个运算符） |

## 备注

字符串会隐式转换为此类，因此 `msg.To = \"a@example.com, b@example.com\";` 可以工作。

## 示例

此示例以多种方式向消息添加收件人。

[C#]

```csharp
var msg = new MailMessage();
msg.From = new MailAddress("sender@example.com", "Sender");

// 逗号分隔的列表
msg.To.Add("alice@example.com, bob@example.com");

// 带显示名称的单个地址
msg.CC.Add(new MailAddress("carol@example.com", "Carol"));

// 从字符串的隐式转换
msg.Bcc = "audit@example.com";

foreach (MailAddress address in msg.To)
{
    Console.WriteLine(address.Address);
}
```

[Visual Basic]

```csharp
Dim msg = New MailMessage()
msg.From = New MailAddress("sender@example.com", "Sender")

' a comma-separated list
msg.To.Add("alice@example.com, bob@example.com")

' one address with a display name
msg.CC.Add(New MailAddress("carol@example.com", "Carol"))

' implicit conversion from a string
msg.Bcc = "audit@example.com"

For Each address As MailAddress In msg.To
    Console.WriteLine(address.Address)
Next
```

### 另请参见

* class [MailAddress](../mailaddress/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


