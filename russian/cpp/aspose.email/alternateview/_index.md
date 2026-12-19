---
title: "класс Aspose::Email::AlternateView"
linktitle: "AlternateView"
articleTitle: "AlternateView"
second_title: "Aspose.Email for C++"
description: "Представляет формат просмотра сообщения."
type: docs
weight: 10
url: /ru/cpp/aspose.email/alternateview/
---

## AlternateView class

**Inherits:** Aspose::Email::AttachmentBase

Представляет формат просмотра сообщения.

В следующем примере показано, как создать и добавить AlternateView к MailMessage.

```csharp
var eml = new MailMessage
{
    From = "AndrewIrwin@from.com",
 To = "SusanMarc@to.com",
    Subject = "This is an email"
};
 
// Создайте часть с простым текстом. Она доступна клиентам, которые не поддерживают HTML.
var plainView = AlternateView.CreateAlternateViewFromString("This is my plain text content", null, "text/plain");
 
// Создайте HTML‑часть. Чтобы внедрять изображения, необходимо использовать префикс 'cid' в значении атрибута src тега img.
// Значение cid будет соответствовать заголовку Content-Id связанного ресурса. Таким образом <img src='cid:barcode'>
// будет соответствовать LinkedResource с ContentId 'barcode'.
var htmlView = AlternateView.CreateAlternateViewFromString("Here is an embedded image. <img src=cid:barcode>", null, "text/html");
 
// Создайте LinkedResource (встроенное изображение) и добавьте LinkedResource в соответствующее представление.
var barcode = new LinkedResource("1.jpg", MediaTypeNames.Image.Jpeg)
{
    ContentId = "barcode"
};
 
eml.LinkedResources.Add(barcode);
eml.AlternateViews.Add(plainView);
eml.AlternateViews.Add(htmlView);
 
eml.Save("EmbeddedImage_out.msg", SaveOptions.DefaultMsgUnicode);
```

```vb
Dim eml = New MailMessage With {
.From = "AndrewIrwin@from.com",
.[To] = "SusanMarc@to.com",
.Subject = "This is an email"
}
 
' Create the plain text part It is viewable by those clients that don't support HTML
Dim plainView = AlternateView.CreateAlternateViewFromString("This is my plain text content", Nothing, "text/plain")
 
' Create the HTML part.To embed images, we need to use the prefix 'cid' in the img src value.
' The cid value will map to the Content-Id of a Linked resource. Thus <img src='cid:barcode'>
' will map to a LinkedResource with a ContentId of 'barcode'.
Dim htmlView = AlternateView.CreateAlternateViewFromString("Here is an embedded image.<img src=cid:barcode>", Nothing, "text/html")
 
' Create the LinkedResource (embedded image) and Add the LinkedResource to the appropriate view
Dim barcode = New LinkedResource("1.jpg", MediaTypeNames.Image.Jpeg) With {
  .ContentId = "barcode"
        }
 
eml.LinkedResources.Add(barcode)
eml.AlternateViews.Add(plainView)
eml.AlternateViews.Add(htmlView)
eml.Save("EmbeddedImage_out.msg", SaveOptions.DefaultMsgUnicode)
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AlternateView (8 overloads)](./alternateview/) | Инициализирует новый экземпляр класса AlternateView. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](./clone/) |  |
| [ConvertToMapiAttachment](./converttomapiattachment/) | Реализует Aspose::Email::AttachmentBase. |
| [CreateAlternateViewFromString (5 overloads)](./createalternateviewfromstring/) | Создаёт AlternateView, используя содержимое, указанное в строке. |
| [Dispose](./dispose/) | Освобождает неуправляемые и, при необходимости, управляемые ресурсы. |
| [get_BaseUri](./get_baseuri/) | Получает базовый URI. |
| [get_LinkedResources](./get_linkedresources/) | Получает набор встроенных ресурсов, на которые ссылается этот альтернативный просмотр. |
| [set_BaseUri](./set_baseuri/) | Устанавливает базовый URI. |
| [baseObject](./baseobject/) | Ссылка на базовый объект |

