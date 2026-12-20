---
title: "Класс Url"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.Url. Представляет URL с его категорией, такой как домашняя страница, блог или профиль в социальной сети"
type: docs
weight: 18520
url: /ru/net/aspose.email.personalinfo/url/
---
## Url class

Представляет URL с его категорией, например домашнюю страницу, блог или профиль в социальной сети.

```csharp
public class Url : IComparable<Url>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Url](url/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Category](../../aspose.email.personalinfo/url/category/) { get; set; } | Получает или задает категорию этой записи. |
| [Href](../../aspose.email.personalinfo/url/href/) { get; set; } | Получает или задает адрес веб‑сайта. |
| [Prefered](../../aspose.email.personalinfo/url/prefered/) { get; set; } | Получает или задает значение, определяющее, является ли эта запись предпочтительной в своей категории. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/url/compareto/)(Url) | Сравнивает текущий экземпляр с другим объектом того же типа и возвращает целое число, указывающее, предшествует ли текущий экземпляр, следует за ним или находится в той же позиции в порядке сортировки, что и другой объект. |
| [Equals](../../aspose.email.personalinfo/url/equals/#equals)(Url) | Определяет, равен ли указанный объект текущему объекту. |
| [Equals](../../aspose.email.personalinfo/url/equals/#equals_1)(Url, Url) | Определяет, считаются ли указанные экземпляры объектов равными. |
| override [GetHashCode](../../aspose.email.personalinfo/url/gethashcode/#gethashcode)() | GetHashCode возвращает хеш‑функцию для этого объекта. |
| virtual [GetHashCode](../../aspose.email.personalinfo/url/gethashcode/#gethashcode_1)(Url) | GetHashCode возвращает хеш‑функцию для указанного объекта. |
| override [ToString](../../aspose.email.personalinfo/url/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/url/op_equality/) | Определяет, равны ли указанные объекты. |
| [operator !=](../../aspose.email.personalinfo/url/op_inequality/) | Определяет, не равны ли указанные объекты. |

## Замечания

Этот класс хранит веб‑адреса (URL) со свойствами для классификации их типа с помощью [`Category`](./category/) (например, Homepage, Blog, LinkedIn) и для пометки основного URL с помощью [`Prefered`](./prefered/).

Используйте этот класс для управления веб‑ссылками в информации о контакте, особенно при работе с [`Urls`](../contact/urls/) или !:URLList.

## Примеры

[C#]

```csharp
// Создайте URL с различными категориями
var homepage = new Url();
homepage.Href = "https://www.johndoe.com";
homepage.Category = UrlCategory.Homepage;
homepage.Prefered = true;

var linkedin = new Url();
linkedin.Href = "https://www.linkedin.com/in/johndoe";
linkedin.Category = UrlCategory.LinkedIn;
linkedin.Prefered = false;

// Добавить к контакту
var contact = new Contact();
contact.Urls.Add(homepage);
contact.Urls.Add(linkedin);
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


