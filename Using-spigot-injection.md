## Getting Started

To use spigot-injection in your Spigot project, you need to add it as a dependency and initialize it in your plugin's `onEnable` method.

***

### Installation

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.hakan-krgn.spigot-injection</groupId>
        <artifactId>injection-core</artifactId>
        <version>0.0.6.1</version>
        <scope>compile</scope>
    </dependency>

    <dependency>
        <groupId>com.github.hakan-krgn.spigot-injection</groupId>
        <artifactId>injection-command</artifactId>
        <version>0.0.6.1</version>
        <scope>compile</scope>
    </dependency>

    <dependency>
        <groupId>com.github.hakan-krgn.spigot-injection</groupId>
        <artifactId>injection-config</artifactId>
        <version>0.0.6.1</version>
        <scope>compile</scope>
    </dependency>

    <dependency>
        <groupId>com.github.hakan-krgn.spigot-injection</groupId>
        <artifactId>injection-database-hibernate</artifactId>
        <version>0.0.6.1</version>
        <scope>compile</scope>
    </dependency>

    <dependency>
        <groupId>com.github.hakan-krgn.spigot-injection</groupId>
        <artifactId>injection-database-native</artifactId>
        <version>0.0.6.1</version>
        <scope>compile</scope>
    </dependency>

    <dependency>
        <groupId>com.github.hakan-krgn.spigot-injection</groupId>
        <artifactId>injection-listener</artifactId>
        <version>0.0.6.1</version>
        <scope>compile</scope>
    </dependency>

    <dependency>
        <groupId>com.github.hakan-krgn.spigot-injection</groupId>
        <artifactId>injection-scheduler</artifactId>
        <version>0.0.6.1</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.hakan-krgn.spigot-injection:injection-core:0.0.6.1'
    implementation 'com.github.hakan-krgn.spigot-injection:injection-config:0.0.6.1'
    implementation 'com.github.hakan-krgn.spigot-injection:injection-command:0.0.6.1'
    implementation 'com.github.hakan-krgn.spigot-injection:injection-database-native:0.0.6.1'
    implementation 'com.github.hakan-krgn.spigot-injection:injection-database-hibernate:0.0.6.1'
    implementation 'com.github.hakan-krgn.spigot-injection:injection-listener:0.0.6.1'
    implementation 'com.github.hakan-krgn.spigot-injection:injection-scheduler:0.0.6.1'
}
```

***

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

That's it! Now you can use spigot-injection to automatically inject services and components, as well as create commands, schedulers, repositories, and more.