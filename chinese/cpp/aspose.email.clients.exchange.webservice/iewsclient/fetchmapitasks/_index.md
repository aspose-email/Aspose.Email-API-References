---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::FetchMapiTasks 方法"
linktitle: "FetchMapiTasks"
articleTitle: "FetchMapiTasks"
second_title: "Aspose.Email for C++"
description: "获取 MapiTask 对象数组。"
type: docs
weight: 450
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/fetchmapitasks/
---

## FetchMapiTasks (1 of 2) {#fetchmapitasks_1}

获取 MapiTask 对象数组。

**Returns:** Fetch array of MapiTask objects.

```cpp
FetchMapiTasks(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> taskUris)
```

| 参数 | 描述 |
| --- | --- |
| taskUris | 要获取的任务 URI 列表。 |

---

## FetchMapiTasks (2 of 2) {#fetchmapitasks_2}

获取 MapiTask 对象数组。

**Returns:** Fetch array of MapiTask objects.

```cpp
FetchMapiTasks(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> taskUris, System::SharedPtr < System::Collections::Generic::IEnumerable< System::SharedPtr < Mapi::PropertyDescriptor >>> customProperties)
```

| 参数 | 描述 |
| --- | --- |
| taskUris | 要获取的任务 URI 列表。 |
| customProperties | 要检索的自定义 MAPI 属性。 |

