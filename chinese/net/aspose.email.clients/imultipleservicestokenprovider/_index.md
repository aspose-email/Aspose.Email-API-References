---
title: "接口 IMultipleServicesTokenProvider"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.IMultipleServicesTokenProvider 接口。定义允许检索访问令牌的接口"
type: docs
weight: 14960
url: /zh/net/aspose.email.clients/imultipleservicestokenprovider/
---
## IMultipleServicesTokenProvider interface

定义允许检索访问令牌的接口。

```csharp
public interface IMultipleServicesTokenProvider : IDisposable
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetAccessToken](../../aspose.email.clients/imultipleservicestokenprovider/getaccesstoken/#getaccesstoken_1)(string) | 获取 oAuth 访问令牌。如果令牌存在且其过期日期未过期，则返回当前令牌；否则向服务器请求新令牌。 |
| [GetAccessToken](../../aspose.email.clients/imultipleservicestokenprovider/getaccesstoken/#getaccesstoken)(bool, string) | 获取 oAuth 访问令牌。 |

### 另请参见

* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


