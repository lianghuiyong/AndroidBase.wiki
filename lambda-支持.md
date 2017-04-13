```gradle

//lambda 支持
apply plugin: 'me.tatarka.retrolambda'
    
buildscript {
    
    ......
    
    dependencies {
    
        ......
        
        //lambda 支持
        classpath 'me.tatarka:gradle-retrolambda:3.5.0'
    }
}
        
android {
    
    ......
    
    //lambda 支持
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

```