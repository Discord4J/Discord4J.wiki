## Introduction
A [lambda](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html) is an alternative way to define specific [anonymous classes](https://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html) to help make your code a lot shorter, cleaner, and easier to understand. In order for a lambda to be defined it must meet the following conditions:
1. The type must be an [interface](https://docs.oracle.com/javase/tutorial/java/concepts/interface.html).
2. The interface must have one and only one [non-default method](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html).

For example, the following can never be expressed as a lambda.
```java
class CannotBeALambdaBecauseAClass {
}
```
```java
interface CannotBeALambdaBecauseNoNonDefaultMethods {
    default void printHelloWorld() {
        System.out.println("Hello World");
    }
}
```
```java
interface CannotBeALambdaBecauseTooManyNonDefaultMethods {
    void printHelloWorld();
    int returnAnswerToTheUniverse();
}
```
The following, however, can be expressed as a lambda:
```java
interface CanBeALambda {
    void printHelloWorld();
}
```
```java
interface CanBeALambda {
    void printHelloWorld();
    default int returnAnswerToTheUniverse() {
        return 42;
    }
}
```
To guarantee that a type can be expressed as a lambda, you may annotate it with [@FunctionalInterface](https://docs.oracle.com/javase/8/docs/api/java/lang/FunctionalInterface.html). A "functional interface" is an interface that meets the requirements defined and demonstrated earlier and while the annotation provides a guarantee, it is optional. Some built-in functional interfaces in the JDK are `Runnable`, `Callable`, `Comparable`, `Comparator`, and any [java.util.function](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html) interface.
## Syntax and Usage
Let's assume the following method which uses [Function](https://docs.oracle.com/javase/8/docs/api/java/util/function/Function.html):
```java
String process(Function<Integer, String> function) {
    return function.apply(42);
}
```
This is pretty simple; a type, `Function`, will take in an `Integer` and output some value of type `String`. Before Java 8, this method would have to be called like so:
```java
process(new Function<Integer, String>() {
    @Override
    public String apply(Integer t) {
        return t.equals(42) ? "The Universe" : "Doesn't matter!";
    }
});
```
However, since Java 8 this method can be called like so:
```java
process(t -> {
    return t.equals(42) ? "The Universe" : "Doesn't matter!"
});
```
The `t` is the input parameter, same as the `t` in the previous example. Since the `Function` defined in our example allows for a `String` return, we just simply make sure our statement returns a String. Since in our current example our lambda only contains 1 statement, it can be shortened to this:
```java
process(t -> t.equals(42) ? "The Universe" : "Doesn't matter!");
```
Now, assume we had another method defined somewhere that looked like this:
```java
String processInteger(Integer t) {
    return t.equals(42) ? "The Universe" : "Doesn't matter!";
}
```
We can now call our `process` method like so:
```java
process(this::processInteger);
```
If our `process` method required multiple parameters, we'd add to the `t` like so: `(t, anotherParameter) ->`. If there were no parameters, we'd use `() ->` instead.
## Functional Programming Lite
Lambdas can be seen as a way to easily store functions as variables, almost similarly to function pointers in C. For example, the following this valid:
```java
Runnable runnable = () -> System.out.println("Hello World");
```
`runnable` can now be passed then called anywhere. The variable for the function doesn't *do* anything, it just defines *how* to do something. This idea of storing functions and passing them around is the starting block for [*function*al programming](https://en.wikipedia.org/wiki/Functional_programming) which will be utilized a lot moving forward with Discord4J.