---
title: "Класс PhoneNumberList"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.PhoneNumberList. Коллекция объектов PhoneNumber для контакта"
type: docs
weight: 18470
url: /ru/net/aspose.email.personalinfo/phonenumberlist/
---
## PhoneNumberList class

Коллекция объектов [`PhoneNumber`](../phonenumber/) для контакта.

```csharp
public class PhoneNumberList : IList<PhoneNumber>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PhoneNumberList](phonenumberlist/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Assistant](../../aspose.email.personalinfo/phonenumberlist/assistant/) { get; set; } | Получает или задает номер телефона помощника контакта. |
| [Callback](../../aspose.email.personalinfo/phonenumberlist/callback/) { get; set; } | Получает или задает номер телефона для обратного вызова контакта. |
| [Car](../../aspose.email.personalinfo/phonenumberlist/car/) { get; set; } | Получает или задает номер автомобильного телефона контакта. |
| [Company](../../aspose.email.personalinfo/phonenumberlist/company/) { get; set; } | Получает или задает основной номер телефона компании контакта. |
| [Count](../../aspose.email.personalinfo/phonenumberlist/count/) { get; } | Получает количество элементов, содержащихся в ICollection. |
| [Custom](../../aspose.email.personalinfo/phonenumberlist/custom/) { get; set; } | Получает или задает номер телефона контакта, не имеющего предопределённой категории. |
| [Fax](../../aspose.email.personalinfo/phonenumberlist/fax/) { get; set; } | Получает или задает номер факса контакта. |
| [Home](../../aspose.email.personalinfo/phonenumberlist/home/) { get; set; } | Получает или задает домашний номер телефона контакта. |
| [HomeFax](../../aspose.email.personalinfo/phonenumberlist/homefax/) { get; set; } | Получает или задает домашний номер факса контакта. |
| [Isdn](../../aspose.email.personalinfo/phonenumberlist/isdn/) { get; set; } | Получает или задает номер ISDN телефона контакта. |
| [IsReadOnly](../../aspose.email.personalinfo/phonenumberlist/isreadonly/) { get; } | Получает значение, указывающее, является ли список только для чтения. |
| [Item](../../aspose.email.personalinfo/phonenumberlist/item/) { get; set; } | Получает или задает элемент по указанному индексу. |
| [Mobile](../../aspose.email.personalinfo/phonenumberlist/mobile/) { get; set; } | Получает или задает мобильный номер телефона контакта. |
| [Pager](../../aspose.email.personalinfo/phonenumberlist/pager/) { get; set; } | Получает или задает номер пейджера контакта. |
| [Prefered](../../aspose.email.personalinfo/phonenumberlist/prefered/) { get; set; } | Получает или задает основной номер телефона контакта. |
| [Radio](../../aspose.email.personalinfo/phonenumberlist/radio/) { get; set; } | Получает или задает радиотелефонный номер контакта. |
| [Telex](../../aspose.email.personalinfo/phonenumberlist/telex/) { get; set; } | Получает или задает номер телекса контакта. |
| [TtyTdd](../../aspose.email.personalinfo/phonenumberlist/ttytdd/) { get; set; } | Получает или задает номер TTY/TDD контакта. |
| [Work](../../aspose.email.personalinfo/phonenumberlist/work/) { get; set; } | Получает или задает рабочий номер телефона контакта. |
| [WorkFax](../../aspose.email.personalinfo/phonenumberlist/workfax/) { get; set; } | Получает или задает рабочий номер факса контакта. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.personalinfo/phonenumberlist/add/)(PhoneNumber) | Добавляет номер телефона в конец списка. |
| [Clear](../../aspose.email.personalinfo/phonenumberlist/clear/)() | Удаляет все элементы из списка. |
| [Contains](../../aspose.email.personalinfo/phonenumberlist/contains/)(PhoneNumber) | Определяет, содержит ли список конкретное значение. |
| [CopyTo](../../aspose.email.personalinfo/phonenumberlist/copyto/)(PhoneNumber[], int) | Копирует элементы в массив, начиная с определенного индекса массива. |
| [GetEnumerator](../../aspose.email.personalinfo/phonenumberlist/getenumerator/)() | Возвращает перечислитель, который перебирает элементы коллекции. |
| [IndexOf](../../aspose.email.personalinfo/phonenumberlist/indexof/)(PhoneNumber) | Определяет индекс конкретного элемента в списке. |
| [Insert](../../aspose.email.personalinfo/phonenumberlist/insert/)(int, PhoneNumber) | Вставляет элемент в список по указанному индексу. |
| [Remove](../../aspose.email.personalinfo/phonenumberlist/remove/)(PhoneNumber) | Удаляет первое вхождение конкретного номера телефона из списка. |
| [RemoveAt](../../aspose.email.personalinfo/phonenumberlist/removeat/)(int) | Удаляет элемент списка по указанному индексу. |

## Замечания

Этот класс предоставляет строго типизированный список телефонных номеров с удобными свойствами для доступа к общим категориям (Домашний, Рабочий, Мобильный, Факс, Пейджер и т.д.). Каждая категория может иметь один предпочтительный номер телефона, отмеченный с помощью [`Prefered`](../phonenumber/prefered/) со значением `true`.

Используйте [`PhoneNumbers`](../contact/phonenumbers/) для доступа к коллекции телефонных номеров контакта.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Установите рабочий телефон с помощью удобного свойства
contact.PhoneNumbers.Work = "+1 (555) 123-4567";

// Установите мобильный телефон с помощью удобного свойства
contact.PhoneNumbers.Mobile = "+1 (555) 987-6543";

// Доступ к телефонам по категории
var workPhone = contact.PhoneNumbers.Work;
var mobilePhone = contact.PhoneNumbers.Mobile;
```

### См. также

* class [PhoneNumber](../phonenumber/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


