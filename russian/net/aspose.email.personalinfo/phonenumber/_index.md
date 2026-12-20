---
title: "Класс PhoneNumber"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.PhoneNumber. Представляет телефонный номер с дополнительными свойствами, такими как категория и предпочтение."
type: docs
weight: 18450
url: /ru/net/aspose.email.personalinfo/phonenumber/
---
## PhoneNumber class

Представляет номер телефона с дополнительными свойствами, такими как категория и предпочтение.

```csharp
public class PhoneNumber : IComparable<PhoneNumber>, IEquatable<PhoneNumber>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PhoneNumber](phonenumber/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Category](../../aspose.email.personalinfo/phonenumber/category/) { get; set; } | Получает или задает категорию этой записи. |
| [Number](../../aspose.email.personalinfo/phonenumber/number/) { get; set; } | Получает или задаёт телефонный номер. |
| [Prefered](../../aspose.email.personalinfo/phonenumber/prefered/) { get; set; } | Получает или задает значение, определяющее, является ли эта запись предпочтительной в своей категории. |

## Методы

| Имя | Описание |
| --- | --- |
| [CompareTo](../../aspose.email.personalinfo/phonenumber/compareto/)(PhoneNumber) | Сравнивает текущий экземпляр с другим объектом того же типа и возвращает целое число, указывающее, предшествует ли текущий экземпляр, следует за ним или находится в той же позиции в порядке сортировки, что и другой объект. |
| override [Equals](../../aspose.email.personalinfo/phonenumber/equals/#equals_2)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [Equals](../../aspose.email.personalinfo/phonenumber/equals/#equals)(PhoneNumber) | Определяет, равен ли указанный объект текущему объекту. |
| [Equals](../../aspose.email.personalinfo/phonenumber/equals/#equals_1)(PhoneNumber, PhoneNumber) | Определяет, считаются ли указанные экземпляры объектов равными. |
| override [GetHashCode](../../aspose.email.personalinfo/phonenumber/gethashcode/#gethashcode)() | GetHashCode возвращает хеш‑функцию для этого объекта. |
| virtual [GetHashCode](../../aspose.email.personalinfo/phonenumber/gethashcode/#gethashcode_1)(PhoneNumber) | GetHashCode возвращает хеш‑функцию для указанного объекта. |
| override [ToString](../../aspose.email.personalinfo/phonenumber/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/phonenumber/op_equality/) | Определяет, равны ли указанные объекты. |
| [operator !=](../../aspose.email.personalinfo/phonenumber/op_inequality/) | Определяет, не равны ли указанные объекты. |

## Замечания

Этот класс предоставляет свойства для классификации телефонных номеров по категориям (например, рабочий, домашний, мобильный, факс) и для пометки телефонного номера как предпочтительного. Используйте [`Number`](./number/) для хранения фактического телефонного номера и [`Category`](./category/) для указания его типа.

Используйте этот класс для управления телефонными номерами в контактной информации, особенно при работе с [`PhoneNumbers`](../contact/phonenumbers/) или [`PhoneNumberList`](../phonenumberlist/).

## Примеры

[C#]

```csharp
// Создайте телефонные номера с различными категориями
var workPhone = new PhoneNumber();
workPhone.Number = "+1 (555) 123-4567";
workPhone.Category = PhoneNumberCategory.Work;
workPhone.Prefered = true;

var mobilePhone = new PhoneNumber();
mobilePhone.Number = "+1 (555) 987-6543";
mobilePhone.Category = PhoneNumberCategory.Mobile;
mobilePhone.Prefered = false;

// Добавить к контакту
var contact = new Contact();
contact.PhoneNumbers.Add(workPhone);
contact.PhoneNumbers.Add(mobilePhone);
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


