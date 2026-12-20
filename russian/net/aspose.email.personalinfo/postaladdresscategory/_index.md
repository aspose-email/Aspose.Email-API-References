---
title: "Класс PostalAddressCategory"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.PostalAddressCategory класс. Представляет категорию почтового адреса, такую как Home или Work."
type: docs
weight: 18490
url: /ru/net/aspose.email.personalinfo/postaladdresscategory/
---
## PostalAddressCategory class

Представляет категорию для почтового адреса, например Home или Work.

```csharp
public class PostalAddressCategory : IEquatable<PostalAddressCategory>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PostalAddressCategory](postaladdresscategory/)(string) | Инициализирует новый экземпляр класса `PostalAddressCategory` с категорией 'Custom' и указанным описанием. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Custom](../../aspose.email.personalinfo/postaladdresscategory/custom/) { get; } | Получает категорию 'Custom', которая обозначает адрес, не являющийся ни домашним, ни рабочим. |
| static [Home](../../aspose.email.personalinfo/postaladdresscategory/home/) { get; } | Получает категорию домашнего адреса контакта. |
| static [Work](../../aspose.email.personalinfo/postaladdresscategory/work/) { get; } | Получает категорию рабочего адреса контакта. |
| [Description](../../aspose.email.personalinfo/postaladdresscategory/description/) { get; } | Получает описание категории 'Custom' почтового адреса. |
| [Value](../../aspose.email.personalinfo/postaladdresscategory/value/) { get; } | Получает категорию почтового адреса. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Equals](../../aspose.email.personalinfo/postaladdresscategory/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| virtual [Equals](../../aspose.email.personalinfo/postaladdresscategory/equals/#equals)(PostalAddressCategory) | Определяет, равна ли указанная категория текущей. |
| override [GetHashCode](../../aspose.email.personalinfo/postaladdresscategory/gethashcode/)() | Возвращает хеш-код для этого объекта. |
| override [ToString](../../aspose.email.personalinfo/postaladdresscategory/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/postaladdresscategory/op_equality/) | Определяет, равны ли указанные категории. |
| [operator !=](../../aspose.email.personalinfo/postaladdresscategory/op_inequality/) | Определяет, не равны ли указанные категории. |

## Поля

| Имя | Описание |
| --- | --- |
| const [CustomValue](../../aspose.email.personalinfo/postaladdresscategory/customvalue/) | Строковое значение категории 'Custom'. |
| const [HomeValue](../../aspose.email.personalinfo/postaladdresscategory/homevalue/) | Строковое значение категории 'Home'. |
| const [WorkValue](../../aspose.email.personalinfo/postaladdresscategory/workvalue/) | Строковое значение для категории 'Work'. |

## Замечания

Этот класс предоставляет предопределённые значения категорий (Home, Work) и поддерживает пользовательские категории через конструктор. Используйте свойство [`Category`](../postaladdress/category/), чтобы указать категорию почтового адреса в контакте.

Предопределённые категории соответствуют общим типам адресов, используемым Microsoft Exchange и другими приложениями для управления контактами.

## Примеры

[C#]

```csharp
// Создавайте почтовые адреса с различными категориями
var workAddress = new PostalAddress();
workAddress.Street = "123 Main Street";
workAddress.City = "New York";
workAddress.Category = PostalAddressCategory.Work;

var homeAddress = new PostalAddress();
homeAddress.Street = "456 Oak Avenue";
homeAddress.City = "Los Angeles";
homeAddress.Category = PostalAddressCategory.Home;

// Создайте пользовательскую категорию
var customCategory = new PostalAddressCategory("Vacation");
var vacationAddress = new PostalAddress();
vacationAddress.Street = "789 Beach Road";
vacationAddress.City = "Miami";
vacationAddress.Category = customCategory;
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


