The API is available on [Jitpack](https://annoying-api.srnyx.com/jitpack), where you can see all of the available versions.

# Table of contents

- [Gradle](#gradle-)
- [Maven](#maven-)

# Gradle [↑](#table-of-contents)

Gradle is the recommended build tool to use for Annoying API. There are multiple methods to install Annoying API with Gradle:

- [Galaxy](#galaxy-)
- [Kotlin](#kotlin-)
- [Groovy](#groovy-)

## Galaxy [↑](#gradle-)

Galaxy is the most recommended and simplest way to install Annoying API, it uses a custom plugin made by srnyx (currently only supports Kotlin). Please see the [Gradle Galaxy wiki](https://github.com/srnyx/gradle-galaxy/wiki/Scripts#projectsetupannoyingapi) on how to setup Annoying API using Gradle Galaxy.

## Kotlin [↑](#gradle-)

```kts
// Required plugins
plugins {
    java
    id("com.gradleup.shadow") version "8.3.9" // https://github.com/GradleUp/shadow/releases/latest
}
// Repository
repositories {
    maven("https://repo.srnyx.com/releases") // For stable releases (ex: 5.2.0)
    maven("https://repo.srnyx.com/snapshots") // For snapshot releases (ex: 6bfe359)
}
// Annoying API dependency declaration
dependencies {
    implementation("xyz.srnyx", "annoying-api", "VERSION") // https://github.com/srnyx/annoying-api/releases/latest
}
// It's recommended to relocate the API to avoid conflicts
tasks { 
    shadowJar { 
        relocate("xyz.srnyx.annoyingapi", "YOUR.PACKAGE.annoyingapi")
    }
}
```

## Groovy [↑](#gradle-)

```groovy
// Required plugins
plugins {
  id 'java'
  id 'com.gradleup.shadow' version '8.3.9' // https://github.com/GradleUp/shadow/releases/latest
}
// Repository
repositories {
    maven { url = 'https://repo.srnyx.com/releases' } // For stable releases (ex: 5.2.0)
    maven { url = 'https://repo.srnyx.com/snapshots' } // For snapshot releases (ex: 6bfe359)
}
// AnnoyingAPI dependency declaration
dependencies {
    implementation 'xyz.srnyx:annoying-api:VERSION' // https://github.com/srnyx/annoying-api/releases/latest
}
// It's recommended to relocate the API to avoid conflicts
shadowJar {
    relocate 'xyz.srnyx.annoyingapi', 'YOUR.PACKAGE.annoyingapi'
}
```

# Maven [↑](#table-of-contents)

I highly discourage using Maven as the formatting is an abomination (and it's slow), please see the other highly recommended options above instead!

* Repository
  ```xml
   <repositories>
        <!-- For stable releases (ex: 5.2.0) -->
        <repository>
            <id>srnyx-releases</id>
            <url>https://repo.srnyx.com/releases</url>
        </repository>
        <!-- For snapshot releases (ex: 6bfe359) -->
        <repository>
            <id>srnyx-snapshots</id>
            <url>https://repo.srnyx.com/snapshots</url>
        </repository>
    </repositories>
  ```
* Annoying API dependency declaration
  ```xml
    <dependencies>
        <dependency>
            <groupId>xyz.srnyx</groupId>
            <artifactId>annoying-api</artifactId>
            <!-- https://github.com/srnyx/annoying-api/releases/latest -->
            <version>VERSION</version>
        </dependency>
    </dependencies>
  ```
* Shade plugin
  ```xml
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.6.2</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>shade</goal>
            </goals>
          </execution>
        </executions>
        <configuration>
          <!-- Exclude specific resources to avoid conflicts -->
          <filters>
            <filter>
              <artifact>xyz.srnyx:*</artifact>
              <excludes>
                <exclude>META-INF/*.MF</exclude>
                <exclude>plugin.yml</exclude>
              </excludes>
            </filter>
          </filters>
          <!-- It's recommended to relocate the API to avoid conflicts -->
          <relocations>
            <relocation>
                <pattern>xyz.srnyx.annoyingapi</pattern>
                <shadedPattern>YOUR.PACKAGE.annoyingapi</shadedPattern>
            </relocation>
          </relocations>
        </configuration>
      </plugin>
    </plugins>
  </build>
  ```