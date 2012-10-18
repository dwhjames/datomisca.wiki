```scala
q2("""
  [ :find ?e ?n 
    :where  [ ?e :person/name ?n ] 
            [ ?e :person/character :person.character/violent ]
  ]
""").collect {
  case List(e: DLong, n: DString) => 
    val entity = database.entity(e.value)
    println("Q2 entity: "+ e + " name:"+n+ " - e:" + entity.get(":person/character"))
}
```