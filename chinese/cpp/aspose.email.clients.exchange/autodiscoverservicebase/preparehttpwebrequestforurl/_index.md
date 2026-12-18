---
title: "Aspose::Email::Clients::Exchange::AutodiscoverServiceBase::PrepareHttpWebRequestForUrl 方法"
linktitle: "PrepareHttpWebRequestForUrl"
articleTitle: "PrepareHttpWebRequestForUrl"
second_title: "Aspose.Email for C++"
description: "创建 HttpWebRequest 实例并根据此服务对象的配置使用适当的参数进行初始化。"
type: docs
weight: 290
url: /zh/cpp/aspose.email.clients.exchange/autodiscoverservicebase/preparehttpwebrequestforurl/
---

## PrepareHttpWebRequestForUrl {#preparehttpwebrequestforurl}

创建 HttpWebRequest 实例并根据此服务对象的配置使用适当的参数进行初始化。

**Returns:** A initialized instance of HttpWebRequest.

```cpp
PrepareHttpWebRequestForUrl(System::SharedPtr < System::Uri > url, bool acceptGzipEncoding, bool allowAutoRedirect)
```

| 参数 | 描述 |
| --- | --- |
| url | HttpWebRequest 应该定位的 URL。 |
| acceptGzipEncoding | 如果为 true，则请求服务器提供 GZip 压缩的内容。 |
| allowAutoRedirect | 如果为 true，重定向响应将被自动跟随。 |

