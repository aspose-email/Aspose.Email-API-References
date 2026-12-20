---
title: "Класс EmailAddressList"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.EmailAddressList. Коллекция объектов EmailAddress для контакта"
type: docs
weight: 18370
url: /ru/net/aspose.email.personalinfo/emailaddresslist/
---
## EmailAddressList class

Коллекция объектов [`EmailAddress`](../emailaddress/) для контакта.

```csharp
public class EmailAddressList : IList<EmailAddress>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmailAddressList](emailaddresslist/)() | Инициализирует новый пустой экземпляр класса `EmailAddressList`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.email.personalinfo/emailaddresslist/count/) { get; } | Получает количество элементов, содержащихся в ICollection. |
| [Email](../../aspose.email.personalinfo/emailaddresslist/email/) { get; set; } | Адрес email3 по умолчанию. |
| [Email1](../../aspose.email.personalinfo/emailaddresslist/email1/) { get; set; } | Адрес email1 по умолчанию. |
| [Email2](../../aspose.email.personalinfo/emailaddresslist/email2/) { get; set; } | Адрес email2 по умолчанию. |
| [Email3](../../aspose.email.personalinfo/emailaddresslist/email3/) { get; set; } | Адрес email3 по умолчанию. |
| [Home](../../aspose.email.personalinfo/emailaddresslist/home/) { get; set; } | Домашний адрес электронной почты по умолчанию. |
| [IsReadOnly](../../aspose.email.personalinfo/emailaddresslist/isreadonly/) { get; } | Получает значение, указывающее, является ли список только для чтения. |
| [Item](../../aspose.email.personalinfo/emailaddresslist/item/) { get; set; } | Адрес электронной почты по умолчанию для указанной категории. (2 индексатора) |
| [SyncRoot](../../aspose.email.personalinfo/emailaddresslist/syncroot/) { get; } | Возвращает объект, который можно использовать для синхронизации доступа к ICollection. |
| [Work](../../aspose.email.personalinfo/emailaddresslist/work/) { get; set; } | Рабочий адрес электронной почты по умолчанию. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.personalinfo/emailaddresslist/add/)(EmailAddress) | Добавляет адрес электронной почты в конец списка. |
| [Clear](../../aspose.email.personalinfo/emailaddresslist/clear/)() | Удаляет все элементы из списка. |
| [Contains](../../aspose.email.personalinfo/emailaddresslist/contains/)(EmailAddress) | Определяет, содержит ли список конкретное значение. |
| [CopyTo](../../aspose.email.personalinfo/emailaddresslist/copyto/)(EmailAddress[], int) | Копирует элементы в массив, начиная с определенного индекса массива. |
| [GetEnumerator](../../aspose.email.personalinfo/emailaddresslist/getenumerator/)() | Возвращает перечислитель, который перебирает элементы коллекции. |
| [IndexOf](../../aspose.email.personalinfo/emailaddresslist/indexof/)(EmailAddress) | Определяет индекс конкретного элемента в списке. |
| [Insert](../../aspose.email.personalinfo/emailaddresslist/insert/)(int, EmailAddress) | Вставляет элемент в список по указанному индексу. |
| [Remove](../../aspose.email.personalinfo/emailaddresslist/remove/)(EmailAddress) | Удаляет первое вхождение указанного адреса электронной почты из списка. |
| [RemoveAt](../../aspose.email.personalinfo/emailaddresslist/removeat/)(int) | Удаляет элемент списка по указанному индексу. |

## Замечания

Этот класс предоставляет строго типизированный список адресов электронной почты с удобными свойствами для доступа к общим категориям (Work, Home, Email1-3). Каждая категория может иметь один предпочтительный адрес электронной почты, помеченный с помощью [`Prefered`](../emailaddress/prefered/) со значением `true`.

Используйте [`EmailAddresses`](../contact/emailaddresses/) для доступа к коллекции адресов электронной почты контакта.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Установите рабочий адрес электронной почты с помощью удобного свойства
contact.EmailAddresses.Work = new EmailAddress("john.doe@company.com");

// Установите домашний адрес электронной почты с помощью удобного свойства
contact.EmailAddresses.Home = new EmailAddress("john.doe@gmail.com");

// Добавить адрес электронной почты пользовательской категории
var customEmail = new EmailAddress("client@company.com");
customEmail.Category = new EmailAddressCategory("Client");
contact.EmailAddresses.Add(customEmail);

// Доступ к адресам электронной почты по категории
var workEmail = contact.EmailAddresses.Work;
var homeEmail = contact.EmailAddresses.Home;
```

### См. также

* class [EmailAddress](../emailaddress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


