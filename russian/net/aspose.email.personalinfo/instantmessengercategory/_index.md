---
title: "Класс InstantMessengerCategory"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.InstantMessengerCategory. Представляет сервис адреса мгновенного мессенджера, такого как Skype, Jabber или Custom."
type: docs
weight: 18430
url: /ru/net/aspose.email.personalinfo/instantmessengercategory/
---
## InstantMessengerCategory class

Представляет сервис адреса мессенджера, например Skype, Jabber или Custom.

```csharp
public class InstantMessengerCategory : IEquatable<InstantMessengerCategory>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [InstantMessengerCategory](instantmessengercategory/)(string) | Инициализирует новый экземпляр класса `InstantMessengerCategory` с категорией 'Custom' и указанным описанием. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [AIM](../../aspose.email.personalinfo/instantmessengercategory/aim/) { get; } | Получает категорию учетной записи AOL Instant Messenger (AIM). |
| static [Custom](../../aspose.email.personalinfo/instantmessengercategory/custom/) { get; } | Получает категорию 'Custom' с пустым описанием. |
| static [GoogleTalk](../../aspose.email.personalinfo/instantmessengercategory/googletalk/) { get; } | Получает категорию учетной записи Google Talk. |
| static [ICQ](../../aspose.email.personalinfo/instantmessengercategory/icq/) { get; } | Получает категорию учетной записи ICQ. |
| static [ImAddress1](../../aspose.email.personalinfo/instantmessengercategory/imaddress1/) { get; } | Получает категорию первого общего адреса мгновенного мессенджера контакта. |
| static [ImAddress2](../../aspose.email.personalinfo/instantmessengercategory/imaddress2/) { get; } | Получает категорию второго общего адреса мгновенного мессенджера контакта. |
| static [ImAddress3](../../aspose.email.personalinfo/instantmessengercategory/imaddress3/) { get; } | Получает категорию третьего общего адреса мгновенного мессенджера контакта. |
| static [Jabber](../../aspose.email.personalinfo/instantmessengercategory/jabber/) { get; } | Получает категорию учетной записи Jabber (XMPP). |
| static [MSN](../../aspose.email.personalinfo/instantmessengercategory/msn/) { get; } | Получает категорию учетной записи MSN Messenger. |
| static [QQ](../../aspose.email.personalinfo/instantmessengercategory/qq/) { get; } | Получает категорию учетной записи Tencent QQ. |
| static [Skype](../../aspose.email.personalinfo/instantmessengercategory/skype/) { get; } | Получает категорию учетной записи Skype. |
| static [Yahoo](../../aspose.email.personalinfo/instantmessengercategory/yahoo/) { get; } | Получает категорию учетной записи Yahoo! Messenger. |
| [Description](../../aspose.email.personalinfo/instantmessengercategory/description/) { get; } | Получает описание категории 'Custom' адреса мгновенного мессенджера. |
| [Value](../../aspose.email.personalinfo/instantmessengercategory/value/) { get; } | Получает категорию адреса мгновенного мессенджера. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/instantmessengercategory/equals/#equals)(InstantMessengerCategory) | Определяет, равна ли указанная категория текущей. |
| override [Equals](../../aspose.email.personalinfo/instantmessengercategory/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| override [GetHashCode](../../aspose.email.personalinfo/instantmessengercategory/gethashcode/)() | Возвращает хеш-код для этого объекта. |
| override [ToString](../../aspose.email.personalinfo/instantmessengercategory/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/instantmessengercategory/op_equality/) | Определяет, равны ли указанные категории. |
| [operator !=](../../aspose.email.personalinfo/instantmessengercategory/op_inequality/) | Определяет, не равны ли указанные категории. |

## Поля

| Имя | Описание |
| --- | --- |
| const [AIMValue](../../aspose.email.personalinfo/instantmessengercategory/aimvalue/) | Строковое значение категории 'AIM'. |
| const [CustomValue](../../aspose.email.personalinfo/instantmessengercategory/customvalue/) | Строковое значение категории 'Custom'. |
| const [GoogleTalkValue](../../aspose.email.personalinfo/instantmessengercategory/googletalkvalue/) | Строковое значение для категории 'GoogleTalk'. |
| const [ICQValue](../../aspose.email.personalinfo/instantmessengercategory/icqvalue/) | Строковое значение для категории 'ICQ'. |
| const [ImAddress1Value](../../aspose.email.personalinfo/instantmessengercategory/imaddress1value/) | Строковое значение для категории 'ImAddress1'. |
| const [ImAddress2Value](../../aspose.email.personalinfo/instantmessengercategory/imaddress2value/) | Строковое значение для категории 'ImAddress2'. |
| const [ImAddress3Value](../../aspose.email.personalinfo/instantmessengercategory/imaddress3value/) | Строковое значение для категории 'ImAddress3'. |
| const [JabberValue](../../aspose.email.personalinfo/instantmessengercategory/jabbervalue/) | Строковое значение для категории 'Jabber'. |
| const [MSNValue](../../aspose.email.personalinfo/instantmessengercategory/msnvalue/) | Строковое значение для категории 'MSN'. |
| const [QQValue](../../aspose.email.personalinfo/instantmessengercategory/qqvalue/) | Строковое значение для категории 'QQ'. |
| const [SkypeValue](../../aspose.email.personalinfo/instantmessengercategory/skypevalue/) | Строковое значение для категории 'Skype'. |
| const [YahooValue](../../aspose.email.personalinfo/instantmessengercategory/yahoovalue/) | Строковое значение для категории 'Yahoo'. |

## Замечания

Этот класс предоставляет предопределённые значения категорий для общих сервисов обмена сообщениями (GoogleTalk, AIM, Yahoo, Skype, QQ, MSN, ICQ, Jabber), для трёх универсальных слотов, которые хранит Microsoft Outlook (ImAddress1 до ImAddress3), и поддерживает пользовательские категории через конструктор. Используйте свойство [`Category`](../instantmessengeraddress/category/) для указания сервиса адреса.

Адреса мгновенных сообщений контакта хранятся в [`InstantMessengers`](../contact/instantmessengers/), который также напрямую предоставляет общие сервисы.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Добавить адрес Skype
contact.InstantMessengers.Add(new InstantMessengerAddress
{
    Address = "john.doe.skype",
    Category = InstantMessengerCategory.Skype
});

// Добавить адрес сервиса, который не охватывается ни одной из предопределённых категорий.
contact.InstantMessengers.Add(new InstantMessengerAddress
{
    Address = "@john_doe:matrix.org",
    Category = new InstantMessengerCategory("Matrix")
});
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


