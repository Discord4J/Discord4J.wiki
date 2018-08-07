## Installation

This is to get the core for ease of use. If you'd like to use another module so that you can build your own frontend, you just need to replace `core` with `rest` or `gateway`.
### Gradle
```groovy
repositories {
  maven { url  "https://jitpack.io" }
  maven { url "https://repo.spring.io/milestone" }
}

dependencies {
  implementation "com.discord4j.discord4j:discord4j-core:@VERSION@"
}
```
### Maven
```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
  <repository>
    <id>Pivotal Milestones</id>
    <url>https://repo.spring.io/milestone</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>com.discord4j.discord4j</groupId>
    <artifactId>discord4j-core</artifactId>
    <version>@VERSION@</version>
  </dependency>
</dependencies>
```

### SBT

```sbt
libraryDependencies += "com.discord4j.discord4j" % "discord4j-core" % "@VERSION@"
resolvers += "jitpack.io" at "https://jitpack.io"
resolvers += "repo.spring.io" at "https://repo.spring.io/milestone"
```



