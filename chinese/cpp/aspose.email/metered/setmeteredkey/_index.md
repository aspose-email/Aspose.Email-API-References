---
title: "Aspose::Email::Metered::SetMeteredKey 方法"
linktitle: "SetMeteredKey"
articleTitle: "SetMeteredKey"
second_title: "Aspose.Email for C++"
description: "设置计量的公钥和私钥。"
type: docs
weight: 90
url: /zh/cpp/aspose.email/metered/setmeteredkey/
---

## SetMeteredKey {#setmeteredkey}

设置计量公共密钥和私钥。如果您购买了计量许可证，在启动应用程序时应调用此 API，通常这就足够了。然而，如果始终无法上传消耗数据且超过 24 小时，许可证将被设置为评估状态。为避免这种情况，您应定期检查许可证状态，如果是评估状态，请再次调用此 API。

**Returns:** void Aspose::Email::

```cpp
SetMeteredKey(System::String publicKey, System::String privateKey)
```

| 参数 | 描述 |
| --- | --- |
| publicKey | 公钥 |
| privateKey | 私钥 |

