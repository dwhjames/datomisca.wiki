```scala
      val idToto = DId(Partition.USER)

      val fut = transact(
        addEntity(idToto)(
          person / "name" -> "toto",
          person / "age" -> 30
        )
      ).flatMap{ tx => 
        println("Provisioned data... TX:%s".format(tx))

        println("Resolved Id for toto: temp(%s) real(%s)".format(idToto.toNative, tx.resolve(idToto)))

        tx.resolve(idToto).map { totoId => 
          transact(
            addEntity( DId(Partition.USER) )(
              person / "name" -> "tutu",
              person / "age" -> 54,
              person / "friend" -> totoId
            ),
            addEntity( DId(Partition.USER) )(
              person / "name" -> "tata",
              person / "age" -> 23,
              person / "friend" -> totoId
            )
          ).map{ tx => ...
          }  
```