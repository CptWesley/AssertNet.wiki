[[Home]] > [[Assertions]] > **Object assertions**

### Subcategories
* [[Enumerable assertions]]
* [[String assertions]]
* [[Numeric assertions]]
* [[Boolean assertions]]

### Introduction
This page shall contain documentation for all assertions made about objects.

### Requirements
Using these assertions requires **one** of the following packages to be installed in your project:
- [AssertNet.Xunit](https://www.nuget.org/packages/AssertNet.Xunit/)
- [AssertNet.NUnit](https://www.nuget.org/packages/AssertNet.NUnit/)
- [AssertNet.MSTest](https://www.nuget.org/packages/AssertNet.MSTest/)

### Assertions
<details><summary>IsEqualTo(object)</summary><p>

###### Description
Checks that two objects are equal.

###### Examples

```cs
AssertThat(5).IsEqualTo(5);
```
</p></details>

<details><summary>IsNotEqualTo(object)</summary><p>

###### Description
Checks that two objects are not equal.

###### Examples

```cs
AssertThat(1).IsNotEqualTo(2);
```
</p></details>

<details><summary>IsSameAs(object)</summary><p>

###### Description
Checks that two objects are the same object.

###### Examples

```cs
StringBuilder sb = new StringBuilder();
AssertThat(sb).IsSameAs(sb);
```
</p></details>

<details><summary>IsNotSameAs(object)</summary><p>

###### Description
Checks that two objects are not the same object.

###### Examples

```cs
StringBuilder sb1 = new StringBuilder();
StringBuilder sb2 = new StringBuilder();
AssertThat(sb1).IsNotSameAs(sb2);
```
</p></details>

<details><summary>IsNull()</summary><p>

###### Description
Checks that an object is null.

###### Examples

```cs
string str = null;
AssertThat(str).IsNull();
```
</p></details>

<details><summary>IsNotNull()</summary><p>

###### Description
Checks that an object is not null.

###### Examples

```cs
string str = "Hello world!";
AssertThat(str).IsNotNull();
```
</p></details>

<details><summary>IsInstanceOf(Type)</summary><p>

###### Description
Checks whether an object is an instance of a given type.

###### Examples

```cs
string str = "Hello world!";
Type type = str.GetType();
AssertThat(str).IsInstanceOf(type);
AssertThat(str).IsInstanceOf<string>();
```
</p></details>

<details><summary>IsNotInstanceOf(Type)</summary><p>

###### Description
Checks whether an object is not an instance of a given type.

###### Examples

```cs
string str = "Hello world!";
Type type = 5.GetType();
AssertThat(str).IsNotInstanceOf(type);
AssertThat(str).IsNotInstanceOf<int>();
```
</p></details>

<details><summary>IsExactlyInstanceOf(Type)</summary><p>

###### Description
Checks whether an object is an instance of an exact type.

###### Examples

```cs
IEnumerable<int> ints = new List<int>();
AssertThat(str).IsExactlyInstanceOf(typeof(List<int>));
AssertThat(str).IsExactlyInstanceOf<List<int>>();
```
</p></details>

<details><summary>IsNotExactlyInstanceOf(Type)</summary><p>

###### Description
Checks whether an object is not an exact instance of a given type.

###### Examples

```cs
IEnumerable<int> ints = new List<int>();
AssertThat(str).IsNotExactlyInstanceOf(typeof(IEnumerable<int>));
AssertThat(str).IsNotExactlyInstanceOf<IEnumerable<int>>();
```
</p></details>

<details><summary>IsIn(IEnumerable)</summary><p>

###### Description
Checks whether an object is in a given enumerable.

###### Examples

```cs
IEnumerable<int> ints = new int[] { 1, 2, 3};
AssertThat(2).IsIn(ints);
```
</p></details>

<details><summary>IsNotIn(IEnumerable)</summary><p>

###### Description
Checks whether an object is not in a given enumerable.

###### Examples

```cs
IEnumerable<int> ints = new int[] { 1, 2, 3};
AssertThat(4).IsIn(ints);
```
</p></details>

<details><summary>Satisfies(Func&lt;TTarget, bool&gt;)</summary><p>

###### Description
Checks whether an object satisfies a certain condition.

###### Examples

```cs
AssertThat(4).Satisfies(x => x > 0);
```
</p></details>

<details><summary>DoesNotSatisfy(Func&lt;TTarget, bool&gt;)</summary><p>

###### Description
Checks whether an object does not satisfy a given condition.

###### Examples

```cs
AssertThat(4).DoesNotSatisfy(x => x == 0);
```
</p></details>