##Introduction

The 'play-slick' plugin makes Slick a first-class citizen of Play 2.x.

play-slick code samples are available at https://github.com/playframework/play-slick/tree/master/samples

Also see [[Resources]] for more information.

##DBAction

Use the DBAction in lieu of Action when you need an implicit Session in your controller.
The DBAction is predicated, meaning that it returns an error if the amount of requests are higher than a threshold. This means that your users will get an error when traffic is too high, instead of taking down the whole system. 

Usage:
```scala
def index(name: String) = DBAction { implicit rs =>
  val users  = Query(Users).filter(name === name)
  Ok(views.html.index(users.list))
}
```

Note : rs contains the Play request and the Slick session.
You can access to the Play request via `rs.request` and to the Slick session via `rs.dbSession`.

If you find yourself in need of combining the DBAction, consider using the DB wrapper directly instead.

It is also possible to extend the DefaultDBAction or PredicatedDBAction to customise behaviour. The source code contains more descriptions of how to do this: https://github.com/playframework/play-slick/blob/master/code/src/main/scala/play/api/db/slick/DBAction.scala#L16

##DDL plugin

In order to enable DDL schema generation you must specify the packages or classes you want to have in the `application.conf` file:
`slick.default="models.*"`
It follows the same format as the Ebean plugin: `slick.default="models.*"` means all Tables in the models package should be run on the default database.

It is possible to specify individual objects like: `slick.default="models.Users,models.Settings"`


##DB wrapper

The DB wrapper is just a thin wrapper that uses Slicks Database classes with databases in the Play Application . 

This is an example usage:
  
```scala
import play.api.db.slick.Config.driver.simple._

play.api.db.slick.DB.withSession{ implicit session =>
  Users.insert(User("fredrik","ekholdt"))
}
```

Or transactionally:

```scala
import play.api.db.slick.Config.driver.simple._

play.api.db.slick.DB.withTransaction{ implicit session =>
  val list = Query(Users).filter(name === "fredrik")
  val updatedUsers = update(list)
  Users.insertAll(updatedUsers)
}
```


Using `import play.api.db.slick.Config.driver.simple._` will import the driver defined by the `db.default.driver` key in application.conf, or the one set by the test helpers in test mode (see test section for more information).

Here is a configuration example for the default database : 

```conf
db.default.driver=org.h2.Driver
db.default.url="jdbc:h2:mem:play"
db.default.user=sa
db.default.password=""
```

If you need to use more than one database driver per mode (run or test), please read the [Using multiple drivers](https://github.com/freekh/play-slick/wiki/ScalaSlickDrivers)!
