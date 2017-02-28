### Adding the Dependency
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

### Storage Permissions
If you are saving downloads outside of your application's sandbox, you will need to add the following storage permissions to your application's manifest. For Android SDK version 23(M) and above, you will also need to explicitly request these permissions from the user.
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```