This tutorial assumes, that you have already cloned the Hextant repository locally.  
To be able to create a new plugin, you first have to publish the Hextant framework to your local maven repository.
To do this you have to run the following from the directory where you cloned Hextant: ``gradle publishToMavenLocal``
Now, create a new Gradle Project with IntelliJ and enter the following into your `build.gradle`. 
For ``$kotlin_version`` you should use the most recent version of Kotlin. 
````groovy
buildscript {
    repositories {
        mavenCentral()
		mavenLocal()
        jcenter()
    }
    dependencies {
        classpath 'org.jetbrains.dokka:dokka-gradle-plugin:0.9.17'
        classpath 'com.bmuschko:gradle-nexus-plugin:2.3.1'
    }
}

plugins {
	id 'org.jetbrains.kotlin.jvm' version '1.4.10'
	id 'com.github.nkb03.hextant-plugin' version '0.1-SNAPSHOT'
}

hextant {
	pluginId = 'example'
}

compileKotlin {
	kotlinOptions.jvmTarget = "1.8"
}
compileTestKotlin {
	kotlinOptions.jvmTarget = "1.8"
}
````

To learn about the basic architecture of Hextant go to the [next](Architecture) page. 