Add your preferred dependency information to the proper build.gradle file.

Marven
```xml
<dependency> 
    <groupId>com.tonyodev.fetch</groupId> 
    <artifactId>fetch</artifactId> 
    <version>1.0.1</version> 
    <type>pom</type> 
</dependency>
```

Gradle
```groovy
compile 'com.tonyodev.fetch:fetch:1.0.1'
```

Ivy
```xml
<dependency org='com.tonyodev.fetch' name='fetch' rev='1.0.1'> 
    <artifact name='fetch' ext='pom' /> 
</dependency>
```