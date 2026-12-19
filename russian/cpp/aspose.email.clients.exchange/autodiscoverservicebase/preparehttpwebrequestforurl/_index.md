---
title: "Aspose::Email::Clients::Exchange::AutodiscoverServiceBase::PrepareHttpWebRequestForUrl метод"
linktitle: "PrepareHttpWebRequestForUrl"
articleTitle: "PrepareHttpWebRequestForUrl"
second_title: "Aspose.Email for C++"
description: "Создаёт экземпляр HttpWebRequest и инициализирует его соответствующими параметрами на основе конфигурации этого сервисного объекта."
type: docs
weight: 290
url: /ru/cpp/aspose.email.clients.exchange/autodiscoverservicebase/preparehttpwebrequestforurl/
---

## PrepareHttpWebRequestForUrl {#preparehttpwebrequestforurl}

Создаёт экземпляр HttpWebRequest и инициализирует его соответствующими параметрами на основе конфигурации этого сервисного объекта.

**Returns:** A initialized instance of HttpWebRequest.

```cpp
PrepareHttpWebRequestForUrl(System::SharedPtr < System::Uri > url, bool acceptGzipEncoding, bool allowAutoRedirect)
```

| Параметр | Описание |
| --- | --- |
| url | URL, на который должен быть направлен HttpWebRequest. |
| acceptGzipEncoding | Если true, запросить у сервера сжатый GZip контент. |
| allowAutoRedirect | Если true, ответы о перенаправлении будут автоматически следовать. |

