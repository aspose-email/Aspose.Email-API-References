---
title: "Metered.SetMeteredKey"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Metered. Активирует лицензию с учётом тарификации с помощью публичного и приватного ключей"
type: docs
weight: 40
url: /ru/net/aspose.email/metered/setmeteredkey/
---
## Metered.SetMeteredKey method

Активирует измеряемую лицензию с помощью публичного и приватного ключей.

```csharp
public void SetMeteredKey(string publicKey, string privateKey)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| publicKey | String | Публичный ключ. |
| privateKey | String | Приватный ключ. |

## Замечания

Вызовите его один раз при запуске приложения. Если данные о потреблении не могут быть загружены более чем 24 часа, лицензия переходит в режим оценки; периодически проверяйте [`IsMeteredLicensed`](../ismeteredlicensed/) и вызывайте этот метод снова при необходимости.

### См. также

* class [Metered](../)
* namespace [Aspose.Email](../../metered/)
* assembly [Aspose.Email](../../../)


