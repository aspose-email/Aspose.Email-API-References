---
title: "Класс LinkedResource"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.LinkedResource. Представляет встроенный ресурс, такой как изображение или файл, который может быть использован в AlternateView в электронном сообщении. Встроенные ресурсы обычно используются для встраивания изображений, шрифтов или других активов непосредственно в HTML‑содержимое письма с помощью ссылок ContentID."
type: docs
weight: 16510
url: /ru/net/aspose.email/linkedresource/
---
## LinkedResource class

Представляет встроенный ресурс (например, изображение или файл), который может быть использован в [`AlternateView`](../alternateview/) в электронном сообщении. Встроенные ресурсы обычно используются для встраивания изображений, шрифтов или других активов непосредственно в HTML‑содержимое письма с помощью ссылок Content-ID.

```csharp
public class LinkedResource : AttachmentBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [LinkedResource](linkedresource/#constructor)(Stream) | Инициализирует новый экземпляр класса `LinkedResource` с содержимым потока. |
| [LinkedResource](linkedresource/#constructor_3)(string) | Инициализирует новый экземпляр класса `LinkedResource` с содержимым файла. |
| [LinkedResource](linkedresource/#constructor_1)(Stream, ContentType) | Инициализирует новый экземпляр класса `LinkedResource` с содержимым потока. |
| [LinkedResource](linkedresource/#constructor_2)(Stream, string) | Инициализирует новый экземпляр класса `LinkedResource` с содержимым потока. |
| [LinkedResource](linkedresource/#constructor_4)(string, ContentType) | Инициализирует новый экземпляр класса `LinkedResource` с содержимым файла. |
| [LinkedResource](linkedresource/#constructor_5)(string, string) | Инициализирует новый экземпляр класса `LinkedResource` с содержимым файла. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ContentDisposition](../../aspose.email/linkedresource/contentdisposition/) { get; } | Получает заголовок `Content-Disposition` ресурса. |
| [ContentId](../../aspose.email/attachmentbase/contentid/) { get; set; } | Получает или задает идентификатор содержимого части, по которому HTML ссылается на неё с помощью URL `cid:`. |
| [ContentLink](../../aspose.email/linkedresource/contentlink/) { get; set; } | Получает или задает URI, по которому HTML ссылается на ресурс, в качестве альтернативы его идентификатору содержимого. |
| [ContentStream](../../aspose.email/attachmentbase/contentstream/) { get; set; } | Получает или задает поток, содержащий данные. |
| [ContentType](../../aspose.email/attachmentbase/contenttype/) { get; set; } | Получает или задает тип содержимого части: её тип медиа, имя и набор символов. |
| virtual [Headers](../../aspose.email/attachmentbase/headers/) { get; } | Получает MIME‑заголовки части. |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | Получает или задает способ кодирования содержимого для передачи, например Base64 или quoted-printable. |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | Получает идентификатор части, который остаётся неизменным в течение работы приложения. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateLinkedResourceFromString](../../aspose.email/linkedresource/createlinkedresourcefromstring/#createlinkedresourcefromstring)(string) | Создаёт связанный ресурс из строки. |
| static [CreateLinkedResourceFromString](../../aspose.email/linkedresource/createlinkedresourcefromstring/#createlinkedresourcefromstring_1)(string, ContentType) | Создаёт связанный ресурс из строки. |
| static [CreateLinkedResourceFromString](../../aspose.email/linkedresource/createlinkedresourcefromstring/#createlinkedresourcefromstring_2)(string, Encoding, string) | Создаёт связанный ресурс из строки. |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | Освобождает ресурсы, используемые частью, включая её поток содержимого. |
| virtual [Save](../../aspose.email/attachmentbase/save/)(Stream) | Сохраняет декодированное содержимое части в поток. |
| virtual [Save](../../aspose.email/attachmentbase/save/)(string) | Сохраняет декодированное содержимое части в файл. |

## Замечания

Встроенные ресурсы добавляются в [`LinkedResources`](../mailmessage/linkedresources/) и ссылаться в HTML-содержимом с использованием префикса 'cid:' (например, &lt;img src='cid:resourceId'&gt;). Они отличаются от обычных объектов [`Attachment`](../attachment/) тем, что встраиваются в тело сообщения, а не отображаются как загружаемые вложения.

## Примеры

В следующем примере показано, как внедрять объекты с помощью LinkedResource в электронное письмо.

[C#]

```csharp
var eml = new MailMessage
{
	From = "AndrewIrwin@from.com",
	To = "SusanMarc@to.com",
	Subject = "This is an email"
};

// Создайте часть с простым текстом. Она отображается в клиентах, которые не поддерживают HTML.
var plainView =
	AlternateView.CreateAlternateViewFromString("This is my plain text content", null, "text/plain");

// Создайте HTML-часть. Чтобы вставлять изображения, необходимо использовать префикс 'cid' в значении атрибута src тега img.
// Значение cid будет соответствовать полю Content-Id встроенного ресурса. Таким образом <img src='cid:barcode'>
// будет соответствовать LinkedResource с ContentId 'barcode'.
var htmlView =
	AlternateView.CreateAlternateViewFromString("Here is an embedded image.<img src=cid:barcode>", null,
		"text/html");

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

[Visual Basic]

```csharp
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

### См. также

* class [AttachmentBase](../attachmentbase/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


