## Requirements:

* Using Paper API is not mandatory at all, yet it is very recommended. MPM will only work on Paper servers anyway.
* You don't need to use any NMS code. We will take care of that :)


## Installation:

To use MPM API you will have to have it installed into your build tool (Maven, gradle...).

build.gradle.kts (Gradle with Kotlin):
```kotlin
repositories {
 // not yet decided :(
}

dependencies {
  compileOnly("de.infinity-projects:MPM:1.0")
}
```


pom.xml (Maven):
```xml
<dependency>
  <groupId>de.infinity-projects</groupId>
  <artifactId>MPM</artifactId>
  <version>1.0</version>
</dependency>

```
