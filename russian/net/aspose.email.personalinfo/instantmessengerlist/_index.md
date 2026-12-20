---
title: "Класс InstantMessengerList"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.InstantMessengerList. Коллекция объектов InstantMessengerAddress для контакта."
type: docs
weight: 18440
url: /ru/net/aspose.email.personalinfo/instantmessengerlist/
---
## InstantMessengerList class

Коллекция объектов [`InstantMessengerAddress`](../instantmessengeraddress/) для контакта.

```csharp
public class InstantMessengerList : IList<InstantMessengerAddress>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [InstantMessengerList](instantmessengerlist/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AIM](../../aspose.email.personalinfo/instantmessengerlist/aim/) { get; set; } | Получает или задает адрес AOL Instant Messenger (AIM) контакта. |
| [Count](../../aspose.email.personalinfo/instantmessengerlist/count/) { get; } | Получает количество элементов, содержащихся в ICollection. |
| [GoogleTalk](../../aspose.email.personalinfo/instantmessengerlist/googletalk/) { get; set; } | Получает или задает адрес Google Talk контакта. |
| [ICQ](../../aspose.email.personalinfo/instantmessengerlist/icq/) { get; set; } | Получает или задает адрес ICQ контакта. |
| [IsReadOnly](../../aspose.email.personalinfo/instantmessengerlist/isreadonly/) { get; } | Получает значение, указывающее, является ли список только для чтения. |
| [Item](../../aspose.email.personalinfo/instantmessengerlist/item/) { get; set; } | Получает или задает адрес мессенджера контакта для указанной категории. (2 индексатора) |
| [Jabber](../../aspose.email.personalinfo/instantmessengerlist/jabber/) { get; set; } | Получает или задает адрес Jabber (XMPP) контакта. |
| [MSN](../../aspose.email.personalinfo/instantmessengerlist/msn/) { get; set; } | Получает или задает адрес MSN Messenger контакта. |
| [QQ](../../aspose.email.personalinfo/instantmessengerlist/qq/) { get; set; } | Получает или задает адрес Tencent QQ контакта. |
| [Skype](../../aspose.email.personalinfo/instantmessengerlist/skype/) { get; set; } | Получает или задает имя Skype контакта. |
| [Yahoo](../../aspose.email.personalinfo/instantmessengerlist/yahoo/) { get; set; } | Получает или задает адрес Yahoo! Messenger контакта. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.personalinfo/instantmessengerlist/add/)(InstantMessengerAddress) | Добавляет адрес мессенджера в конец списка. |
| [Clear](../../aspose.email.personalinfo/instantmessengerlist/clear/)() | Удаляет все элементы из списка. |
| [Contains](../../aspose.email.personalinfo/instantmessengerlist/contains/)(InstantMessengerAddress) | Определяет, содержит ли список конкретное значение. |
| [CopyTo](../../aspose.email.personalinfo/instantmessengerlist/copyto/)(InstantMessengerAddress[], int) | Копирует элементы в массив, начиная с определенного индекса массива. |
| [GetEnumerator](../../aspose.email.personalinfo/instantmessengerlist/getenumerator/)() | Возвращает перечислитель, который перебирает элементы коллекции. |
| [IndexOf](../../aspose.email.personalinfo/instantmessengerlist/indexof/)(InstantMessengerAddress) | Определяет индекс конкретного элемента в списке. |
| [Insert](../../aspose.email.personalinfo/instantmessengerlist/insert/)(int, InstantMessengerAddress) | Вставляет элемент в список по указанному индексу. |
| [Remove](../../aspose.email.personalinfo/instantmessengerlist/remove/)(InstantMessengerAddress) | Удаляет первое вхождение указанного адреса мессенджера из списка. |
| [RemoveAt](../../aspose.email.personalinfo/instantmessengerlist/removeat/)(int) | Удаляет элемент списка по указанному индексу. |

## Замечания

Этот класс предоставляет строго типизированный список адресов мессенджеров с удобными свойствами для доступа к распространённым IM‑сервисам (Skype, MSN, Yahoo, QQ, ICQ, Google Talk, Jabber, AIM). Каждый сервис может иметь один предпочтительный адрес, отмеченный с помощью [`Prefered`](../instantmessengeraddress/prefered/) со значением `true`.

Используйте [`InstantMessengers`](../contact/instantmessengers/) для доступа к коллекции адресов мессенджеров контакта.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Установите Skype с помощью удобного свойства
contact.InstantMessengers.Skype = "john.doe.skype";

// Установите MSN с помощью удобного свойства
contact.InstantMessengers.MSN = "john.doe@hotmail.com";

// Доступ к IM по категории
var skype = contact.InstantMessengers.Skype;
var msn = contact.InstantMessengers.MSN;
```

### См. также

* class [InstantMessengerAddress](../instantmessengeraddress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


