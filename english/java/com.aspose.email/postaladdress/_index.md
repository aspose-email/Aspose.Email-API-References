---
title: PostalAddress
second_title: Aspose.Email for Java API Reference
description: Represents a postal address with properties for street city state country and postal code.
type: docs
weight: 608
url: /java/com.aspose.email/postaladdress/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Comparable, com.aspose.ms.System.IEquatable
```
public class PostalAddress implements Comparable<PostalAddress>, System.IEquatable<PostalAddress>
```

Represents a postal address with properties for street, city, state, country, and postal code.

This class provides properties to store complete address information including street address, city, state or province, postal code, country, and country code. Use \#getCategory().getCategory() to classify the address (e.g., work, home) and \#isMailingAddress().isMailingAddress() to indicate if it should be used for mail delivery.

Use this class to manage postal addresses in contact information, particularly when working with [Contact.getPhysicalAddresses()](../../com.aspose.email/contact\#getPhysicalAddresses--) or [PostalAddressList](../../com.aspose.email/postaladdresslist).

```

 // Create postal addresses with different categories
 PostalAddress workAddress = new PostalAddress();
 workAddress.setStreet("123 Main Street");
 workAddress.setCity("New York");
 workAddress.setStateOrProvince("NY");
 workAddress.setPostalCode("10001");
 workAddress.setCountry("USA");
 workAddress.setCountryCode("US");
 workAddress.setCategory(PostalAddressCategory.getWork());
 workAddress.setMailingAddress(true);
 workAddress.setPrefered(true);

 // Add to contact
 Contact contact = new Contact();
 contact.getPhysicalAddresses().add(workAddress);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [PostalAddress()](#PostalAddress--) |  |
## Methods

| Method | Description |
| --- | --- |
| [compareTo(PostalAddress obj)](#compareTo-com.aspose.email.PostalAddress-) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [equals(PostalAddress obj)](#equals-com.aspose.email.PostalAddress-) | Determines whether the specified address is equal to the current one. |
| [equals(PostalAddress x, PostalAddress y)](#equals-com.aspose.email.PostalAddress-com.aspose.email.PostalAddress-) | Determines whether the specified object instances are considered equal. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified Object is equal to the current Object. |
| [getAddress()](#getAddress--) | Gets the address as a single block of text. |
| [getCategory()](#getCategory--) | Gets the category of this postal address. |
| [getCity()](#getCity--) | Gets the city of the address. |
| [getClass()](#getClass--) |  |
| [getCountry()](#getCountry--) | Gets the country of the address. |
| [getCountryCode()](#getCountryCode--) | Gets the country code of the address. |
| [getPostOfficeBox()](#getPostOfficeBox--) | Gets the post office box of the address. |
| [getPostalCode()](#getPostalCode--) | Gets the postal code of the address. |
| [getPrefered()](#getPrefered--) | Gets a value which defines whether this address is the preferred one of its category. |
| [getStateOrProvince()](#getStateOrProvince--) | Gets the state, province or region of the address. |
| [getStreet()](#getStreet--) | Gets the street of the address. |
| [hashCode()](#hashCode--) | GetHashCode returns a hash function for this object. |
| [hashCode(PostalAddress obj)](#hashCode-com.aspose.email.PostalAddress-) | GetHashCode returns a hash function for specified object. |
| [isMailingAddress()](#isMailingAddress--) | Gets a value which defines whether the address may be used for mailing. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(PostalAddress a, PostalAddress b)](#op-Equality-com.aspose.email.PostalAddress-com.aspose.email.PostalAddress-) | Determines whether the specified objects are equal. |
| [op_Inequality(PostalAddress a, PostalAddress b)](#op-Inequality-com.aspose.email.PostalAddress-com.aspose.email.PostalAddress-) | Determines whether the specified objects are not equal. |
| [setAddress(String value)](#setAddress-java.lang.String-) | Sets the address as a single block of text. |
| [setCategory(PostalAddressCategory value)](#setCategory-com.aspose.email.PostalAddressCategory-) | Sets the category of this postal address. |
| [setCity(String value)](#setCity-java.lang.String-) | Sets the city of the address. |
| [setCountry(String value)](#setCountry-java.lang.String-) | Sets the country of the address. |
| [setCountryCode(String value)](#setCountryCode-java.lang.String-) | Sets the country code of the address. |
| [setMailingAddress(boolean value)](#setMailingAddress-boolean-) | Sets a value which defines whether the address may be used for mailing. |
| [setPostOfficeBox(String value)](#setPostOfficeBox-java.lang.String-) | Sets the post office box of the address. |
| [setPostalCode(String value)](#setPostalCode-java.lang.String-) | Sets the postal code of the address. |
| [setPrefered(boolean value)](#setPrefered-boolean-) | Sets a value which defines whether this address is the preferred one of its category. |
| [setStateOrProvince(String value)](#setStateOrProvince-java.lang.String-) | Sets the state, province or region of the address. |
| [setStreet(String value)](#setStreet-java.lang.String-) | Sets the street of the address. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PostalAddress() {#PostalAddress--}
```
public PostalAddress()
```


### compareTo(PostalAddress obj) {#compareTo-com.aspose.email.PostalAddress-}
```
public int compareTo(PostalAddress obj)
```


Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [PostalAddress](../../com.aspose.email/postaladdress) | An object to compare with this instance, or  null . |

**Returns:**
int - This method returns: a value less than 0 if this is less than value 0 if this is equal to value a value greater than 0 if this is greater than value.
### equals(PostalAddress obj) {#equals-com.aspose.email.PostalAddress-}
```
public final boolean equals(PostalAddress obj)
```


Determines whether the specified address is equal to the current one.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [PostalAddress](../../com.aspose.email/postaladdress) | The address to compare with the current one. |

**Returns:**
boolean -  true  if both addresses have the same string representation; otherwise,  false .
### equals(PostalAddress x, PostalAddress y) {#equals-com.aspose.email.PostalAddress-com.aspose.email.PostalAddress-}
```
public final boolean equals(PostalAddress x, PostalAddress y)
```


Determines whether the specified object instances are considered equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| x | [PostalAddress](../../com.aspose.email/postaladdress) | The first object to compare. |
| y | [PostalAddress](../../com.aspose.email/postaladdress) | The second object to compare. |

**Returns:**
boolean -  true  if the objects are considered equal; otherwise,  false . If both objA and objB are  null , the method returns  true .
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determines whether the specified Object is equal to the current Object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | The Object to compare with the current Object. |

**Returns:**
boolean - Returns a boolean indicating if the passed in object obj is Equal to this.
### getAddress() {#getAddress--}
```
public final String getAddress()
```


Gets the address as a single block of text.

Use this property for an address that has not been split into its parts. When the parts are known, set \#getStreet().getStreet(), \#getCity().getCity(), \#getStateOrProvince().getStateOrProvince(), \#getPostalCode().getPostalCode() and \#getCountry().getCountry() instead.

**Returns:**
java.lang.String - The whole address on one or more lines, as it would be written on an envelope.
### getCategory() {#getCategory--}
```
public final PostalAddressCategory getCategory()
```


Gets the category of this postal address.

**Returns:**
[PostalAddressCategory](../../com.aspose.email/postaladdresscategory) - A [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) that says what the address is for, such as [PostalAddressCategory.getHome()](../../com.aspose.email/postaladdresscategory\#getHome--) or [PostalAddressCategory.getWork()](../../com.aspose.email/postaladdresscategory\#getWork--).
### getCity() {#getCity--}
```
public final String getCity()
```


Gets the city of the address.

**Returns:**
java.lang.String - The name of the city or town, for example "New York".
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCountry() {#getCountry--}
```
public final String getCountry()
```


Gets the country of the address.

**Returns:**
java.lang.String - The name of the country, for example "United States of America".
### getCountryCode() {#getCountryCode--}
```
public final String getCountryCode()
```


Gets the country code of the address.

**Returns:**
java.lang.String - The code of the country, for example "US".
### getPostOfficeBox() {#getPostOfficeBox--}
```
public final String getPostOfficeBox()
```


Gets the post office box of the address.

**Returns:**
java.lang.String - The post office box number, for example "PO Box 1234".
### getPostalCode() {#getPostalCode--}
```
public final String getPostalCode()
```


Gets the postal code of the address.

**Returns:**
java.lang.String - The postal or ZIP code, for example "10001".
### getPrefered() {#getPrefered--}
```
public final boolean getPrefered()
```


Gets a value which defines whether this address is the preferred one of its category.

[PostalAddressList.getHomeAddress()](../../com.aspose.email/postaladdresslist\#getHomeAddress--) and the other convenience properties of the containing list return the preferred address of each category.

**Returns:**
boolean -  true  when this is the address to use before the others of the same category; otherwise,  false .
### getStateOrProvince() {#getStateOrProvince--}
```
public final String getStateOrProvince()
```


Gets the state, province or region of the address.

**Returns:**
java.lang.String - The name of the state, province or region, for example "New York".
### getStreet() {#getStreet--}
```
public final String getStreet()
```


Gets the street of the address.

**Returns:**
java.lang.String - The street name and house number, for example "123 Main Street".
### hashCode() {#hashCode--}
```
public int hashCode()
```


GetHashCode returns a hash function for this object.

**Returns:**
int - Returns a hash function for this object.
### hashCode(PostalAddress obj) {#hashCode-com.aspose.email.PostalAddress-}
```
public int hashCode(PostalAddress obj)
```


GetHashCode returns a hash function for specified object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [PostalAddress](../../com.aspose.email/postaladdress) | The Object for which a hash code is to be returned. |

**Returns:**
int - Returns a hash function for specified object.
### isMailingAddress() {#isMailingAddress--}
```
public final boolean isMailingAddress()
```


Gets a value which defines whether the address may be used for mailing.

**Returns:**
boolean -  true  when post may be sent to this address; otherwise,  false .
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Equality(PostalAddress a, PostalAddress b) {#op-Equality-com.aspose.email.PostalAddress-com.aspose.email.PostalAddress-}
```
public static boolean op_Equality(PostalAddress a, PostalAddress b)
```


Determines whether the specified objects are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [PostalAddress](../../com.aspose.email/postaladdress) | First object to compare. |
| b | [PostalAddress](../../com.aspose.email/postaladdress) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are equal, otherwise  false .
### op_Inequality(PostalAddress a, PostalAddress b) {#op-Inequality-com.aspose.email.PostalAddress-com.aspose.email.PostalAddress-}
```
public static boolean op_Inequality(PostalAddress a, PostalAddress b)
```


Determines whether the specified objects are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [PostalAddress](../../com.aspose.email/postaladdress) | First object to compare. |
| b | [PostalAddress](../../com.aspose.email/postaladdress) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are not equal, otherwise  false .
### setAddress(String value) {#setAddress-java.lang.String-}
```
public final void setAddress(String value)
```


Sets the address as a single block of text.

Use this property for an address that has not been split into its parts. When the parts are known, set \#getStreet().getStreet(), \#getCity().getCity(), \#getStateOrProvince().getStateOrProvince(), \#getPostalCode().getPostalCode() and \#getCountry().getCountry() instead.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The whole address on one or more lines, as it would be written on an envelope. |

### setCategory(PostalAddressCategory value) {#setCategory-com.aspose.email.PostalAddressCategory-}
```
public final void setCategory(PostalAddressCategory value)
```


Sets the category of this postal address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) | A [PostalAddressCategory](../../com.aspose.email/postaladdresscategory) that says what the address is for, such as [PostalAddressCategory.getHome()](../../com.aspose.email/postaladdresscategory\#getHome--) or [PostalAddressCategory.getWork()](../../com.aspose.email/postaladdresscategory\#getWork--). |

### setCity(String value) {#setCity-java.lang.String-}
```
public final void setCity(String value)
```


Sets the city of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the city or town, for example "New York". |

### setCountry(String value) {#setCountry-java.lang.String-}
```
public final void setCountry(String value)
```


Sets the country of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the country, for example "United States of America". |

### setCountryCode(String value) {#setCountryCode-java.lang.String-}
```
public final void setCountryCode(String value)
```


Sets the country code of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The code of the country, for example "US". |

### setMailingAddress(boolean value) {#setMailingAddress-boolean-}
```
public final void setMailingAddress(boolean value)
```


Sets a value which defines whether the address may be used for mailing.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  true  when post may be sent to this address; otherwise,  false . |

### setPostOfficeBox(String value) {#setPostOfficeBox-java.lang.String-}
```
public final void setPostOfficeBox(String value)
```


Sets the post office box of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The post office box number, for example "PO Box 1234". |

### setPostalCode(String value) {#setPostalCode-java.lang.String-}
```
public final void setPostalCode(String value)
```


Sets the postal code of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The postal or ZIP code, for example "10001". |

### setPrefered(boolean value) {#setPrefered-boolean-}
```
public final void setPrefered(boolean value)
```


Sets a value which defines whether this address is the preferred one of its category.

[PostalAddressList.getHomeAddress()](../../com.aspose.email/postaladdresslist\#getHomeAddress--) and the other convenience properties of the containing list return the preferred address of each category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  true  when this is the address to use before the others of the same category; otherwise,  false . |

### setStateOrProvince(String value) {#setStateOrProvince-java.lang.String-}
```
public final void setStateOrProvince(String value)
```


Sets the state, province or region of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The name of the state, province or region, for example "New York". |

### setStreet(String value) {#setStreet-java.lang.String-}
```
public final void setStreet(String value)
```


Sets the street of the address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The street name and house number, for example "123 Main Street". |

### toString() {#toString--}
```
public String toString()
```


Returns a string that represents the current object.

**Returns:**
java.lang.String - Returns a string that represents the current object.
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

