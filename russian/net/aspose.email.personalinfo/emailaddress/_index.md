---
title: "Класс EmailAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.EmailAddress класс. Представляет адрес электронной почты с дополнительными свойствами, такими как категория, тип маршрутизации и предпочтение."
type: docs
weight: 18350
url: /ru/net/aspose.email.personalinfo/emailaddress/
---
## EmailAddress class

Представляет адрес электронной почты с дополнительными свойствами, такими как категория, тип маршрутизации и предпочтение.

```csharp
public class EmailAddress : MailAddress, IComparable<EmailAddress>, IEquatable<EmailAddress>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [EmailAddress](emailaddress/#constructor)() | Инициализирует новый экземпляр класса `EmailAddress`. |
| [EmailAddress](emailaddress/#constructor_1)(string) | Инициализирует новый экземпляр класса `EmailAddress`. |
| [EmailAddress](emailaddress/#constructor_2)(string, string) | Инициализирует новый экземпляр класса `EmailAddress`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Address](../../aspose.email/mailaddress/address/) { get; set; } | Получает или задаёт адрес электронной почты, например `john@example.com`. |
| [Category](../../aspose.email.personalinfo/emailaddress/category/) { get; set; } | Получает или задаёт категорию этого адреса электронной почты. |
| [Count](../../aspose.email/mailaddress/count/) { get; } | Получает количество адресов, которое всегда равно 1. Вместе с индексатором это позволяет использовать адрес там, где ожидается список. |
| [DisplayName](../../aspose.email/mailaddress/displayname/) { get; set; } | Получает или задаёт отображаемое имя, например `John Smith`. |
| [Host](../../aspose.email/mailaddress/host/) { get; } | Получает часть адреса, содержащую хост: часть после `@`. |
| [Id](../../aspose.email/mailaddress/id/) { get; } | Получает идентификаторы адреса на сервере, откуда он пришёл, например Exchange. |
| [Item](../../aspose.email/mailaddress/item/) { get; } | Получает сам адрес; индекс игнорируется. |
| [OriginalAddressString](../../aspose.email/mailaddress/originaladdressstring/) { get; } | Получает адрес точно в том виде, в каком он появился в сообщении, до его разбора. |
| [ParticipationStatus](../../aspose.email/mailaddress/participationstatus/) { get; set; } | Получает или задаёт ответ участника на запрос встречи, когда адрес является участником встречи. |
| [Prefered](../../aspose.email.personalinfo/emailaddress/prefered/) { get; set; } | Получает или задаёт значение, определяющее, является ли этот адрес предпочтительным в своей категории. |
| [RoutingType](../../aspose.email.personalinfo/emailaddress/routingtype/) { get; set; } | Получает или задаёт тип маршрутизации адреса электронной почты. |
| [User](../../aspose.email/mailaddress/user/) { get; } | Получает часть адреса, содержащую имя пользователя: часть до `@`. |
| [X500Address](../../aspose.email/mailaddress/x500address/) { get; } | Получает форму адреса Exchange (X.500), если сообщение содержит её. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [CompareTo](../../aspose.email.personalinfo/emailaddress/compareto/)(EmailAddress) | Сравнивает текущий экземпляр с другим объектом того же типа и возвращает целое число, указывающее, предшествует ли текущий экземпляр, следует за ним или находится в той же позиции в порядке сортировки, что и другой объект. |
| [Equals](../../aspose.email.personalinfo/emailaddress/equals/#equals)(EmailAddress) | Определяет, равен ли указанный объект текущему объекту. |
| override [Equals](../../aspose.email.personalinfo/emailaddress/equals/#equals_2)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [Equals](../../aspose.email.personalinfo/emailaddress/equals/#equals_1)(EmailAddress, EmailAddress) | Определяет, считаются ли указанные экземпляры объектов равными. |
| override [GetHashCode](../../aspose.email.personalinfo/emailaddress/gethashcode/#gethashcode)() | GetHashCode возвращает хеш‑функцию для этого объекта. |
| [GetHashCode](../../aspose.email.personalinfo/emailaddress/gethashcode/#gethashcode_1)(EmailAddress) | GetHashCode возвращает хеш‑функцию для указанного объекта. |
| override [ToString](../../aspose.email.personalinfo/emailaddress/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.email.personalinfo/emailaddress/op_equality/) | Определяет, равны ли указанные объекты. |
| [operator !=](../../aspose.email.personalinfo/emailaddress/op_inequality/) | Определяет, не равны ли указанные объекты. |

## Замечания

Этот класс наследует [`MailAddress`](../../aspose.email/mailaddress/) и добавляет свойства, специфичные для управления контактами, такие как [`Category`](./category/) для классификации электронной почты (например, рабочий, домашний, личный), [`RoutingType`](./routingtype/) для указания способа доставки (например, SMTP) и [`Prefered`](./prefered/) для пометки основного адреса электронной почты.

Используйте этот класс для управления адресами электронной почты в информации о контакте, особенно при работе с [`EmailAddresses`](../contact/emailaddresses/) или [`EmailAddressList`](../emailaddresslist/).

## Примеры

[C#]

```csharp
// Создайте адреса электронной почты с разными категориями
var workEmail = new EmailAddress("john.doe@company.com", "John Doe");
workEmail.Category = EmailAddressCategory.Work;
workEmail.RoutingType = "SMTP";
workEmail.Prefered = true;

var personalEmail = new EmailAddress("john.doe@gmail.com", "John Doe");
personalEmail.Category = EmailAddressCategory.Personal;
personalEmail.Prefered = false;

// Добавить к контакту
var contact = new Contact();
contact.EmailAddresses.Add(workEmail);
contact.EmailAddresses.Add(personalEmail);
```

### См. также

* class [MailAddress](../../aspose.email/mailaddress/)
* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


