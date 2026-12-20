---
title: "类 MailAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.MailAddress 类。表示一个支持显示名称编码和地址解析的电子邮件地址。此类提供在电子邮件消息中处理电子邮件地址的功能，包括显示名称、用户名、主机和原始地址等属性。它支持对显示名称中的国际字符进行正确编码，并根据 SMTP 标准验证电子邮件地址。"
type: docs
weight: 16580
url: /zh/net/aspose.email/mailaddress/
---
## MailAddress class

表示一个电子邮件地址，支持显示名称、编码和地址解析。此类提供在电子邮件消息中处理电子邮件地址的功能，包括显示名称、用户名、主机和原始地址等属性。它支持对显示名称中的国际字符进行正确编码，并根据 SMTP 标准验证电子邮件地址。

```csharp
public class MailAddress : IMailAddress
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MailAddress](mailaddress/#constructor)(string) | 初始化 `MailAddress` 类的新实例。 |
| [MailAddress](mailaddress/#constructor_1)(string, bool) | 初始化 `MailAddress` 类的新实例。 |
| [MailAddress](mailaddress/#constructor_2)(string, string) | 初始化 `MailAddress` 类的新实例。 |
| [MailAddress](mailaddress/#constructor_3)(string, string, bool) | 初始化 `MailAddress` 类的新实例。 |
| [MailAddress](mailaddress/#constructor_4)(string, string, Encoding) | 初始化 `MailAddress` 类的新实例。 |
| [MailAddress](mailaddress/#constructor_5)(string, string, Encoding, bool) | 初始化 `MailAddress` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Address](../../aspose.email/mailaddress/address/) { get; set; } | 获取或设置电子邮件地址，例如 `john@example.com`。 |
| [Count](../../aspose.email/mailaddress/count/) { get; } | 获取地址的数量，始终为 1。结合索引器，它允许在需要列表的地方使用单个地址。 |
| [DisplayName](../../aspose.email/mailaddress/displayname/) { get; set; } | 获取或设置显示名称，例如 `John Smith`。 |
| [Host](../../aspose.email/mailaddress/host/) { get; } | 获取地址的主机部分：`@` 之后的部分。 |
| [Id](../../aspose.email/mailaddress/id/) { get; } | 获取该地址在来源服务器上的标识符，例如 Exchange。 |
| [Item](../../aspose.email/mailaddress/item/) { get; } | 获取地址本身；索引被忽略。 |
| [OriginalAddressString](../../aspose.email/mailaddress/originaladdressstring/) { get; } | 获取地址的原始形式，即它在消息中出现的样子，解析之前。 |
| [ParticipationStatus](../../aspose.email/mailaddress/participationstatus/) { get; set; } | 获取或设置与会者对会议请求的响应，当地址是会议与会者时。 |
| [User](../../aspose.email/mailaddress/user/) { get; } | 获取地址的用户部分：`@` 前的部分。 |
| [X500Address](../../aspose.email/mailaddress/x500address/) { get; } | 获取地址的 Exchange（X.500）形式，如果消息中有的话。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| override [Equals](../../aspose.email/mailaddress/equals/)(object) | 确定指定的对象是否为相同的电子邮件地址。 |
| override [GetHashCode](../../aspose.email/mailaddress/gethashcode/)() | 返回此实例的哈希码。 |
| override [ToString](../../aspose.email/mailaddress/tostring/)() | 返回地址及其显示名称，按标题中写入的方式。 |
| [implicit operator](../../aspose.email/mailaddress/op_implicit/#op_implicit_1) | 执行从 String 到 `MailAddress` 的隐式转换。（2 个运算符） |

## 备注

`MailAddress` 类可以表示简单的电子邮件地址（例如 \"user@example.com\"）和带显示名称的地址（例如 \"John Elias &lt;john@example.com&gt;\"）。它会自动处理显示名称中非 ASCII 字符的编码，并验证地址以确保符合 SMTP 标准。

## 示例

以下示例展示了如何创建带或不带显示名称的邮件地址。

[C#]

```csharp
// 创建一个简单的电子邮件地址
var address1 = new MailAddress("user@example.com");

// 创建一个带显示名称的地址
var address2 = new MailAddress("john@example.com", "John Doe");

// 创建一个带编码显示名称的地址（国际字符）
var encoding = Encoding.UTF8;
var address3 = new MailAddress("user@example.com", "Андрей Иванов", encoding);

// 访问地址属性
Console.WriteLine("Address: " + address1.Address);
Console.WriteLine("Display Name: " + address2.DisplayName);
Console.WriteLine("User: " + address2.User);
Console.WriteLine("Host: " + address2.Host);
```

[Visual Basic]

```csharp
' Create a simple email address
Dim address1 As New MailAddress("user@example.com")

' Create an address with display name
Dim address2 As New MailAddress("john@example.com", "John Doe")

' Create an address with encoded display name (international characters)
Dim encoding As Encoding = Encoding.UTF8
Dim address3 As New MailAddress("user@example.com", "Андрей Иванов", encoding)

' Access address properties
Console.WriteLine("Address: " + address1.Address)
Console.WriteLine("Display Name: " + address2.DisplayName)
Console.WriteLine("User: " + address2.User)
Console.WriteLine("Host: " + address2.Host)
```

### 另请参见

* interface [IMailAddress](../imailaddress/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


