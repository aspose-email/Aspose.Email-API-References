---
title: "类 MapiRecipient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiRecipient 类。Outlook 消息或其他项目（例如会议）的收件人"
type: docs
weight: 17580
url: /zh/net/aspose.email.mapi/mapirecipient/
---
## MapiRecipient class

Outlook 消息或其他项目（如会议）的收件人。

```csharp
public class MapiRecipient : MapiPropertyContainer
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [AddressType](../../aspose.email.mapi/mapirecipient/addresstype/) { get; } | 获取收件人地址的类型，例如 `SMTP` 或 `EX`（Exchange）。 |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| [Content](../../aspose.email.mapi/mapirecipient/content/) { get; } | 获取收件人的内容。 |
| [DisplayName](../../aspose.email.mapi/mapirecipient/displayname/) { get; set; } | 获取或设置收件人的显示名称。 |
| [EmailAddress](../../aspose.email.mapi/mapirecipient/emailaddress/) { get; set; } | 获取或设置收件人的电子邮件地址（SMTP 形式）。 |
| [NamedProperties](../../aspose.email.mapi/mapirecipient/namedproperties/) { get; } | 获取收件人的命名属性。 |
| [OrganizationEmailAddress](../../aspose.email.mapi/mapirecipient/organizationemailaddress/) { get; } | 获取组织内收件人的电子邮件地址（`PR_ORG_EMAIL_ADDR`）。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |
| [PropertyStream](../../aspose.email.mapi/mapirecipient/propertystream/) { get; } | 获取收件人的属性流。 |
| [RecipientClass](../../aspose.email.mapi/mapirecipient/recipientclass/) { get; } | 获取收件人 MAPI 对象的类型，例如邮件用户或通讯组列表。 |
| [RecipientTrackStatus](../../aspose.email.mapi/mapirecipient/recipienttrackstatus/) { get; set; } | 获取或设置收件人对会议请求的响应。 |
| [RecipientType](../../aspose.email.mapi/mapirecipient/recipienttype/) { get; } | 获取收件人的类型：To、CC 或 BCC。 |
| [SubStorages](../../aspose.email.mapi/mapirecipient/substorages/) { get; } | 获取收件人的子存储。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [GetProperty](../../aspose.email.mapi/mapipropertycontainer/getproperty/)(PropertyDescriptor) | 通过描述符获取 MAPI 属性。 |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | 获取属性的布尔值。 |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | 获取属性的字节值。 |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | 获取属性的值，作为日期和时间。 |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | 获取属性的值，作为 32 位整数。 |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | 获取属性的值，作为 64 位整数。 |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | 获取属性的值，作为 16 位整数。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | 添加属性，或替换具有相同标签的属性。 |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(PropertyDescriptor, object) | 设置 MAPI 属性的值，如有需要则创建该属性。 |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | 获取属性的字节值。 |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | 如果属性存在，获取属性的值，作为日期和时间。 |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | 如果属性存在，获取属性的值，作为 32 位整数。 |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | 如果属性存在，获取属性的值，作为 64 位整数。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | 如果属性存在，获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | 如果属性存在，获取属性的值，作为字符串，并使用指定的代码页解码 ANSI 字符串。 |

### 另请参见

* class [MapiPropertyContainer](../mapipropertycontainer/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


