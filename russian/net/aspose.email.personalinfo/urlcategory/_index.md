---
title: "Класс UrlCategory"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.UrlCategory. Представляет категорию URL, например HomePage, Blog или Custom"
type: docs
weight: 18530
url: /ru/net/aspose.email.personalinfo/urlcategory/
---
## UrlCategory class

Представляет категорию для URL, например HomePage, Blog или Custom.

```csharp
public class UrlCategory : IEquatable<UrlCategory>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [UrlCategory](urlcategory/)(string) | Инициализирует новый экземпляр класса `UrlCategory` с категорией 'Custom' и указанным описанием. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Blog](../../aspose.email.personalinfo/urlcategory/blog/) { get; } | Получает категорию блога контакта. |
| static [Custom](../../aspose.email.personalinfo/urlcategory/custom/) { get; } | Получает категорию 'Custom' с пустым описанием. |
| static [Ftp](../../aspose.email.personalinfo/urlcategory/ftp/) { get; } | Получает категорию FTP‑адреса контакта. |
| static [Home](../../aspose.email.personalinfo/urlcategory/home/) { get; } | Получает категорию персонального сайта контакта. |
| static [HomePage](../../aspose.email.personalinfo/urlcategory/homepage/) { get; } | Получает категорию основной веб‑страницы контакта. |
| static [Profile](../../aspose.email.personalinfo/urlcategory/profile/) { get; } | Получает категорию URL, указывающего на страницу профиля, например профиль в социальной сети. |
| static [Work](../../aspose.email.personalinfo/urlcategory/work/) { get; } | Получает категорию рабочего сайта контакта, например сайта компании, в которой он работает. |
| [Description](../../aspose.email.personalinfo/urlcategory/description/) { get; } | Получает описание для категории 'Custom' URL. |
| [Value](../../aspose.email.personalinfo/urlcategory/value/) { get; } | Получает категорию URL. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Equals](../../aspose.email.personalinfo/urlcategory/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| virtual [Equals](../../aspose.email.personalinfo/urlcategory/equals/#equals)(UrlCategory) | Определяет, равна ли указанная категория текущей. |
| override [GetHashCode](../../aspose.email.personalinfo/urlcategory/gethashcode/)() | Возвращает хеш-код для этого объекта. |
| override [ToString](../../aspose.email.personalinfo/urlcategory/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/urlcategory/op_equality/) | Определяет, равны ли указанные категории. |
| [operator !=](../../aspose.email.personalinfo/urlcategory/op_inequality/) | Определяет, не равны ли указанные категории. |

## Поля

| Имя | Описание |
| --- | --- |
| const [BlogValue](../../aspose.email.personalinfo/urlcategory/blogvalue/) | Строковое значение для категории 'Blog'. |
| const [CustomValue](../../aspose.email.personalinfo/urlcategory/customvalue/) | Строковое значение категории 'Custom'. |
| const [FtpValue](../../aspose.email.personalinfo/urlcategory/ftpvalue/) | Строковое значение для категории 'Ftp'. |
| const [HomePageValue](../../aspose.email.personalinfo/urlcategory/homepagevalue/) | Строковое значение для категории 'HomePage'. |
| const [HomeValue](../../aspose.email.personalinfo/urlcategory/homevalue/) | Строковое значение категории 'Home'. |
| const [ProfileValue](../../aspose.email.personalinfo/urlcategory/profilevalue/) | Строковое значение для категории 'Profile'. |
| const [WorkValue](../../aspose.email.personalinfo/urlcategory/workvalue/) | Строковое значение для категории 'Work'. |

## Замечания

Этот класс предоставляет предопределённые значения категорий (Profile, HomePage, Home, Work, Blog, Ftp) и поддерживает пользовательские категории через конструктор. Используйте свойство [`Category`](../url/category/), чтобы указать категорию URL в контакте.

Предопределённые категории соответствуют типичным типам веб‑сайтов, используемым Microsoft Exchange и другими приложениями управления контактами.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Добавить URL‑адреса с разными категориями
contact.Urls.Add(new Url { Href = "https://www.company.com", Category = UrlCategory.Work });
contact.Urls.Add(new Url { Href = "https://blog.john-doe.com", Category = UrlCategory.Blog });

// Создайте пользовательскую категорию
contact.Urls.Add(new Url
{
    Href = "https://portfolio.john-doe.com",
    Category = new UrlCategory("Portfolio")
});
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


