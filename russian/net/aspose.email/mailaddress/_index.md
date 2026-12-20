---
title: "Класс MailAddress"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.MailAddress. Представляет адрес электронной почты с поддержкой кодирования отображаемых имён и разбора адресов. Этот класс предоставляет функциональность для работы с адресами электронной почты в сообщениях, включая свойства для отображаемого имени, имени пользователя, хоста и необработанного адреса. Он поддерживает правильное кодирование международных символов в отображаемых именах и проверяет адреса электронной почты в соответствии со стандартами SMTP."
type: docs
weight: 16580
url: /ru/net/aspose.email/mailaddress/
---
## MailAddress class

Представляет адрес электронной почты с поддержкой отображаемых имён, кодирования и разбора адреса. Этот класс предоставляет функциональность для работы с адресами электронной почты в сообщениях, включая свойства для отображаемого имени, имени пользователя, хоста и исходного адреса. Он поддерживает корректное кодирование международных символов в отображаемых именах и проверяет адреса электронной почты в соответствии со стандартами SMTP.

```csharp
public class MailAddress : IMailAddress
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MailAddress](mailaddress/#constructor)(string) | Инициализирует новый экземпляр класса `MailAddress`. |
| [MailAddress](mailaddress/#constructor_1)(string, bool) | Инициализирует новый экземпляр класса `MailAddress`. |
| [MailAddress](mailaddress/#constructor_2)(string, string) | Инициализирует новый экземпляр класса `MailAddress`. |
| [MailAddress](mailaddress/#constructor_3)(string, string, bool) | Инициализирует новый экземпляр класса `MailAddress`. |
| [MailAddress](mailaddress/#constructor_4)(string, string, Encoding) | Инициализирует новый экземпляр класса `MailAddress`. |
| [MailAddress](mailaddress/#constructor_5)(string, string, Encoding, bool) | Инициализирует новый экземпляр класса `MailAddress`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Address](../../aspose.email/mailaddress/address/) { get; set; } | Получает или задаёт адрес электронной почты, например `john@example.com`. |
| [Count](../../aspose.email/mailaddress/count/) { get; } | Получает количество адресов, которое всегда равно 1. Вместе с индексатором это позволяет использовать адрес там, где ожидается список. |
| [DisplayName](../../aspose.email/mailaddress/displayname/) { get; set; } | Получает или задаёт отображаемое имя, например `John Smith`. |
| [Host](../../aspose.email/mailaddress/host/) { get; } | Получает часть адреса, содержащую хост: часть после `@`. |
| [Id](../../aspose.email/mailaddress/id/) { get; } | Получает идентификаторы адреса на сервере, откуда он пришёл, например Exchange. |
| [Item](../../aspose.email/mailaddress/item/) { get; } | Получает сам адрес; индекс игнорируется. |
| [OriginalAddressString](../../aspose.email/mailaddress/originaladdressstring/) { get; } | Получает адрес точно в том виде, в каком он появился в сообщении, до его разбора. |
| [ParticipationStatus](../../aspose.email/mailaddress/participationstatus/) { get; set; } | Получает или задаёт ответ участника на запрос встречи, когда адрес является участником встречи. |
| [User](../../aspose.email/mailaddress/user/) { get; } | Получает часть адреса, содержащую имя пользователя: часть до `@`. |
| [X500Address](../../aspose.email/mailaddress/x500address/) { get; } | Получает форму адреса Exchange (X.500), если сообщение содержит её. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Equals](../../aspose.email/mailaddress/equals/)(object) | Определяет, является ли указанный объект тем же самым адресом электронной почты. |
| override [GetHashCode](../../aspose.email/mailaddress/gethashcode/)() | Возвращает хеш‑код этого экземпляра. |
| override [ToString](../../aspose.email/mailaddress/tostring/)() | Возвращает адрес с его отображаемым именем, как записано в заголовке. |
| [implicit operator](../../aspose.email/mailaddress/op_implicit/#op_implicit_1) | Выполняет неявное преобразование из String в `MailAddress`. (2 оператора) |

## Замечания

Класс `MailAddress` может представлять как простые адреса электронной почты (например, "user@example.com"), так и адреса с отображаемыми именами (например, "John Elias &lt;john@example.com&gt;"). Он автоматически обрабатывает кодирование не-ASCII символов в отображаемых именах и проверяет адреса, чтобы убедиться, что они соответствуют стандартам SMTP.

## Примеры

Следующий пример показывает, как создавать адреса электронной почты с отображаемыми именами и без них.

[C#]

```csharp
// Создать простой адрес электронной почты
var address1 = new MailAddress("user@example.com");

// Создать адрес с отображаемым именем
var address2 = new MailAddress("john@example.com", "John Doe");

// Создать адрес с закодированным отображаемым именем (международные символы)
var encoding = Encoding.UTF8;
var address3 = new MailAddress("user@example.com", "Андрей Иванов", encoding);

// Доступ к свойствам адреса
Console.WriteLine("Address: " + address1.Address);
Console.WriteLine("Display Name: " + address2.DisplayName);
Console.WriteLine("User: " + address2.User);
Console.WriteLine("Host: " + address2.Host);
```

[Visual Basic]

```csharp
' Create a simple email address
Dim address1 As New MailAddress("user@example.com")

' Create an address with display name
Dim address2 As New MailAddress("john@example.com", "John Doe")

' Create an address with encoded display name (international characters)
Dim encoding As Encoding = Encoding.UTF8
Dim address3 As New MailAddress("user@example.com", "Андрей Иванов", encoding)

' Access address properties
Console.WriteLine("Address: " + address1.Address)
Console.WriteLine("Display Name: " + address2.DisplayName)
Console.WriteLine("User: " + address2.User)
Console.WriteLine("Host: " + address2.Host)
```

### См. также

* interface [IMailAddress](../imailaddress/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


