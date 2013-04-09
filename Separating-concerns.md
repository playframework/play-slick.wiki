As your application grows there will be a need to separate business logic from the database.
Below is a pattern that will help you do this.

There will be 2 reasons you would like to use this pattern:
* extract the database specific logic from the business logic
* keeping the code more succinct by avoiding (implicit session: Session) on all methods requiring a session (i.e. database calls)


 ```scala
//utils.scala:
trait ImplicitSession {
  implicit val implicitSession: Session
}
```

```scala
//decks.scala:
private[models] object Decks extends Table[Deck]("deck") { 
  //only columns and *
}

trait Decks { this: ImplicitSession =>
  def getDetails(id: Id) = (for {
    //...
  } yield ( main, side )).first //or list ... the implicit session is from ImplicitSession trait
```

```scala
// in dal.scala
object BusinessObjects {
  def Decks(implicit session: Session) = new ImplicitSession with Decks { override val implicitSession = session }
}
```

```scala
//usage:
import dal.BusinessObjects._

DB.withSession{ implicit session => //or withTransaction if there are multiple operation
  val details = Decks.getDetails(id)
}

```

The pros:
* no runtime errors if there is a missing session compared to using Slicks ThreadLocalSession
* no (implicit session: Session) on all methods
* an arguably clean way of separating the definition of the table in DB and the methods you need to use
* you can specify the session or transaction level and easily combine more calls to the DB in a session or transaction with out having to nest the levels

The cons:
* you have the extra BusinessObjects object
* you have to specify the session or transaction elsewhere
