---
title: "Класс AlternateView"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.AlternateView. Одно представление тела сообщения, например обычный текст или HTML. Сообщение может содержать несколько представлений, и почтовый клиент отображает лучшее из поддерживаемых."
type: docs
weight: 10
url: /ru/net/aspose.email/alternateview/
---
## AlternateView class

Одно представление тела сообщения, например простой текст или HTML. Сообщение может содержать несколько представлений, и почтовый клиент отображает лучшее поддерживаемое им.

```csharp
public class AlternateView : AttachmentBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AlternateView](alternateview/#constructor)(Stream) | Инициализирует новый экземпляр класса `AlternateView` с содержимым потока. |
| [AlternateView](alternateview/#constructor_3)(string) | Инициализирует новый экземпляр класса `AlternateView` с содержимым файла. |
| [AlternateView](alternateview/#constructor_1)(Stream, ContentType) | Инициализирует новый экземпляр класса `AlternateView` с содержимым потока. |
| [AlternateView](alternateview/#constructor_2)(Stream, string) | Инициализирует новый экземпляр класса `AlternateView` с содержимым потока. |
| [AlternateView](alternateview/#constructor_4)(string, ContentType) | Инициализирует новый экземпляр класса `AlternateView` с содержимым файла. |
| [AlternateView](alternateview/#constructor_5)(string, string) | Инициализирует новый экземпляр класса `AlternateView` с содержимым файла. |

## Свойства

| Имя | Описание |
| --- | --- |
| [BaseUri](../../aspose.email/alternateview/baseuri/) { get; set; } | Получает или задает базовый URI, используемый для разрешения относительных URL в содержимом представления. |
| [ContentId](../../aspose.email/attachmentbase/contentid/) { get; set; } | Получает или задает идентификатор содержимого части, по которому HTML ссылается на неё с помощью URL `cid:`. |
| [ContentStream](../../aspose.email/attachmentbase/contentstream/) { get; set; } | Получает или задает поток, содержащий данные. |
| [ContentType](../../aspose.email/attachmentbase/contenttype/) { get; set; } | Получает или задает тип содержимого части: её тип медиа, имя и набор символов. |
| virtual [Headers](../../aspose.email/attachmentbase/headers/) { get; } | Получает MIME‑заголовки части. |
| [LinkedResources](../../aspose.email/alternateview/linkedresources/) { get; } | Получает ресурсы, встроенные в это представление, такие как изображения, на которые HTML‑представление ссылается через URL `cid:`. |
| [TransferEncoding](../../aspose.email/attachmentbase/transferencoding/) { get; set; } | Получает или задает способ кодирования содержимого для передачи, например Base64 или quoted-printable. |
| [UniqueId](../../aspose.email/attachmentbase/uniqueid/) { get; } | Получает идентификатор части, который остаётся неизменным в течение работы приложения. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateAlternateViewFromString](../../aspose.email/alternateview/createalternateviewfromstring/#createalternateviewfromstring)(string) | Создаёт представление простого текста из строки. |
| static [CreateAlternateViewFromString](../../aspose.email/alternateview/createalternateviewfromstring/#createalternateviewfromstring_1)(string, ContentType) | Создаёт представление из строки с указанным типом содержимого. |
| static [CreateAlternateViewFromString](../../aspose.email/alternateview/createalternateviewfromstring/#createalternateviewfromstring_2)(string, ContentType, TransferEncoding) | Создаёт представление из строки с указанным типом содержимого и кодировкой передачи. |
| static [CreateAlternateViewFromString](../../aspose.email/alternateview/createalternateviewfromstring/#createalternateviewfromstring_3)(string, Encoding, string) | Создаёт представление из строки с указанной кодировкой и типом медиа. |
| [Dispose](../../aspose.email/attachmentbase/dispose/)() | Освобождает ресурсы, используемые частью, включая её поток содержимого. |
| virtual [Save](../../aspose.email/attachmentbase/save/)(Stream) | Сохраняет декодированное содержимое части в поток. |
| virtual [Save](../../aspose.email/attachmentbase/save/)(string) | Сохраняет декодированное содержимое части в файл. |

## Замечания

Используйте [`CreateAlternateViewFromString`](./createalternateviewfromstring/) для создания альтернативных представлений из строкового содержимого. Добавьте альтернативные представления в [`AlternateViews`](../mailmessage/alternateviews/), чтобы включить их в сообщение.

## Примеры

В следующем примере показано, как создать и добавить AlternateView к MailMessage.

[C#]

```csharp
var eml = new MailMessage
{
	From = "AndrewIrwin@from.com",
	To = "SusanMarc@to.com",
	Subject = "This is an email"
};

// Создайте часть с простым текстом. Она отображается в клиентах, которые не поддерживают HTML.
var plainView = AlternateView.CreateAlternateViewFromString("This is my plain text content", null, "text/plain");

// Создайте HTML-часть. Чтобы вставлять изображения, необходимо использовать префикс 'cid' в значении атрибута src тега img.
// Значение cid будет соответствовать полю Content-Id встроенного ресурса. Таким образом <img src='cid:barcode'>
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


