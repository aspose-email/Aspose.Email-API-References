---
title: "IAsyncResultExt"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет расширенный статус асинхронной операции."
type: docs
weight: 772
url: /ru/java/com.aspose.email/iasyncresultext/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IAsyncResult
```
public interface IAsyncResultExt extends System.IAsyncResult
```

Представляет расширенный статус асинхронной операции.
## Методы

| Метод | Описание |
| --- | --- |
| [getErrorInfo()](#getErrorInfo--) | Возвращает значение, представляющее ошибку операции. |
| [isCanceled()](#isCanceled--) | Возвращает значение, указывающее, завершилась ли асинхронная операция синхронно. |
### getErrorInfo() {#getErrorInfo--}
```
public abstract RuntimeException getErrorInfo()
```


Возвращает значение, представляющее ошибку операции.

**Returns:**
java.lang.RuntimeException
### isCanceled() {#isCanceled--}
```
public abstract boolean isCanceled()
```


Возвращает значение, указывающее, завершилась ли асинхронная операция синхронно.

**Returns:**
boolean
