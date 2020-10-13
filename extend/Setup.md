This tutorial assumes, that you have already cloned the Hextant repository locally.  
To be able to create a new plugin, you first have to publish the Hextant framework to your local maven repository.
To do this you have to run the following from the directory where you cloned Hextant: ``gradle publishToMavenLocal``
Now, create a new Gradle Project with IntelliJ and enter the following into your `build.gradle`. 
For ``$kotlin_version`` you should use the most recent version of Kotlin. 
````groovy
buildscript {
    repositories {
        mavenCentral()
        jcenter()
    }
}

apply plugin:  'java'
apply plugin: 'kotlin'
apply plugin: 'kotlin-kapt'

repositories {
    mavenCentral()
    mavenLocal()
    jcenter()
    maven {
        url 'https://oss.sonatype.org/content/repositories/snapshots'
    }
}

dependencies {
    compileOnly "com.github.nkb03:hextant-core:$hextant_version"
    testImplementation "com.github.nkb03:hextant-test:$hextant_version"
    kapt "com.github.nkb03:hextant-codegen:$hextant_version"
    compile "org.jetbrains.kotlin:kotlin-stdlib:$kotlin_version"
}

kapt {
    annotationProcessors("hextant.codegen.MainProcessor")
    useBuildCache = true
    correctErrorTypes = true
}

jar {
    from {
        configurations.compile.collect { it.isDirectory() ? it : zipTree(it) }
    }
}

compileKotlin {
    kotlinOptions.jvmTarget = "1.8"
}
compileTestKotlin {
    kotlinOptions.jvmTarget = "1.8"
}
````

To learn about the basic architecture of Hextant go to the [next](Architcture.md) page. 