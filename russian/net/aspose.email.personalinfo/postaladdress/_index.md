---
title: "Класс PostalAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.PostalAddress. Представляет почтовый адрес со свойствами для улицы, города, штата, страны и почтового индекса."
type: docs
weight: 18480
url: /ru/net/aspose.email.personalinfo/postaladdress/
---
## PostalAddress class

Представляет почтовый адрес со свойствами улицы, города, штата, страны и почтового индекса.

```csharp
public class PostalAddress : IComparable<PostalAddress>, IEquatable<PostalAddress>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PostalAddress](postaladdress/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Address](../../aspose.email.personalinfo/postaladdress/address/) { get; set; } | Получает или задает адрес в виде единого блока текста. |
| [Category](../../aspose.email.personalinfo/postaladdress/category/) { get; set; } | Получает или задает категорию этого почтового адреса. |
| [City](../../aspose.email.personalinfo/postaladdress/city/) { get; set; } | Получает или задает город адреса. |
| [Country](../../aspose.email.personalinfo/postaladdress/country/) { get; set; } | Получает или задает страну адреса. |
| [CountryCode](../../aspose.email.personalinfo/postaladdress/countrycode/) { get; set; } | Получает или задает код страны адреса. |
| [IsMailingAddress](../../aspose.email.personalinfo/postaladdress/ismailingaddress/) { get; set; } | Получает или задает значение, определяющее, может ли адрес использоваться для отправки почты. |
| [PostalCode](../../aspose.email.personalinfo/postaladdress/postalcode/) { get; set; } | Получает или задает почтовый индекс адреса. |
| [PostOfficeBox](../../aspose.email.personalinfo/postaladdress/postofficebox/) { get; set; } | Получает или задает абонентский ящик адреса. |
| [Prefered](../../aspose.email.personalinfo/postaladdress/prefered/) { get; set; } | Получает или задаёт значение, определяющее, является ли этот адрес предпочтительным в своей категории. |
| [StateOrProvince](../../aspose.email.personalinfo/postaladdress/stateorprovince/) { get; set; } | Получает или задает штат, провинцию или регион адреса. |
| [Street](../../aspose.email.personalinfo/postaladdress/street/) { get; set; } | Получает или задает улицу адреса. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/postaladdress/compareto/)(PostalAddress) | Сравнивает текущий экземпляр с другим объектом того же типа и возвращает целое число, указывающее, предшествует ли текущий экземпляр, следует за ним или находится в той же позиции в порядке сортировки, что и другой объект. |
| override [Equals](../../aspose.email.personalinfo/postaladdress/equals/#equals_2)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [Equals](../../aspose.email.personalinfo/postaladdress/equals/#equals)(PostalAddress) | Определяет, равен ли указанный адрес текущему. |
| [Equals](../../aspose.email.personalinfo/postaladdress/equals/#equals_1)(PostalAddress, PostalAddress) | Определяет, считаются ли указанные экземпляры объектов равными. |
| override [GetHashCode](../../aspose.email.personalinfo/postaladdress/gethashcode/#gethashcode)() | GetHashCode возвращает хеш‑функцию для этого объекта. |
| virtual [GetHashCode](../../aspose.email.personalinfo/postaladdress/gethashcode/#gethashcode_1)(PostalAddress) | GetHashCode возвращает хеш‑функцию для указанного объекта. |
| override [ToString](../../aspose.email.personalinfo/postaladdress/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/postaladdress/op_equality/) | Определяет, равны ли указанные объекты. |
| [operator !=](../../aspose.email.personalinfo/postaladdress/op_inequality/) | Определяет, не равны ли указанные объекты. |

## Замечания

Этот класс предоставляет свойства для хранения полной информации об адресе, включая уличный адрес, город, штат или провинцию, почтовый индекс, страну и код страны. Используйте [`Category`](./category/) для классификации адреса (например, работа, дом) и [`IsMailingAddress`](./ismailingaddress/) чтобы указать, следует ли использовать его для доставки почты.

Используйте этот класс для управления почтовыми адресами в контактной информации, особенно при работе с [`PhysicalAddresses`](../contact/physicaladdresses/) или [`PostalAddressList`](../postaladdresslist/).

## Примеры

[C#]

```csharp
// Создавайте почтовые адреса с различными категориями
var workAddress = new PostalAddress();
workAddress.Street = "123 Main Street";
workAddress.City = "New York";
workAddress.StateOrProvince = "NY";
workAddress.PostalCode = "10001";
workAddress.Country = "USA";
workAddress.CountryCode = "US";
workAddress.Category = PostalAddressCategory.Work;
workAddress.IsMailingAddress = true;
workAddress.Prefered = true;

// Добавить к контакту
var contact = new Contact();
contact.PhysicalAddresses.Add(workAddress);
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


