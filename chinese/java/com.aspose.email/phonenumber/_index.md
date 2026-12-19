---
title: "PhoneNumber"
second_title: "Aspose.Email for Java API 参考"
description: "表示电话号码。"
type: docs
weight: 589
url: /zh/java/com.aspose.email/phonenumber/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Comparable, com.aspose.ms.System.IEquatable
```
public class PhoneNumber implements Comparable<PhoneNumber>, System.IEquatable<PhoneNumber>
```

表示电话号码。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [PhoneNumber()](#PhoneNumber--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [compareTo(PhoneNumber obj)](#compareTo-com.aspose.email.PhoneNumber-) | 比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于该对象之前、之后，还是与其处于相同位置。 |
| [equals(PhoneNumber obj)](#equals-com.aspose.email.PhoneNumber-) | 确定指定的 Object 是否等于当前 Object。 |
| [equals(PhoneNumber x, PhoneNumber y)](#equals-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-) | 确定指定的对象实例是否被视为相等。 |
| [equals(Object obj)](#equals-java.lang.Object-) | 确定指定的 Object 是否等于当前 Object。 |
| [getCategory()](#getCategory--) | 获取或设置对象类别 |
| [getClass()](#getClass--) |  |
| [getNumber()](#getNumber--) | 获取或设置电话号码 |
| [getPrefered()](#getPrefered--) | 获取或设置一个值，以定义电话号码是否为首选。 |
| [hashCode()](#hashCode--) | GetHashCode 为此对象返回哈希函数。 |
| [hashCode(PhoneNumber obj)](#hashCode-com.aspose.email.PhoneNumber-) | GetHashCode 为指定对象返回哈希函数。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(PhoneNumber a, PhoneNumber b)](#op-Equality-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-) | 确定指定的对象是否相等。 |
| [op_Inequality(PhoneNumber a, PhoneNumber b)](#op-Inequality-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-) | 确定指定的对象是否不相等。 |
| [setCategory(PhoneNumberCategory value)](#setCategory-com.aspose.email.PhoneNumberCategory-) | 获取或设置对象类别 |
| [setNumber(String value)](#setNumber-java.lang.String-) | 获取或设置电话号码 |
| [setPrefered(boolean value)](#setPrefered-boolean-) | 获取或设置一个值，以定义电话号码是否为首选。 |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PhoneNumber() {#PhoneNumber--}
```
public PhoneNumber()
```


### compareTo(PhoneNumber obj) {#compareTo-com.aspose.email.PhoneNumber-}
```
public final int compareTo(PhoneNumber obj)
```


比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于该对象之前、之后，还是与其处于相同位置。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | [PhoneNumber](../../com.aspose.email/phonenumber) | 用于与此实例比较的对象，或 null。 |

**Returns:**
int - 此方法返回：如果 this 小于 value，则返回小于 0 的值；如果 this 等于 value，则返回 0；如果 this 大于 value，则返回大于 0 的值。
### equals(PhoneNumber obj) {#equals-com.aspose.email.PhoneNumber-}
```
public final boolean equals(PhoneNumber obj)
```


确定指定的 Object 是否等于当前 Object。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | [PhoneNumber](../../com.aspose.email/phonenumber) | 用于与当前 Object 比较的 Object。 |

**Returns:**
boolean - 返回一个布尔值，指示传入的对象 obj 是否等于此对象。
### equals(PhoneNumber x, PhoneNumber y) {#equals-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-}
```
public final boolean equals(PhoneNumber x, PhoneNumber y)
```


确定指定的对象实例是否被视为相等。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | [PhoneNumber](../../com.aspose.email/phonenumber) | 要比较的第一个对象。 |
| y | [PhoneNumber](../../com.aspose.email/phonenumber) | 要比较的第二个对象。 |

**Returns:**
boolean - 如果对象被视为相等，则为 true；否则为 false。如果 objA 和 objB 均为 null，方法返回 true。
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


确定指定的 Object 是否等于当前 Object。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object | 用于与当前 Object 比较的 Object。 |

**Returns:**
boolean - 返回一个布尔值，指示传入的对象 obj 是否等于此对象。
### getCategory() {#getCategory--}
```
public final PhoneNumberCategory getCategory()
```


获取或设置对象类别

**Returns:**
[PhoneNumberCategory](../../com.aspose.email/phonenumbercategory)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getNumber() {#getNumber--}
```
public final String getNumber()
```


获取或设置电话号码

**Returns:**
java.lang.String
### getPrefered() {#getPrefered--}
```
public final boolean getPrefered()
```


获取或设置一个值，以定义电话号码是否为首选。

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


GetHashCode 为此对象返回哈希函数。

**Returns:**
int - 返回此对象的哈希函数。
### hashCode(PhoneNumber obj) {#hashCode-com.aspose.email.PhoneNumber-}
```
public int hashCode(PhoneNumber obj)
```


GetHashCode 为指定对象返回哈希函数。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | [PhoneNumber](../../com.aspose.email/phonenumber) | 要返回其哈希码的对象。 |

**Returns:**
int - 为指定的对象返回哈希函数。
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Equality(PhoneNumber a, PhoneNumber b) {#op-Equality-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-}
```
public static boolean op_Equality(PhoneNumber a, PhoneNumber b)
```


确定指定的对象是否相等。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [PhoneNumber](../../com.aspose.email/phonenumber) | 要比较的第一个对象 |
| b | [PhoneNumber](../../com.aspose.email/phonenumber) | 要比较的第二个对象 |

**Returns:**
boolean - 如果对象相等则返回 true，否则返回 false。
### op_Inequality(PhoneNumber a, PhoneNumber b) {#op-Inequality-com.aspose.email.PhoneNumber-com.aspose.email.PhoneNumber-}
```
public static boolean op_Inequality(PhoneNumber a, PhoneNumber b)
```


确定指定的对象是否不相等。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| a | [PhoneNumber](../../com.aspose.email/phonenumber) | 要比较的第一个对象 |
| b | [PhoneNumber](../../com.aspose.email/phonenumber) | 要比较的第二个对象 |

**Returns:**
boolean - 如果对象不相等则返回 true，否则返回 false。
### setCategory(PhoneNumberCategory value) {#setCategory-com.aspose.email.PhoneNumberCategory-}
```
public final void setCategory(PhoneNumberCategory value)
```


获取或设置对象类别

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [PhoneNumberCategory](../../com.aspose.email/phonenumbercategory) |  |

### setNumber(String value) {#setNumber-java.lang.String-}
```
public final void setNumber(String value)
```


获取或设置电话号码

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setPrefered(boolean value) {#setPrefered-boolean-}
```
public final void setPrefered(boolean value)
```


获取或设置一个值，以定义电话号码是否为首选。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### toString() {#toString--}
```
public String toString()
```


返回表示当前对象的字符串。

**Returns:**
java.lang.String - 返回表示当前对象的字符串。
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

