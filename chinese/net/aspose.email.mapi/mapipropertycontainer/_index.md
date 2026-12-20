---
title: "类 MapiPropertyContainer"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiPropertyContainer 类。由 MAPI 属性、消息、附件和收件人组成的对象的基类。"
type: docs
weight: 17540
url: /zh/net/aspose.email.mapi/mapipropertycontainer/
---
## MapiPropertyContainer class

由 MAPI 属性组成的对象（消息、附件和收件人）的基类。

```csharp
public class MapiPropertyContainer
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |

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
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/#getpropertystring)(long) | 获取属性的值，作为字符串。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/#getpropertystring_1)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/#setproperty)(MapiProperty) | 添加属性，或替换具有相同标签的属性。 |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/#setproperty_1)(PropertyDescriptor, object) | 设置 MAPI 属性的值，如有需要则创建该属性。 |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | 获取属性的字节值。 |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | 如果属性存在，获取属性的值，作为日期和时间。 |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | 如果属性存在，获取属性的值，作为 32 位整数。 |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | 如果属性存在，获取属性的值，作为 64 位整数。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/#trygetpropertystring_2)(long) | 获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/#trygetpropertystring_3)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/#trygetpropertystring)(long, ref string) | 如果属性存在，获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/#trygetpropertystring_1)(long, ref string, int) | 如果属性存在，获取属性的值，作为字符串，并使用指定的代码页解码 ANSI 字符串。 |

## 备注

属性可以通过标签读取和写入，使用 [`MapiPropertyTag`](../mapipropertytag/) 的常量，或通过描述符，使用 [`KnownPropertyList`](../knownpropertylist/) 的描述符。描述符还涵盖没有固定标签的命名属性。

## 示例

此示例通过标签和描述符读取属性，并添加自定义命名属性。

[C#]

```csharp
var msg = MapiMessage.Load("message.msg");

// 按标签
string subject = msg.GetPropertyString(MapiPropertyTag.PR_SUBJECT);
DateTime? delivered = msg.GetPropertyDateTime(MapiPropertyTag.PR_MESSAGE_DELIVERY_TIME);

// 按描述符；同样适用于命名属性
MapiProperty importance = msg.GetProperty(KnownPropertyList.Importance);

// PS_PUBLIC_STRINGS 属性集中的自定义命名属性
var projectCode = new PidNamePropertyDescriptor("ProjectCode", PropertyDataType.String,
    KnownPropertySets.PublicStrings);
msg.SetProperty(projectCode, "PRJ-42");
msg.Save("message-with-code.msg");
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("message.msg")

' by tag
Dim subject As String = msg.GetPropertyString(MapiPropertyTag.PR_SUBJECT)
Dim delivered As DateTime? = msg.GetPropertyDateTime(MapiPropertyTag.PR_MESSAGE_DELIVERY_TIME)

' by descriptor; works for named properties too
Dim importance As MapiProperty = msg.GetProperty(KnownPropertyList.Importance)

' a custom named property in the PS_PUBLIC_STRINGS property set
Dim projectCode = New PidNamePropertyDescriptor("ProjectCode", PropertyDataType.String,
    KnownPropertySets.PublicStrings)
msg.SetProperty(projectCode, "PRJ-42")
msg.Save("message-with-code.msg")
```

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


