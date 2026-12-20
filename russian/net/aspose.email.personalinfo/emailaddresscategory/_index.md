---
title: "Класс EmailAddressCategory"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.EmailAddressCategory. Представляет категорию для адреса электронной почты, такой как Home, Work или Custom"
type: docs
weight: 18360
url: /ru/net/aspose.email.personalinfo/emailaddresscategory/
---
## EmailAddressCategory class

Представляет категорию для адреса электронной почты, например Home, Work или Custom.

```csharp
public class EmailAddressCategory : IEquatable<EmailAddressCategory>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmailAddressCategory](emailaddresscategory/)(string) | Инициализирует новый экземпляр класса `EmailAddressCategory` с категорией 'Custom' и указанным описанием. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Custom](../../aspose.email.personalinfo/emailaddresscategory/custom/) { get; } | Возвращает категорию адреса электронной почты, тип которой не покрывается ни одной из предопределённых категорий. |
| static [Email](../../aspose.email.personalinfo/emailaddresscategory/email/) { get; } | Возвращает общую категорию электронной почты, используемую Microsoft Exchange, которая не привязана к одному из трёх нумерованных слотов. |
| static [Email1](../../aspose.email.personalinfo/emailaddresscategory/email1/) { get; } | Возвращает категорию первого из трёх адресов электронной почты, используемых Microsoft Exchange. |
| static [Email2](../../aspose.email.personalinfo/emailaddresscategory/email2/) { get; } | Возвращает категорию второго из трёх адресов электронной почты, используемых Microsoft Exchange. |
| static [Email3](../../aspose.email.personalinfo/emailaddresscategory/email3/) { get; } | Возвращает категорию третьего из трёх адресов электронной почты, используемых Microsoft Exchange. |
| static [Home](../../aspose.email.personalinfo/emailaddresscategory/home/) { get; } | Возвращает категорию личного адреса электронной почты контакта. |
| static [Work](../../aspose.email.personalinfo/emailaddresscategory/work/) { get; } | Возвращает категорию рабочего адреса электронной почты контакта. |
| [Description](../../aspose.email.personalinfo/emailaddresscategory/description/) { get; } | Возвращает описание категории 'Custom' для адреса электронной почты. |
| [Value](../../aspose.email.personalinfo/emailaddresscategory/value/) { get; } | Возвращает категорию адреса электронной почты. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Equals](../../aspose.email.personalinfo/emailaddresscategory/equals/#equals)(EmailAddressCategory) | Определяет, равна ли указанная категория текущей. |
| override [Equals](../../aspose.email.personalinfo/emailaddresscategory/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| override [GetHashCode](../../aspose.email.personalinfo/emailaddresscategory/gethashcode/)() | Возвращает хеш-код для этого объекта. |
| override [ToString](../../aspose.email.personalinfo/emailaddresscategory/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/emailaddresscategory/op_equality/) | Определяет, равны ли указанные категории. |
| [operator !=](../../aspose.email.personalinfo/emailaddresscategory/op_inequality/) | Определяет, не равны ли указанные категории. |

## Поля

| Имя | Описание |
| --- | --- |
| const [CustomValue](../../aspose.email.personalinfo/emailaddresscategory/customvalue/) | Строковое значение категории 'Custom'. |
| const [Email1Value](../../aspose.email.personalinfo/emailaddresscategory/email1value/) | Строковое значение для категории 'Email1'. |
| const [Email2Value](../../aspose.email.personalinfo/emailaddresscategory/email2value/) | Строковое значение для категории 'Email2'. |
| const [Email3Value](../../aspose.email.personalinfo/emailaddresscategory/email3value/) | Строковое значение для категории 'Email3'. |
| const [EmailValue](../../aspose.email.personalinfo/emailaddresscategory/emailvalue/) | Строковое значение для категории 'Email'. |
| const [HomeValue](../../aspose.email.personalinfo/emailaddresscategory/homevalue/) | Строковое значение категории 'Home'. |
| const [WorkValue](../../aspose.email.personalinfo/emailaddresscategory/workvalue/) | Строковое значение для категории 'Work'. |

## Замечания

Этот класс предоставляет предопределённые значения категорий (Home, Work, Email1-3) и поддерживает пользовательские категории через конструктор. Используйте свойство [`Category`](../emailaddress/category/), чтобы указать категорию адреса электронной почты в контакте.

Предопределённые категории соответствуют общим типам адресов электронной почты, используемым Microsoft Exchange и другими приложениями для управления контактами.

## Примеры

[C#]

```csharp
// Создайте адреса электронной почты с разными категориями
var workEmail = new EmailAddress("john.doe@company.com");
workEmail.Category = EmailAddressCategory.Work;

var personalEmail = new EmailAddress("john.doe@gmail.com");
personalEmail.Category = EmailAddressCategory.Home;

// Создайте пользовательскую категорию
var customCategory = new EmailAddressCategory("Client");
var clientEmail = new EmailAddress("client@company.com");
clientEmail.Category = customCategory;
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


