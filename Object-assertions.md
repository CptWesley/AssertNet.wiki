[[Home]] > [[Assertions]] > **Object assertions**

### Subcategories
* [[Enumerable assertions]]
* [[String assertions]]
* [[Numeric assertions]]
* [[Boolean assertions]]

### Introduction
This page shall contain documentation for all assertions made about objects.

### Requirements
Using these assertions requires the following package to be installed in your project: [AssertNet](https://www.nuget.org/packages/AssertNet/)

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

<details><summary>IsEquivalentTo(object)</summary><p>

###### Description
Checks that two objects are equivalent (performs a recursive deep equality-check on the object).

###### Examples

```cs
Random a = new Random(400);
Random b = new Random(400);
AssertThat(a).IsEquivalentTo(b); // Passes.
```
</p></details>

<details><summary>IsNotEquivalentTo(object)</summary><p>

###### Description
Checks that two objects are not equivalent (performs a recursive deep equality-check on the object).

###### Examples

```cs
Random a = new Random(400);
Random b = new Random(400);
AssertThat(a).IsNotEquivalentTo(b); // Fails.
a.Next();
AssertThat(a).IsNotEquivalentTo(b); // Passes.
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

<details><summary>HasHashCode(int)</summary><p>

###### Description
Checks whether an object has a given hash code.

###### Examples

```cs
AssertThat(4).HasHashCode(4); // Passes.
AssertThat(4).HasHashCode(3); // Fails.
```
</p></details>

<details><summary>DoesNotHaveHashCode(int)</summary><p>

###### Description
Checks whether an object does not have a given hash code.

###### Examples

```cs
AssertThat(4).DoesNotHaveHashCode(4); // Fails.
AssertThat(4).DoesNotHaveHashCode(3); // Passes.
```
</p></details>

<details><summary>HasSameHashCodeAs(object)</summary><p>

###### Description
Checks whether two objects have the same hash code.

###### Examples

```cs
string obj1 = "hello";
string obj2 = "hello";
string obj3 = "world";
AssertThat(obj1).HasSameHashCodeAs(obj2); // Passes.
AssertThat(obj1).HasSameHashCodeAs(obj3); // Fails.
```
</p></details>

<details><summary>DoesNotHaveSameHashCodeAs(object)</summary><p>

###### Description
Checks that two objects don't have the same hash code.

###### Examples

```cs
string obj1 = "hello";
string obj2 = "hello";
string obj3 = "world";
AssertThat(obj1).DoesNotHaveSameHashCodeAs(obj2); // Fails.
AssertThat(obj1).DoesNotHaveSameHashCodeAs(obj3); // Passes.
```
</p></details>

<details><summary>ToStringYields(object)</summary><p>

###### Description
Checks that two objects don't have the same hash code.

###### Examples

```cs
int obj = 42;
AssertThat(obj).ToStringYields("42"); // Passes.
AssertThat(obj).ToStringYields("43"); // Fails.
```
</p></details>