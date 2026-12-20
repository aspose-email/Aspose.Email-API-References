---
title: "Класс AmpForm"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Amp.AmpForm. Расширение ampform позволяет создавать формы для отправки полей ввода в AMP‑документе."
type: docs
weight: 100
url: /ru/net/aspose.email.amp/ampform/
---
## AmpForm class

Расширение amp-form позволяет создавать формы для отправки полей ввода в AMP‑документе.

```csharp
public class AmpForm : AmpComponent
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AmpForm](ampform/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Action](../../aspose.email.amp/ampform/action/) { get; set; } | Указывает серверный endpoint для обработки ввода формы. Значение должно быть URL https (абсолютным или относительным) и не должно быть ссылкой на CDN. |
| [ActionXhr](../../aspose.email.amp/ampform/actionxhr/) { get; set; } | Указывает серверный endpoint для обработки ввода формы и отправки формы через XMLHttpRequest (XHR). |
| [Attributes](../../aspose.email.amp/ampcomponent/attributes/) { get; } | AMP предоставляет набор общих атрибутов, которые расширяются многими компонентами AMP. |
| [Fallback](../../aspose.email.amp/ampcomponent/fallback/) { get; set; } | Fallback — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент. |
| [Fieldset](../../aspose.email.amp/ampform/fieldset/) { get; } | Список полей. |
| [Method](../../aspose.email.amp/ampform/method/) { get; set; } | Атрибут method сообщает серверу о методе запроса. |
| [Placeholder](../../aspose.email.amp/ampcomponent/placeholder/) { get; set; } | Элемент, помеченный атрибутом placeholder, выступает в качестве заполнителя для родительского элемента AMP. Если указан, элемент placeholder должен быть прямым дочерним элементом элемента AMP. |
| override [RequiredScript](../../aspose.email.amp/ampform/requiredscript/) { get; } | Обязательный скрипт, который необходимо добавить в секцию head. |
| [Target](../../aspose.email.amp/ampform/target/) { get; set; } | Указывает, где отображать ответ формы после её отправки. Значение должно быть _blank или _top. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToAmpHtml](../../aspose.email.amp/ampform/toamphtml/)() | Представляет HTML‑версию компонента amp. |
| override [ToHtml](../../aspose.email.amp/ampform/tohtml/)() | Представляет HTML‑версию компонента. |

### См. также

* class [AmpComponent](../ampcomponent/)
* namespace [Aspose.Email.Amp](../../aspose.email.amp/)
* assembly [Aspose.Email](../../)


