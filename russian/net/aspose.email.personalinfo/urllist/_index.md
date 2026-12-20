---
title: "Класс UrlList"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.UrlList. Коллекция объектов Url для контакта."
type: docs
weight: 18540
url: /ru/net/aspose.email.personalinfo/urllist/
---
## UrlList class

Коллекция объектов [`Url`](../url/) для контакта.

```csharp
public class UrlList : IList<Url>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [UrlList](urllist/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Blog](../../aspose.email.personalinfo/urllist/blog/) { get; set; } | Получает или задаёт адрес блога контакта. |
| [BusinessHomePage](../../aspose.email.personalinfo/urllist/businesshomepage/) { get; set; } | Получает или задаёт адрес сайта, связанного с работой контакта. |
| [Count](../../aspose.email.personalinfo/urllist/count/) { get; } | Получает количество элементов, содержащихся в ICollection. |
| [Ftp](../../aspose.email.personalinfo/urllist/ftp/) { get; set; } | Получает или задает FTP-адрес контакта. |
| [HomePage](../../aspose.email.personalinfo/urllist/homepage/) { get; set; } | Получает или задает адрес домашней страницы контакта. |
| [IsReadOnly](../../aspose.email.personalinfo/urllist/isreadonly/) { get; } | Получает значение, указывающее, является ли список только для чтения. |
| [Item](../../aspose.email.personalinfo/urllist/item/) { get; set; } | Получает или задает элемент по указанному индексу. |
| [Profile](../../aspose.email.personalinfo/urllist/profile/) { get; set; } | Получает или задает адрес страницы профиля контакта. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.personalinfo/urllist/add/)(Url) | Добавляет URL в конец списка. |
| [Clear](../../aspose.email.personalinfo/urllist/clear/)() | Удаляет все элементы из списка. |
| [Contains](../../aspose.email.personalinfo/urllist/contains/)(Url) | Определяет, содержит ли список конкретное значение. |
| [CopyTo](../../aspose.email.personalinfo/urllist/copyto/)(Url[], int) | Копирует элементы в массив, начиная с определенного индекса массива. |
| [GetEnumerator](../../aspose.email.personalinfo/urllist/getenumerator/)() | Возвращает перечислитель, который перебирает элементы коллекции. |
| [IndexOf](../../aspose.email.personalinfo/urllist/indexof/)(Url) | Определяет индекс конкретного элемента в списке. |
| [Insert](../../aspose.email.personalinfo/urllist/insert/)(int, Url) | Вставляет элемент в список по указанному индексу. |
| [Remove](../../aspose.email.personalinfo/urllist/remove/)(Url) | Удаляет первое вхождение указанного URL из списка. |
| [RemoveAt](../../aspose.email.personalinfo/urllist/removeat/)(int) | Удаляет элемент списка по указанному индексу. |

## Замечания

Этот класс предоставляет строго типизированный список URL-адресов с удобными свойствами для доступа к общим категориям (Домашняя, Рабочая, Блог, Профиль, FTP). Каждая категория может иметь один предпочтительный URL, отмеченный с помощью [`Prefered`](../url/prefered/) со значением `true`.

Используйте [`Urls`](../contact/urls/) для доступа к коллекции URL-адресов контакта.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Установите домашнюю страницу с помощью удобного свойства
contact.Urls.HomePage = "https://www.johndoe.com";

// Установите блог с помощью удобного свойства
contact.Urls.Blog = "https://blog.johndoe.com";

// Доступ к URL-адресам по категории
var homePage = contact.Urls.HomePage;
var blog = contact.Urls.Blog;
```

### См. также

* class [Url](../url/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


