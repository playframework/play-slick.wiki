##Using a separated execution context (thread pool)

You may want to use a separated execution context to avoid blocking threads in the default thread pool.

The only things you have to do is to use the SlickController trait with a SlickAction : 

```scala
object Application extends Controller with SlickController { 
  def list(page: Int, orderBy: Int, filter: String) = SlickAction {
    ...
  }
}
```

Then you can configure the slick thread pool in your application.conf file : 

```
play {
  akka {
    actor {
      slick-context = {
        fork-join-executor {
          parallelism-min = 300
          parallelism-max = 300
        }
      }
    }
  }
}
```

You can of course tune the number of threads, depending on your needs.