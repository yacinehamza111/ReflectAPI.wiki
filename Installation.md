To add **ReflectAPI** to your plugin, add the following code below:

## Maven implmentation

```xml
<repository>
	<id>jitpack.io</id>
	<url>https://jitpack.io</url>
</repository>
```

```xml
<dependency>
	<groupId>com.github.yacinehamza111</groupId>
	<artifactId>ReflectAPI</artifactId>
	<version>Tag</version>
</dependency>
```

Replace the `Tag` with the current version which is in the jitpack badge.



## Gradle implementation

```gradle
repositories {
	maven { url 'https://jitpack.io' }
}
```


```gradle
dependencies {
	implementation 'com.github.yacinehamza111:ReflectAPI:Tag'
}
```

Replace the `Tag` with the current version which is in the jitpack badge.