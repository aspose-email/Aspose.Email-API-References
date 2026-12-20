---
title: "Класс HtmlLoadOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.HtmlLoadOptions. Предоставляет параметры для управления тем, как экземпляры MailMessage загружаются из формата HTML. Этот класс позволяет задавать пути к ресурсам и контролировать создание представлений в виде простого текста при преобразовании HTML‑сообщений в объекты MailMessage."
type: docs
weight: 16410
url: /ru/net/aspose.email/htmlloadoptions/
---
## HtmlLoadOptions class

Предоставляет параметры для управления тем, как экземпляры [`MailMessage`](../mailmessage/) загружаются из формата HTML. Этот класс позволяет задавать пути к ресурсам и контролировать создание представлений в виде простого текста при преобразовании HTML‑сообщений в объекты MailMessage.

```csharp
public class HtmlLoadOptions : LoadOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [HtmlLoadOptions](htmlloadoptions/)() | Инициализирует новый экземпляр класса `HtmlLoadOptions` с параметрами по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [MessageFormat](../../aspose.email/loadoptions/messageformat/) { get; } | Возвращает формат, который загружает этот объект параметров, определяемый его классом: EML, MSG, MHTML, HTML и т.д. |
| [PathToResources](../../aspose.email/htmlloadoptions/pathtoresources/) { get; set; } | Получает или задает папку, относительно которой разрешаются относительные пути изображений и других ресурсов в HTML. |
| [PreferredTextEncoding](../../aspose.email/loadoptions/preferredtextencoding/) { get; set; } | Получает или задает кодировку, используемую для темы и тела сообщения независимо от того, что указано в сообщении. По умолчанию `null`: используется объявленная кодировка. |
| [PreserveEmbeddedMessageFormat](../../aspose.email/loadoptions/preserveembeddedmessageformat/) { get; set; } | Получает или задает значение, указывающее, сохраняют ли вложенные сообщения свой оригинальный формат (EML или MSG) при загрузке. По умолчанию `false`. |
| [RemoveSignature](../../aspose.email/loadoptions/removesignature/) { get; set; } | Получает или задает значение, указывающее, удаляется ли цифровая подпись из подписанного сообщения во время загрузки. |
| [ShouldAddPlainTextView](../../aspose.email/htmlloadoptions/shouldaddplaintextview/) { get; set; } | Получает или задает значение, указывающее, добавляется ли версия тела сообщения в виде простого текста. По умолчанию `false`. |

## Замечания

Используйте этот класс с [`Load`](../mailmessage/load/) для загрузки HTML‑файлов и преобразования их в объекты MailMessage. Свойство [`PathToResources`](./pathtoresources/) позволяет загружать внешние ресурсы (изображения, CSS), указанные в HTML, а [`ShouldAddPlainTextView`](./shouldaddplaintextview/) управляет тем, будет ли автоматически генерироваться альтернативный вид в виде простого текста.

## Примеры

В следующем примере показано, как загрузить HTML‑файл и сохранить внешние ресурсы.

[C#]

```csharp
// Создайте параметры загрузки HTML с указанием пути к ресурсам
var loadOptions = new HtmlLoadOptions()
{
    PathToResources = "C:\\resources\\",
    ShouldAddPlainTextView = true
};

// Загрузить HTML‑файл
using (MailMessage message = MailMessage.Load("sample.html", loadOptions))
{
    // Преобразовать в формат EML
    message.Save("output.eml", SaveOptions.DefaultEml);
}
```

[Visual Basic]

```csharp
' Create HTML load options with path to resources
Dim loadOptions As New HtmlLoadOptions() With {
    .PathToResources = "C:\resources\",
    .ShouldAddPlainTextView = True
}

' Load HTML file
Using message As MailMessage = MailMessage.Load("sample.html", loadOptions)
    ' Convert to EML format
    message.Save("output.eml", SaveOptions.DefaultEml)
End Using
```

### См. также

* class [LoadOptions](../loadoptions/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


