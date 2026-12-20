---
title: "Класс AssociatedPersonsList"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.PersonalInfo.AssociatedPersonsList. Коллекция объектов AssociatedPerson для контакта."
type: docs
weight: 18310
url: /ru/net/aspose.email.personalinfo/associatedpersonslist/
---
## AssociatedPersonsList class

Коллекция объектов [`AssociatedPerson`](../associatedperson/) для контакта.

```csharp
public class AssociatedPersonsList : IList<AssociatedPerson>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AssociatedPersonsList](associatedpersonslist/)() | Инициализирует новый пустой экземпляр класса `AssociatedPersonsList`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Assistant](../../aspose.email.personalinfo/associatedpersonslist/assistant/) { get; set; } | Получает или задает имя помощника контакта. |
| [Brother](../../aspose.email.personalinfo/associatedpersonslist/brother/) { get; set; } | Получает или задает имя брата контакта. |
| [Child](../../aspose.email.personalinfo/associatedpersonslist/child/) { get; set; } | Получает или задает имя ребёнка контакта. |
| [Count](../../aspose.email.personalinfo/associatedpersonslist/count/) { get; } | Получает количество элементов, содержащихся в ICollection. |
| [DomesticPartner](../../aspose.email.personalinfo/associatedpersonslist/domesticpartner/) { get; set; } | Получает или задает имя домашнего партнёра контакта. |
| [Father](../../aspose.email.personalinfo/associatedpersonslist/father/) { get; set; } | Получает или задает имя отца контакта. |
| [Friend](../../aspose.email.personalinfo/associatedpersonslist/friend/) { get; set; } | Получает или задает имя друга контакта. |
| [IsReadOnly](../../aspose.email.personalinfo/associatedpersonslist/isreadonly/) { get; } | Получает значение, указывающее, является ли список только для чтения. |
| [IsSynchronized](../../aspose.email.personalinfo/associatedpersonslist/issynchronized/) { get; } | Получает значение, указывающее, синхронизирован ли доступ к ICollection (потокобезопасен). |
| [Item](../../aspose.email.personalinfo/associatedpersonslist/item/) { get; set; } | Получает или задает элемент по указанному индексу. |
| [Manager](../../aspose.email.personalinfo/associatedpersonslist/manager/) { get; set; } | Получает или задает имя менеджера контакта. |
| [Mother](../../aspose.email.personalinfo/associatedpersonslist/mother/) { get; set; } | Получает или задает имя матери контакта. |
| [Parent](../../aspose.email.personalinfo/associatedpersonslist/parent/) { get; set; } | Получает или задает имя родителя контакта. |
| [Partner](../../aspose.email.personalinfo/associatedpersonslist/partner/) { get; set; } | Получает или задает имя делового партнёра контакта. |
| [ReferredBy](../../aspose.email.personalinfo/associatedpersonslist/referredby/) { get; set; } | Получает или задает имя человека, который привёл контакт. |
| [Relative](../../aspose.email.personalinfo/associatedpersonslist/relative/) { get; set; } | Получает или задает имя родственника контакта. |
| [Sister](../../aspose.email.personalinfo/associatedpersonslist/sister/) { get; set; } | Получает или задает имя сестры контакта. |
| [Spouse](../../aspose.email.personalinfo/associatedpersonslist/spouse/) { get; set; } | Получает или задает имя супруга контакта. |
| [SyncRoot](../../aspose.email.personalinfo/associatedpersonslist/syncroot/) { get; } | Возвращает объект, который можно использовать для синхронизации доступа к ICollection. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.personalinfo/associatedpersonslist/add/)(AssociatedPerson) | Добавляет связанную персону в конец списка. |
| [Clear](../../aspose.email.personalinfo/associatedpersonslist/clear/)() | Удаляет все элементы из списка. |
| [Contains](../../aspose.email.personalinfo/associatedpersonslist/contains/)(AssociatedPerson) | Определяет, содержит ли список конкретное значение. |
| [CopyTo](../../aspose.email.personalinfo/associatedpersonslist/copyto/)(AssociatedPerson[], int) | Копирует элементы в массив, начиная с определенного индекса массива. |
| [GetEnumerator](../../aspose.email.personalinfo/associatedpersonslist/getenumerator/)() | Возвращает перечислитель, который перебирает элементы коллекции. |
| [IndexOf](../../aspose.email.personalinfo/associatedpersonslist/indexof/)(AssociatedPerson) | Определяет индекс конкретного элемента в списке. |
| [Insert](../../aspose.email.personalinfo/associatedpersonslist/insert/)(int, AssociatedPerson) | Вставляет элемент в список по указанному индексу. |
| [Remove](../../aspose.email.personalinfo/associatedpersonslist/remove/)(AssociatedPerson) | Удаляет первое вхождение указанного связанного лица из списка. |
| [RemoveAt](../../aspose.email.personalinfo/associatedpersonslist/removeat/)(int) | Удаляет элемент списка по указанному индексу. |

## Замечания

Этот класс предоставляет строго типизированный список людей, связанных с контактом, с удобными свойствами для распространённых отношений (супруг, дети, родители, братья и сестры, друг, родственник, менеджер, помощник, направивший, партнёр и домашний партнёр). Каждое отношение может иметь одного предпочтительного человека, отмеченного с помощью [`Prefered`](../associatedperson/prefered/) со значением `true`, который возвращается удобными свойствами.

Используйте [`AssociatedPersons`](../contact/associatedpersons/) для доступа к связанным лицам контакта.

## Примеры

[C#]

```csharp
var contact = new Contact();

// Установите распространённые отношения через удобные свойства
contact.AssociatedPersons.Spouse = "Jane Doe";
contact.AssociatedPersons.Manager = "Richard Roe";

// Добавить лицо, отношение которого не покрывается ни одной из предопределённых категорий
contact.AssociatedPersons.Add(new AssociatedPerson
{
    Name = "Mary Major",
    Category = new AssociatedPersonCategory("Mentor"),
    Prefered = true
});
```

### См. также

* class [AssociatedPerson](../associatedperson/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


