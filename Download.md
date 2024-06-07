## For gradle

```
repositories {
    maven { 
       url 'https://jitpack.io' 
    }
}
             
dependencies {
    compileOnly "com.github.xap3y:SkullCreator:1.0"
}
```

## For maven

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.xap3y</groupId>
    <artifactId>SkullCreator</artifactId>
    <version>1.0</version>
    <scope>compile</scope>
</dependency>
```