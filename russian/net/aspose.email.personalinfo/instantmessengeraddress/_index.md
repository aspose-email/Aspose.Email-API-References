---
title: "Класс InstantMessengerAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.InstantMessengerAddress. Представляет адрес мгновенного сообщения с свойствами категории и предпочтения"
type: docs
weight: 18420
url: /ru/net/aspose.email.personalinfo/instantmessengeraddress/
---
## InstantMessengerAddress class

Представляет адрес мессенджера с свойствами категории и предпочтения.

```csharp
public class InstantMessengerAddress : IComparable<InstantMessengerAddress>, 
    IEquatable<InstantMessengerAddress>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [InstantMessengerAddress](instantmessengeraddress/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Address](../../aspose.email.personalinfo/instantmessengeraddress/address/) { get; set; } | Получает или задаёт адрес мгновенного сообщения. |
| [Category](../../aspose.email.personalinfo/instantmessengeraddress/category/) { get; set; } | Получает или задает категорию этой записи. |
| [Prefered](../../aspose.email.personalinfo/instantmessengeraddress/prefered/) { get; set; } | Получает или задает значение, определяющее, является ли эта запись предпочтительной в своей категории. |

## Методы

| Имя | Описание |
| --- | --- |
| [CompareTo](../../aspose.email.personalinfo/instantmessengeraddress/compareto/)(InstantMessengerAddress) | Сравнивает текущий экземпляр с другим объектом того же типа и возвращает целое число, указывающее, предшествует ли текущий экземпляр, следует за ним или находится в той же позиции в порядке сортировки, что и другой объект. |
| [Equals](../../aspose.email.personalinfo/instantmessengeraddress/equals/#equals)(InstantMessengerAddress) | Определяет, равен ли указанный объект текущему объекту. |
| override [Equals](../../aspose.email.personalinfo/instantmessengeraddress/equals/#equals_2)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [Equals](../../aspose.email.personalinfo/instantmessengeraddress/equals/#equals_1)(InstantMessengerAddress, InstantMessengerAddress) | Определяет, считаются ли указанные экземпляры объектов равными. |
| override [GetHashCode](../../aspose.email.personalinfo/instantmessengeraddress/gethashcode/#gethashcode)() | GetHashCode возвращает хеш‑функцию для этого объекта. |
| [GetHashCode](../../aspose.email.personalinfo/instantmessengeraddress/gethashcode/#gethashcode_1)(InstantMessengerAddress) | GetHashCode возвращает хеш‑функцию для указанного объекта. |
| override [ToString](../../aspose.email.personalinfo/instantmessengeraddress/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/instantmessengeraddress/op_equality/) | Определяет, равны ли указанные объекты. |
| [operator !=](../../aspose.email.personalinfo/instantmessengeraddress/op_inequality/) | Определяет, не равны ли указанные объекты. |

## Замечания

Этот класс хранит информацию об учётных записях мгновенных сообщений со свойствами для классификации сервиса (например, Skype, ICQ, Windows Live) с использованием [`Category`](./category/) и для пометки основной учётной записи с помощью [`Prefered`](./prefered/).

Используйте этот класс для управления контактами мгновенных сообщений в информации о контактах, особенно при работе с [`InstantMessengers`](../contact/instantmessengers/) или [`InstantMessengerList`](../instantmessengerlist/).

## Примеры

[C#]

```csharp
// Создавайте адреса мгновенных сообщений с различными категориями
var skypeAccount = new InstantMessengerAddress();
skypeAccount.Address = "john.doe.skype";
skypeAccount.Category = InstantMessengerCategory.Skype;
skypeAccount.Prefered = true;

var windowsLive = new InstantMessengerAddress();
windowsLive.Address = "john.doe@hotmail.com";
windowsLive.Category = InstantMessengerCategory.WindowsLive;
windowsLive.Prefered = false;

// Добавить к контакту
var contact = new Contact();
contact.InstantMessengers.Add(skypeAccount);
contact.InstantMessengers.Add(windowsLive);
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


