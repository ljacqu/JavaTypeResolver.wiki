## Type parameter and type argument
Declaration of type variables are called _type parameters_ and the concrete values passed into them are referred to as _type arguments_.

```java
class Optional<T> { // T: type parameter
}

class Container {
  // String is the type argument
  private Optional<String> stringOpt;
}
```

Source: https://docs.oracle.com/javase/tutorial/java/generics/types.html

## Nested classes vs. inner classes
A nested, non-static class is called an _inner class_. If it is static it's simply called _static nested class_.
```java
class Container {
  class InnerClass {
  }

  static class StaticNestedClass {
  }
}
```

Source: https://docs.oracle.com/javase/tutorial/java/javaOO/nested.html