In your application, add this configuration to the `project/Build.scala` file :

```scala
val appDependencies = Seq(
  //your dependencies
  "com.typesafe" %% "play-slick" % "0.3.2-SNAPSHOT" 
)

 val main = play.Project(appName, appVersion, appDependencies).settings(
  //your settings
    resolvers += "Sonatype SNAPSHOTS" at "https://oss.sonatype.org/content/repositories/snapshots") 
```

Note that only Play 2.1.1 is supported.
  