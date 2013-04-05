##Installation 

In your application, add this configuration to the `project/Build.scala` file :

```scala
val appDependencies = Seq(
  //your dependencies
  "com.typesafe" % "play-slick_2.10" % "0.3.1" 
)

 val main = play.Project(appName, appVersion, appDependencies).settings(
  //your settings
  resolvers += Resolver.url("github repo for play-slick", url("http://loicdescotte.github.com/releases/"))(Resolver.ivyStylePatterns)
) 
```
  
### How to always use the master

Alternatively, you can use the master snapshots instead of a fixed release. In the `project/Build.scala` file, add :

```scala
.dependsOn(RootProject( uri("git://github.com/freekh/play-slick.git") ))
```

to your `play.Project`

Example :

```scala
val main = play.Project(appName, appVersion, appDependencies).settings(
  //your settings      
 ).dependsOn(RootProject( uri("git://github.com/freekh/play-slick.git") ))
```