---
title: "Класс MapiRecipient"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiRecipient. Получатель сообщения Outlook или другого элемента, например встречи."
type: docs
weight: 17580
url: /ru/net/aspose.email.mapi/mapirecipient/
---
## MapiRecipient class

Получатель сообщения Outlook или другого элемента, например встречи.

```csharp
public class MapiRecipient : MapiPropertyContainer
```

## Свойства

| Имя | Описание |
| --- | --- |
| [AddressType](../../aspose.email.mapi/mapirecipient/addresstype/) { get; } | Получает тип адреса получателя, например `SMTP` или `EX` (Exchange). |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | Получает кодовую страницу ANSI‑строк объекта. |
| [Content](../../aspose.email.mapi/mapirecipient/content/) { get; } | Получает содержимое получателя. |
| [DisplayName](../../aspose.email.mapi/mapirecipient/displayname/) { get; set; } | Получает или задаёт отображаемое имя получателя. |
| [EmailAddress](../../aspose.email.mapi/mapirecipient/emailaddress/) { get; set; } | Получает или задаёт адрес электронной почты получателя в форме SMTP. |
| [NamedProperties](../../aspose.email.mapi/mapirecipient/namedproperties/) { get; } | Получает именованные свойства получателя. |
| [OrganizationEmailAddress](../../aspose.email.mapi/mapirecipient/organizationemailaddress/) { get; } | Получает адрес электронной почты получателя в организации (`PR_ORG_EMAIL_ADDR`). |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | Получает все свойства объекта. |
| [PropertyStream](../../aspose.email.mapi/mapirecipient/propertystream/) { get; } | Получает поток свойств получателя. |
| [RecipientClass](../../aspose.email.mapi/mapirecipient/recipientclass/) { get; } | Получает тип MAPI‑объекта получателя, например почтовый пользователь или список рассылки. |
| [RecipientTrackStatus](../../aspose.email.mapi/mapirecipient/recipienttrackstatus/) { get; set; } | Получает или задаёт ответ получателя на запрос встречи. |
| [RecipientType](../../aspose.email.mapi/mapirecipient/recipienttype/) { get; } | Получает тип получателя: To, CC или BCC. |
| [SubStorages](../../aspose.email.mapi/mapirecipient/substorages/) { get; } | Получает подхранилища получателя. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [GetProperty](../../aspose.email.mapi/mapipropertycontainer/getproperty/)(PropertyDescriptor) | Получает свойство MAPI по его дескриптору. |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | Получает значение свойства как Boolean. |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | Получает значение свойства как массив байтов. |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | Получает значение свойства как дату и время. |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | Получает значение свойства как 32‑битное целое число. |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | Получает значение свойства как 64‑битное целое число. |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | Получает значение свойства как 16‑битное целое число. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | Получает значение свойства как строку. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | Определяет, хранятся ли строковые свойства объекта в Unicode. |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | Добавляет свойство или заменяет свойство с тем же тегом. |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(PropertyDescriptor, object) | Устанавливает значение свойства MAPI, создавая свойство при необходимости. |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | Получает значение свойства как массив байтов. |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | Получает значение свойства как дату и время, если свойство существует. |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | Получает значение свойства как 32‑битное целое число, если свойство существует. |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | Получает значение свойства как 64‑битное целое число, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | Получает значение свойства как строку. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | Получает значение свойства как строку, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | Получает значение свойства как строку, если свойство существует, декодируя ANSI‑строку с указанной кодовой страницей. |

### См. также

* class [MapiPropertyContainer](../mapipropertycontainer/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


