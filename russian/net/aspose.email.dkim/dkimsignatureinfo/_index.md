---
title: "Класс DKIMSignatureInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.DKIM.DKIMSignatureInfo. Описывает, как сообщение подписывается с помощью DKIM и что помещается в заголовок DKIMSignature."
type: docs
weight: 17380
url: /ru/net/aspose.email.dkim/dkimsignatureinfo/
---
## DKIMSignatureInfo class

Описывает, как сообщение подписывается с помощью DKIM и что помещается в заголовок DKIM-Signature.

```csharp
public class DKIMSignatureInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [DKIMSignatureInfo](dkimsignatureinfo/)(string, string) | Инициализирует новый экземпляр класса `DKIMSignatureInfo` с DNS‑селектором и доменом открытого ключа. |

## Свойства

| Имя | Описание |
| --- | --- |
| [BodyCanonicalization](../../aspose.email.dkim/dkimsignatureinfo/bodycanonicalization/) { get; set; } | Получает или задает, как тело сообщения нормализуется перед хешированием (вторая часть тега c=). По умолчанию `Relaxed`. |
| [Domain](../../aspose.email.dkim/dkimsignatureinfo/domain/) { get; set; } | Получает или задает домен, чьи DNS TXT‑записи публикуют открытый ключ (тег d=). |
| [HashAlgorithm](../../aspose.email.dkim/dkimsignatureinfo/hashalgorithm/) { get; set; } | Получает или задает алгоритм, используемый для хеширования подписанных заголовков и тела (тег a=). По умолчанию `RSASha1`. |
| [HeaderCanonicalization](../../aspose.email.dkim/dkimsignatureinfo/headercanonicalization/) { get; set; } | Получает или задает, как подписанные заголовки нормализуются перед хешированием (первая часть тега c=). По умолчанию `Relaxed`. |
| [Headers](../../aspose.email.dkim/dkimsignatureinfo/headers/) { get; } | Получает имена заголовков, включаемых в подпись (тег h=). Добавьте как минимум From, иначе подпись будет недействительной. |
| [Selector](../../aspose.email.dkim/dkimsignatureinfo/selector/) { get; set; } | Получает или задает селектор, указывающий проверяющим, какой открытый ключ домена использовать (тег s=). |
| [Time](../../aspose.email.dkim/dkimsignatureinfo/time/) { get; set; } | Получает или задает временную метку подписи — время создания подписи (t=). По умолчанию (null) — неизвестное время создания. |

## Замечания

Установите DNS‑селектор и домен опубликованного открытого ключа, перечислите заголовки для подписи в `Headers`, затем передайте экземпляр в `MailMessage.DKIMSign` вместе с закрытым ключом, загруженным с помощью `PemReader`.

### См. также

* namespace [Aspose.Email.DKIM](../../aspose.email.dkim/)
* assembly [Aspose.Email](../../)


