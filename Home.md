Welcome to the FeatherLib wiki!

## Adding to your project:
Add the following to your `build.gradle`:
```gradle
repositories {
    //...
    maven {
	url "https://www.cursemaven.com"
	content { includeGroup "curse.maven" }
    }
}

dependencies {
    //...
    include modImplementation("curse.maven:simplylib-525225:3764396")
}
```

## Documentation:
Please see the [wiki](https://github.com/SimplyCmd/FeatherLib/wiki) for information on how to use this library.