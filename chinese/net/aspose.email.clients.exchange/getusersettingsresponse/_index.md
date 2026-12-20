---
title: "类 GetUserSettingsResponse"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.GetUserSettingsResponse 类。表示对单个用户的 GetUsersSettings 调用的响应。"
type: docs
weight: 2070
url: /zh/net/aspose.email.clients.exchange/getusersettingsresponse/
---
## GetUserSettingsResponse class

表示对单个用户的 GetUsersSettings 调用的响应。

```csharp
public sealed class GetUserSettingsResponse : AutodiscoverResponse
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [GetUserSettingsResponse](getusersettingsresponse/)() | 初始化 `GetUserSettingsResponse` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ErrorCode](../../aspose.email.clients.exchange/autodiscoverresponse/errorcode/) { get; } | 获取服务返回的错误代码。 |
| [ErrorMessage](../../aspose.email.clients.exchange/autodiscoverresponse/errormessage/) { get; } | 获取服务返回的错误消息。 |
| [RedirectTarget](../../aspose.email.clients.exchange/getusersettingsresponse/redirecttarget/) { get; } | 获取 redirectionTarget（URL 或电子邮件地址）。 |
| [Settings](../../aspose.email.clients.exchange/getusersettingsresponse/settings/) { get; } | 获取用户请求的设置。 |
| [SmtpAddress](../../aspose.email.clients.exchange/getusersettingsresponse/smtpaddress/) { get; } | 获取此响应适用的 SMTP 地址。 |
| [UserSettingErrors](../../aspose.email.clients.exchange/getusersettingsresponse/usersettingerrors/) { get; } | 获取未能返回的设置的错误信息。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [TryGetSettingValue&lt;T&gt;](../../aspose.email.clients.exchange/getusersettingsresponse/trygetsettingvalue/)(UserSettingName, out T) | 尝试获取用户设置值。 |

### 另请参见

* class [AutodiscoverResponse](../autodiscoverresponse/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


