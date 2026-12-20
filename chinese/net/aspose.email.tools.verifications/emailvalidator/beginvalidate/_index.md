---
title: "EmailValidator.BeginValidate"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmailValidator 方法。开始对电子邮件地址的异步验证过程"
type: docs
weight: 70
url: /zh/net/aspose.email.tools.verifications/emailvalidator/beginvalidate/
---
## EmailValidator.BeginValidate method

开始对电子邮件地址的异步验证过程。

```csharp
public IAsyncResult BeginValidate(string mailAddress, ValidationPolicy policy, 
    out ValidationResult result, AsyncCallback asyncCallback, object stateObject)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailAddress | 字符串 | 要验证的电子邮件地址。 |
| policy | ValidationPolicy | 验证过程的策略。 |
| result | ValidationResult& | 验证过程的结果。 |
| asyncCallback | AsyncCallback | AsyncCallback 委托 |
| stateObject | Object | 包含此请求状态信息的对象。 |

### 返回值

引用异步连接的 IAsyncResult。

### 另请参见

* enum [ValidationPolicy](../../validationpolicy/)
* class [ValidationResult](../../validationresult/)
* class [EmailValidator](../)
* namespace [Aspose.Email.Tools.Verifications](../../emailvalidator/)
* assembly [Aspose.Email](../../../)


