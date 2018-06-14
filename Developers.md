## Developer Conventions

One of the goals of the BDNS reference implementation is to maintain zero external dependencies, so all code must be written using only what is available in the Java API.

## Value Objects

Essentially, the BDNS reference implementation is a collection of value objects representing the various namespace specific implementations of the core object types.

### Guidelines

All of the value objects should be immutable, all internal state is either final or transient/volitile (e.g. cached `toString` representations).

When possible prefer to match to the internal field type with the accessor method return type (e.g. if an interface requires an `Optional` return type, the field should be an `Optional` even if it is always present).

Prefer Java bean style accessors, i.e. use `getFoo()` instead of `foo()`.

Provide implementations for `hashCode`, `equals`, `toString`. If applicable, implement `Comparable`.

Provide static `valueOf(String)` and `parse(CharSequence)` factory methods. The `valueOf(String)` is commonly located by frameworks looking to provide automatic conversion, however the `parse(CharSequence)` allows for more efficient parsing from sliced sources. In nearly all cases the `valueOf` should just invoke the `parse` method. Neither method should ever allow `null` input.

Provide a `Builder` if there are more then two state fields on the object.

Aggressively preserve inputs so representations can "round-trip" through the value object. This means that `T.valueOf(t.toString()).toString().equals(t.toString())` even when there are default values. This impacts the implementation of `hashCode` and `equals` as well: if there is a default value and the internal state preserves absence, the equality must account for the default value.

### Class organization:
1.  `private T(Builder builder)`
2.  `public V get*()`
3.  Non-state methods
4.  `public Builder newBuilder() { return new Builder(this); }`
5.  `public int hashCode()`
6.  `public boolean equals(Object obj)`
7.  `public int compareTo(T o)`
8.  `public String toString()`
9.  `public static T valueOf(String input) { return parse(input); }`
10. `public static T parse(CharSequence input)`
11. `public static final class Builder`
    1. `public Builder()`
    2. `private Builder(T t)`
    3. `public Builder *`
    4. `public T build() { return new T(this); }`