## Getting Started

### Setting up OpenSRP Native form in a Android Project.

### Downloading from Sonatype
 
To download the package from [Sonatype](https://oss.sonatype.org/content/groups/public/org/smartregister/opensrp-client-native-form/) simply do the following

**STEP 1**

Add the sonatype maven repository to your `build.gradle` files
```groovy
repositories {
    maven { url 'https://oss.sonatype.org/content/repositories/snapshots/' }
}
```

**STEP 2**

Add the latest version of OpenSRP Native form on the dependency section of your `build.gradle` file. Pick the latest version from the sonatype list. 
```groovy 

dependencies {
    //....
    implementation "org.smartregister:opensrp-client-native-form::$nativeFormVersion"
    //....

}
```