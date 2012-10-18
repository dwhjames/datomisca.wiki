```scala
"parse query with in & DS" in {
  DatomicParser.parseQuery(""" 
    [ :find ?n ?e
      :in $data ?f
      :where [ $data ?n :ns1.ns2/arg ?e ] [ ?n :ns/arg2 ?f ] 
    ]
  """) must beEqualTo(
    Query(
      Find(Seq(OutVariable(Var("n")), OutVariable(Var("e")))),
      In(Seq(InDataSource(ExternalDS("data")), InVariable(Var("f")))),
      Where(Seq(
        Rule(ExternalDS("data"), Var("n"), Keyword( "arg", "ns1.ns2"), Var("e") ),
        Rule(ImplicitDS, Var("n"), Keyword( "arg2", "ns"), Var("f") )
      ))
    )
  )
}

"serialize full query" in {
  querySerialize(
    Query(
      Find(Seq(OutVariable(Var("n")), OutVariable(Var("e")))),
      In(Seq(InDataSource(ExternalDS("data")), InVariable(Var("f")))),
      Where(Seq(
        Rule(ExternalDS("data"), Var("n"), Keyword( "arg", "ns1.ns2"), Var("e") ),
        Rule(ImplicitDS, Var("n"), Keyword( "arg2", "ns"), Var("f") )
      ))
    )
  ) must beEqualTo(""" 
    [ :find ?n ?e :in $data ?f :where [ $data ?n :ns1.ns2/arg ?e ] [ ?n :ns/arg2 ?f ] ]
  """.trim)
}
```