---
title: "类 TokenProvider"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.TokenProvider 类。TokenProvider 类用于检索邮件服务的访问令牌"
type: docs
weight: 16040
url: /zh/net/aspose.email.clients/tokenprovider/
---
## TokenProvider class

类 TokenProvider 允许检索邮件服务的访问令牌。

```csharp
public class TokenProvider : ITokenProvider
```

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [ClientId](../../aspose.email.clients/tokenprovider/clientid/) { get; } | 在应用程序注册期间获取的客户端 ID。 |
| virtual [ClientSecret](../../aspose.email.clients/tokenprovider/clientsecret/) { get; } | 在应用程序注册期间获取的客户端密钥。 |
| virtual [ExtraParameters](../../aspose.email.clients/tokenprovider/extraparameters/) { get; } | 获取请求的额外参数 |
| virtual [Login](../../aspose.email.clients/tokenprovider/login/) { get; set; } | 获取或设置基本授权的登录名 |
| virtual [Password](../../aspose.email.clients/tokenprovider/password/) { get; set; } | 获取或设置基本授权的密码 |
| virtual [RefreshToken](../../aspose.email.clients/tokenprovider/refreshtoken/) { get; } | OAuth 2.0 刷新令牌 |
| virtual [RequestUrl](../../aspose.email.clients/tokenprovider/requesturl/) { get; } | 获取访问令牌的 URL。 |
| virtual [UseBasicAuthorization](../../aspose.email.clients/tokenprovider/usebasicauthorization/) { get; set; } | 获取或设置指示是否使用基本授权的值 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [GetInstance](../../aspose.email.clients/tokenprovider/getinstance/)(string, string, string, string) | 获取针对定义参数的 OutlookTokenProvider 实例。 |
| virtual [Dispose](../../aspose.email.clients/tokenprovider/dispose/)() | 执行资源释放。 |
| virtual [GetAccessToken](../../aspose.email.clients/tokenprovider/getaccesstoken/#getaccesstoken)() | 获取 oAuth 访问令牌。如果令牌存在且其过期日期未过期，则返回当前令牌；否则向服务器请求新令牌。 |
| virtual [GetAccessToken](../../aspose.email.clients/tokenprovider/getaccesstoken/#getaccesstoken_1)(bool) | 获取 oAuth 访问令牌。 |

## 其他成员

| 名称 | 描述 |
| --- | --- |
| static class [Google](../../aspose.email.clients/tokenprovider.google) | 提供 Google 邮件服务器的 TokenProvider 实例。 |
| static class [Outlook](../../aspose.email.clients/tokenprovider.outlook) | 提供 Outlook 邮件服务器的 TokenProvider 实例 |

### 另请参见

* interface [ITokenProvider](../itokenprovider/)
* namespace [Aspose.Email.Clients](../../aspose.email.clients/)
* assembly [Aspose.Email](../../)


