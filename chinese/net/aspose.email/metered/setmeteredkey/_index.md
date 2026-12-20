---
title: "Metered.SetMeteredKey"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Metered 方法。使用公钥和私钥激活计量许可证"
type: docs
weight: 40
url: /zh/net/aspose.email/metered/setmeteredkey/
---
## Metered.SetMeteredKey method

使用公钥和私钥激活计量许可证。

```csharp
public void SetMeteredKey(string publicKey, string privateKey)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| publicKey | 字符串 | 公钥。 |
| privateKey | 字符串 | 私钥。 |

## 备注

在应用程序启动时调用一次。如果消费数据超过 24 小时无法上传，许可证将回退为评估模式；请定期检查 [`IsMeteredLicensed`](../ismeteredlicensed/) 并在需要时再次调用此方法。

### 另请参见

* class [Metered](../)
* namespace [Aspose.Email](../../metered/)
* assembly [Aspose.Email](../../../)


