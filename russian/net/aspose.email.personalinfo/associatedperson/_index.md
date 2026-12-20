---
title: "Класс AssociatedPerson"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.AssociatedPerson класс. Представляет лицо, связанное с контактом, например, супруг, партнёр или помощник"
type: docs
weight: 18290
url: /ru/net/aspose.email.personalinfo/associatedperson/
---
## AssociatedPerson class

Представляет лицо, связанное с контактом, например, супруг(а), партнёр или помощник.

```csharp
public class AssociatedPerson : IComparable<AssociatedPerson>, IEquatable<AssociatedPerson>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AssociatedPerson](associatedperson/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Category](../../aspose.email.personalinfo/associatedperson/category/) { get; set; } | Получает или задает категорию этой записи. |
| [Name](../../aspose.email.personalinfo/associatedperson/name/) { get; set; } | Получает или задаёт имя связанного лица. |
| [Prefered](../../aspose.email.personalinfo/associatedperson/prefered/) { get; set; } | Получает или задает значение, определяющее, является ли эта запись предпочтительной в своей категории. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/associatedperson/compareto/)(AssociatedPerson) | Сравнивает текущий экземпляр с другим объектом того же типа и возвращает целое число, указывающее, предшествует ли текущий экземпляр, следует за ним или находится в той же позиции в порядке сортировки, что и другой объект. |
| [Equals](../../aspose.email.personalinfo/associatedperson/equals/#equals)(AssociatedPerson) | Определяет, равен ли указанный объект текущему объекту. |
| override [Equals](../../aspose.email.personalinfo/associatedperson/equals/#equals_2)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [Equals](../../aspose.email.personalinfo/associatedperson/equals/#equals_1)(AssociatedPerson, AssociatedPerson) | Определяет, считаются ли указанные экземпляры объектов равными. |
| override [GetHashCode](../../aspose.email.personalinfo/associatedperson/gethashcode/#gethashcode)() | GetHashCode возвращает хеш‑функцию для этого объекта. |
| virtual [GetHashCode](../../aspose.email.personalinfo/associatedperson/gethashcode/#gethashcode_1)(AssociatedPerson) | GetHashCode возвращает хеш‑функцию для указанного объекта. |
| override [ToString](../../aspose.email.personalinfo/associatedperson/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/associatedperson/op_equality/) | Определяет, равны ли указанные объекты. |
| [operator !=](../../aspose.email.personalinfo/associatedperson/op_inequality/) | Определяет, не равны ли указанные объекты. |

## Замечания

Этот класс хранит информацию о людях, связанных с контактом. Используйте [`Category`](./category/) для указания типа отношений (например, Супруг, Партнёр, Помощник) и [`Name`](./name/) для сохранения имени лица.

Используйте [`AssociatedPersons`](../contact/associatedpersons/) для доступа к коллекции связанных лиц контакта.

## Примеры

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";

// Добавить супруга
var spouse = new AssociatedPerson();
spouse.Name = "Jane Doe";
spouse.Category = AssociatedPersonCategory.Spouse;
contact.AssociatedPersons.Add(spouse);

// Добавить помощника
var assistant = new AssociatedPerson();
assistant.Name = "Bob Smith";
assistant.Category = AssociatedPersonCategory.Assistant;
contact.AssociatedPersons.Add(assistant);
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


