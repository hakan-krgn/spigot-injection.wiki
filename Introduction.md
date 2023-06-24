## Introduction

Welcome to the wiki page of spigot-injection! This wiki serves as a comprehensive guide and documentation for using spigot-injection in your Spigot projects. spigot-injection is a dependency injection library for Spigot plugins using Guice. It provides convenient features for managing commands, configurations, repositories, listeners, schedulers, databases.

## Getting Started

To use spigot-injection in your Spigot project, you need to add it as a dependency and initialize it in your plugin's `onEnable` method.


### Installation

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.hakan-krgn</groupId>
    <artifactId>spigot-injection</artifactId>
    <version>0.0.5</version>
    <scope>compile</scope>
</dependency>
```

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.hakan-krgn:spigot-injection:0.0.5'
}
```

****

### Registration

Initialize the library in your plugin's `onEnable` method.

```java
@Scanner("your.base.package")
public class YourPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        SpigotBootstrap.run(this);
    }
}
```

That's it! Now you can use Spigot-Injection to automatically inject services and components, as well as create commands, schedulers, repositories, and more.