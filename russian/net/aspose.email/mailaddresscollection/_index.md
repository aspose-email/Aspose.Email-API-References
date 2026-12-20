---
title: "Класс MailAddressCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.MailAddressCollection. Список адресов электронной почты, например получателей сообщения"
type: docs
weight: 16590
url: /ru/net/aspose.email/mailaddresscollection/
---
## MailAddressCollection class

Список адресов электронной почты, например получателей сообщения.

```csharp
public class MailAddressCollection : Collection<MailAddress>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MailAddressCollection](mailaddresscollection/)() | Конструктор по умолчанию. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email/mailaddresscollection/add/#add)(MailAddress) | Добавляет адрес в коллекцию. |
| [Add](../../aspose.email/mailaddresscollection/add/#add_2)(string) | Добавляет один или несколько адресов в коллекцию. |
| [AddRange](../../aspose.email/mailaddresscollection/addrange/#addrange_1)(IEnumerable&lt;MailAddress&gt;) | Добавляет последовательность адресов. |
| [AddRange](../../aspose.email/mailaddresscollection/addrange/#addrange)(MailAddressCollection) | Добавляет адреса из другой коллекции. |
| [Copy](../../aspose.email/mailaddresscollection/copy/)() | Создаёт копию коллекции. |
| override [ToString](../../aspose.email/mailaddresscollection/tostring/)() | Возвращает адреса в виде списка, разделённого запятыми, как записано в заголовке. |
| [implicit operator](../../aspose.email/mailaddresscollection/op_implicit/#op_implicit) | Выполняет неявное преобразование из [`MailAddress`](../mailaddress/) в `MailAddressCollection`. (2 оператора) |

## Замечания

Строка неявно преобразуется в этот класс, поэтому `msg.To = \"a@example.com, b@example.com\";` работает.

## Примеры

В этом примере получатели добавляются к сообщению несколькими способами.

[C#]

```csharp
var msg = new MailMessage();
msg.From = new MailAddress("sender@example.com", "Sender");

// список, разделённый запятыми
msg.To.Add("alice@example.com, bob@example.com");

// один адрес с отображаемым именем
msg.CC.Add(new MailAddress("carol@example.com", "Carol"));

// неявное преобразование из строки
msg.Bcc = "audit@example.com";

foreach (MailAddress address in msg.To)
{
    Console.WriteLine(address.Address);
}
```

[Visual Basic]

```csharp
Dim msg = New MailMessage()
msg.From = New MailAddress("sender@example.com", "Sender")

' a comma-separated list
msg.To.Add("alice@example.com, bob@example.com")

' one address with a display name
msg.CC.Add(New MailAddress("carol@example.com", "Carol"))

' implicit conversion from a string
msg.Bcc = "audit@example.com"

For Each address As MailAddress In msg.To
    Console.WriteLine(address.Address)
Next
```

### См. также

* class [MailAddress](../mailaddress/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


