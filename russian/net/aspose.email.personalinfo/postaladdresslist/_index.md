---
title: "Класс PostalAddressList"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.PostalAddressList класс. Коллекция объектов PostalAddress для контакта."
type: docs
weight: 18500
url: /ru/net/aspose.email.personalinfo/postaladdresslist/
---
## PostalAddressList class

Коллекция объектов [`PostalAddress`](../postaladdress/) для контакта.

```csharp
public class PostalAddressList : IList<PostalAddress>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PostalAddressList](postaladdresslist/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.email.personalinfo/postaladdresslist/count/) { get; } | Получает количество элементов, содержащихся в ICollection. |
| [HomeAddress](../../aspose.email.personalinfo/postaladdresslist/homeaddress/) { get; set; } | Получает или задает домашний адрес контакта. |
| [IsReadOnly](../../aspose.email.personalinfo/postaladdresslist/isreadonly/) { get; } | Получает значение, указывающее, является ли список только для чтения. |
| [Item](../../aspose.email.personalinfo/postaladdresslist/item/) { get; set; } | Получает или задает элемент по указанному индексу. |
| [OtherAddress](../../aspose.email.personalinfo/postaladdresslist/otheraddress/) { get; set; } | Получает или задает адрес контакта, который не является домашним или рабочим. |
| [WorkAddress](../../aspose.email.personalinfo/postaladdresslist/workaddress/) { get; set; } | Получает или задает рабочий адрес контакта. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.personalinfo/postaladdresslist/add/)(PostalAddress) | Добавляет почтовый адрес в конец списка. |
| [Clear](../../aspose.email.personalinfo/postaladdresslist/clear/)() | Удаляет все элементы из списка. |
| [Contains](../../aspose.email.personalinfo/postaladdresslist/contains/)(PostalAddress) | Определяет, содержит ли список конкретное значение. |
| [CopyTo](../../aspose.email.personalinfo/postaladdresslist/copyto/)(PostalAddress[], int) | Копирует элементы в массив, начиная с определенного индекса массива. |
| [GetEnumerator](../../aspose.email.personalinfo/postaladdresslist/getenumerator/)() | Возвращает перечислитель, который перебирает элементы коллекции. |
| [IndexOf](../../aspose.email.personalinfo/postaladdresslist/indexof/)(PostalAddress) | Определяет индекс конкретного элемента в списке. |
| [Insert](../../aspose.email.personalinfo/postaladdresslist/insert/)(int, PostalAddress) | Вставляет элемент в список по указанному индексу. |
| [Remove](../../aspose.email.personalinfo/postaladdresslist/remove/)(PostalAddress) | Удаляет первое вхождение конкретного почтового адреса из списка. |
| [RemoveAt](../../aspose.email.personalinfo/postaladdresslist/removeat/)(int) | Удаляет элемент списка по указанному индексу. |

## Замечания

Этот класс предоставляет строго типизированный список почтовых адресов с удобными свойствами для доступа к общим категориям (Work, Home). Каждая категория может иметь один предпочтительный адрес, отмеченный с помощью [`Prefered`](../postaladdress/prefered/) со значением `true`.

Используйте [`PhysicalAddresses`](../contact/physicaladdresses/) для доступа к коллекции почтовых адресов контакта.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Установите рабочий адрес, используя удобное свойство
contact.PhysicalAddresses.WorkAddress = new PostalAddress { 
    Street = "123 Main Street", 
    City = "New York" 
};

// Установите домашний адрес, используя удобное свойство
contact.PhysicalAddresses.HomeAddress = new PostalAddress { 
    Street = "456 Oak Avenue", 
    City = "Los Angeles" 
};

// Получайте адреса по категории
var workAddress = contact.PhysicalAddresses.WorkAddress;
var homeAddress = contact.PhysicalAddresses.HomeAddress;
```

### См. также

* class [PostalAddress](../postaladdress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


