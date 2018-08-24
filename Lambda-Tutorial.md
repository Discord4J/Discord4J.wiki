## What is a lambda?

A lambda is a shorter way of doing anonymous classes. Anonymous classes are inline implementation of interfaces that have one method. It makes your code a lot shorter and cleaner. For example, before lambdas were introduced you needed to do a lot of code to do interfaces in your code. For instance take `Consumer<T>`. This class is used to do something on an object, so that someone using the method can do something different whenever they need to. If you have
 ```java
  void method(Consumer<String> consumer) {
    String hello = "World";
    consumer.accept(hello);
  }
``` 
and you want to call that method you would have had to do:
```java
  method(new Consumer<String>() {
    @Override
    public void accept(String s) {
      System.out.println(s);
    }
  });
```
This is a lot of code for just... Something so simple. You can shorten this with lambdas. Now you just do is `method(s -> System.out.println(s));`. If you'd like to do multiple things you can do: 
```java
method(s -> {
  if(s.length() > 1) {
    System.out.println(s);
  }
})
```
the `s` means the string, if you have a interface that needs more than one variable in the method it, you just add onto that, for instance `someMethod((first, second) -> doSomethingHere());`