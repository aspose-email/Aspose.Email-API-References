---
title: "类 Contact"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.Contact 类。表示一个人的联系信息，包括其姓名、公司、地址、电话号码、电子邮件地址以及其他个人详细信息"
type: docs
weight: 18320
url: /zh/net/aspose.email.personalinfo/contact/
---
## Contact class

表示一个人的联系信息：他们的姓名、公司、地址、电话号码、电子邮件地址以及其他个人详细信息。

```csharp
public class Contact : IPreferredTextEncodingProvider
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Contact](contact/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Account](../../aspose.email.personalinfo/contact/account/) { get; set; } | 获取或设置地址簿对象的别名，即用于标识该对象的替代名称。 |
| [AssociatedPersons](../../aspose.email.personalinfo/contact/associatedpersons/) { get; } | 获取与该联系相关联的人员列表。 |
| [Attachments](../../aspose.email.personalinfo/contact/attachments/) { get; } | 获取联系人附加的文件。 |
| [CompanyName](../../aspose.email.personalinfo/contact/companyname/) { get; set; } | 获取或设置此人所在公司的名称。 |
| [ComputerNetworkName](../../aspose.email.personalinfo/contact/computernetworkname/) { get; set; } | 获取或设置邮件用户的计算机网络名称。 |
| [CustomerId](../../aspose.email.personalinfo/contact/customerid/) { get; set; } | 获取或设置此人的客户标识符。 |
| [DepartmentName](../../aspose.email.personalinfo/contact/departmentname/) { get; set; } | 获取或设置此人所在部门的名称。 |
| [DisplayName](../../aspose.email.personalinfo/contact/displayname/) { get; set; } | 获取或设置联系人的显示名称。 |
| [EmailAddresses](../../aspose.email.personalinfo/contact/emailaddresses/) { get; } | 获取联系人的电子邮件地址列表。 |
| [Events](../../aspose.email.personalinfo/contact/events/) { get; } | 获取联系人的个人事件列表。 |
| [FileAs](../../aspose.email.personalinfo/contact/fileas/) { get; set; } | 获取或设置联系人归档的名称，地址簿用于排序。 |
| [FileAsMapping](../../aspose.email.personalinfo/contact/fileasmapping/) { get; set; } | 获取或设置一个值，该值指定在其他联系人名称属性更改时如何生成和重新计算 [`FileAs`](./fileas/) 属性的值。 |
| [FreeBusyLocation](../../aspose.email.personalinfo/contact/freebusylocation/) { get; set; } | 获取或设置客户端可从中检索联系人空闲/忙碌信息的 iCalendar 文件的 URL。 |
| [Gender](../../aspose.email.personalinfo/contact/gender/) { get; set; } | 获取或设置此人的性别。 |
| [GivenName](../../aspose.email.personalinfo/contact/givenname/) { get; set; } | 获取或设置作为个人全名一部分的名。名也称为个人名、名字、姓前名或基督教名。 |
| [GovernmentIdNumber](../../aspose.email.personalinfo/contact/governmentidnumber/) { get; set; } | 获取或设置此人的政府身份证号码。 |
| [Hobbies](../../aspose.email.personalinfo/contact/hobbies/) { get; set; } | 获取或设置此人的爱好。 |
| [Id](../../aspose.email.personalinfo/contact/id/) { get; } | 获取对象的标识信息。 |
| [Initials](../../aspose.email.personalinfo/contact/initials/) { get; set; } | 获取或设置此人的缩写。 |
| [InstantMessengers](../../aspose.email.personalinfo/contact/instantmessengers/) { get; } | 获取联系人的即时通讯地址列表。 |
| [JobTitle](../../aspose.email.personalinfo/contact/jobtitle/) { get; set; } | 获取或设置此人的职务。 |
| [Language](../../aspose.email.personalinfo/contact/language/) { get; set; } | 获取或设置此人的语言。 |
| [Location](../../aspose.email.personalinfo/contact/location/) { get; set; } | 获取或设置此人的位置。 |
| [MiddleName](../../aspose.email.personalinfo/contact/middlename/) { get; set; } | 获取或设置作为个人全名一部分的中间名。在某些国家，人们有额外的（中间）名。 |
| [Nickname](../../aspose.email.personalinfo/contact/nickname/) { get; set; } | 获取或设置此人的昵称。 |
| [Notes](../../aspose.email.personalinfo/contact/notes/) { get; set; } | 获取或设置关于联系人的备注。 |
| [NotesFormat](../../aspose.email.personalinfo/contact/notesformat/) { get; set; } | 获取或设置 [`Notes`](./notes/) 字段的格式。 |
| [OfficeLocation](../../aspose.email.personalinfo/contact/officelocation/) { get; set; } | 获取或设置此人的办公地点。 |
| [OrganizationalIdNumber](../../aspose.email.personalinfo/contact/organizationalidnumber/) { get; set; } | 获取或设置在其组织内使用的邮件用户标识符。 |
| [PhoneNumbers](../../aspose.email.personalinfo/contact/phonenumbers/) { get; } | 获取联系人的电话号码列表。 |
| [Photo](../../aspose.email.personalinfo/contact/photo/) { get; set; } | 获取或设置联系人的照片。 |
| [PhysicalAddresses](../../aspose.email.personalinfo/contact/physicaladdresses/) { get; } | 获取联系人的邮政地址列表。 |
| [PreferredTextEncoding](../../aspose.email.personalinfo/contact/preferredtextencoding/) { get; set; } | 获取或设置所有文本属性的首选编码。 |
| [Prefix](../../aspose.email.personalinfo/contact/prefix/) { get; set; } | 获取或设置全名的前缀，例如 Mr.（先生）或 Dr.（博士）。 |
| [Profession](../../aspose.email.personalinfo/contact/profession/) { get; set; } | 获取或设置此人的职业。 |
| [Suffix](../../aspose.email.personalinfo/contact/suffix/) { get; set; } | 获取或设置全名的后缀，例如 Jr.（小）或 Sr.（老）。 |
| [Surname](../../aspose.email.personalinfo/contact/surname/) { get; set; } | 获取或设置作为个人全名一部分的姓氏。姓氏也称为家族名或姓。 |
| [Urls](../../aspose.email.personalinfo/contact/urls/) { get; } | 获取联系人的 URL 列表。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Save](../../aspose.email.personalinfo/contact/save/#save)(Stream) | 将此 `Contact` 保存到给定的流中，使用 vCard 格式。支持的 vCard 版本为 2.1。 |
| [Save](../../aspose.email.personalinfo/contact/save/#save_3)(string) | 将此 `Contact` 保存为 vCard 文件，使用默认选项。支持的 vCard 版本为 2.1。 |
| [Save](../../aspose.email.personalinfo/contact/save/#save_1)(Stream, ContactSaveFormat) | 将此 `Contact` 保存到给定的流中，使用指定的格式和默认选项。 |
| [Save](../../aspose.email.personalinfo/contact/save/#save_2)(Stream, ContactSaveOptions) | 使用指定的保存选项将此 `Contact` 保存到给定的流中。 |
| [Save](../../aspose.email.personalinfo/contact/save/#save_4)(string, ContactSaveFormat) | 将此 `Contact` 保存到指定文件中，使用给定的格式和默认选项。支持的保存格式为 vCard。 |
| [Save](../../aspose.email.personalinfo/contact/save/#save_5)(string, ContactSaveOptions) | 使用指定的保存选项将此 `Contact` 保存到文件中。支持的保存选项为 [`VCardSaveOptions`](../../aspose.email.personalinfo.vcard/vcardsaveoptions/)。 |
| override [ToString](../../aspose.email.personalinfo/contact/tostring/)() | 返回表示当前对象的字符串。 |
| [implicit operator](../../aspose.email.personalinfo/contact/op_implicit/#op_implicit) | 将 `Contact` 转换为 [`MapiContact`](../../aspose.email.mapi/mapicontact/) 对象。（2 个操作符） |

## 备注

联系人的简单详情，例如 [`GivenName`](./givenname/) 和 [`CompanyName`](./companyname/)，是普通属性。一个人可能拥有多个的详情保存在集合中：[`EmailAddresses`](./emailaddresses/)、[`PhoneNumbers`](./phonenumbers/)、[`PhysicalAddresses`](./physicaladdresses/)、[`Urls`](./urls/)、[`InstantMessengers`](./instantmessengers/)、[`Events`](./events/) 和 [`AssociatedPersons`](./associatedpersons/)。这些集合中的每个条目都带有一个表示用途的类别，例如 Home 或 Work。

使用 [`Save`](./save/) 将联系人写入 vCard 文件，使用 [`Save`](./save/) 控制写入方式。联系人会隐式地在 [`MapiContact`](../../aspose.email.mapi/mapicontact/) 之间转换，这是 Outlook 使用的形式。

## 示例

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";
contact.CompanyName = "Contoso Ltd";
contact.JobTitle = "Software Developer";

contact.EmailAddresses.Add(new EmailAddress("john.doe@contoso.com")
{
    Category = EmailAddressCategory.Work
});

contact.PhoneNumbers.Add(new PhoneNumber
{
    Number = "+1 555 0100",
    Category = PhoneNumberCategory.Work
});

// 将联系人保存为 vCard 文件
contact.Save("john-doe.vcf", new VCardSaveOptions());
```

### 另请参见

* interface [IPreferredTextEncodingProvider](../../aspose.email/ipreferredtextencodingprovider/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


