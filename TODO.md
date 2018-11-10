### --------------- FP --------------------------

 (1w until 18Nov18)
 - revise & clean scala's wiki: 
 - what's a type class (https://blog.scalac.io/2017/04/19/typeclasses-in-scala.html) ? implicit evidence making  
 - phantom type class** : https://blog.codecentric.de/en/2016/02/phantom-types-scala/

(1w until 25Nov18)
 - *ScalaZ*
 - monad IO

https://underscore.io/books/scala-with-cats/ 

(1w until 2Dec18)
 - what's new in scalaZ 8 ?

 - briefly just to compare with scalaZ :
 - *Cats* (http://eed3si9n.com/learning-scalaz/ and/or https://virtuslab.com/blog/cats-library/ ) 3 weeks

(1w until 9Dec18)
 -  *Scala-Specific Design Patterns* - chapter 10 and 11 from Safari http://techbus.safaribooksonline.com/book/programming/scala/9781785882500/design-pattern-categories/ch01lvl2sec12_html#X2ludGVybmFsX0h0bWxWaWV3P3htbGlkPTk3ODE3ODU4ODI1MDAlMkZjaDAxbHZsMnNlYzEzX2h0bWwmcXVlcnk9

### --------- frameworks ----------------------

(2w until 23Dec18)
 - *Akka Actors* ( http://doc.akka.io/) - mailboxes / let it crash pattern
 - *Akka Actors* Visualisation !
 - *Akka Actors* error kernel pattern - in actors: https://petabridge.com/blog/how-actors-recover-from-failure-hierarchy-and-supervision/

(1w until 30Dec18)
 - Akka Streams !!!

(1w until 6Jan19)
 - ScalaJS ( Scala-to-js compilator, could cooperate with ReactJS lib like in fb, eg: on Akka HTTP + ActorSystem as server), ..., 

(1w until 13Jan19)
 - SBT  - some fast tutorial (http://www.scala-sbt.org/0.13/tutorial/index.html)

 - ReactJS -nie ma zarządzania stanem, tylko do renderowania widoku z danych (nie ma modelu ani controlera)
 - DIODE (https://github.com/ochrons/diode) unidirectional data flow in Frontend
 - Json Web tokens - alternatywa dla Session/Cookies (po restarcie, user ciagle może działać bo ma tokeny w ktorych jest info do autentykacji)
 - oauth / jwc/jwt (authentication for microservices: https://medium.com/@tharanganilupul/microservices-implementation-netflix-stack-ba4f4a57a79f)
 - JS vs. Typescript 
 - *AngularJS jest mniej funkcyjny od ReackJS bo ma 2way data binding (duzo mutowalnego stanu)
 - Play (whole server on netty)
 - KAFKA
 - Cassandra ( NoSQL database; * clustered ); Mongo DB (NoSQL database)
 - Spark (big data - on coursera ?)
 - Data Science (machine learning: https://www.infoworld.com/article/3031690/analytics/why-you-should-use-spark-for-machine-learning.html )
 - Docker (DevOps)
 - apache avro vs jackson (serializers)

- Slick - persistance for Scala
- fs2 (concurrency mgmt in scala), Monix (concurrency mgmt in scala), fibers - concurrency for sclaa in scalaz 8

- http4s, dobbie (https://www.scala-exercises.org/)

- Google stack (Google Cloud Platform - GPC) vs Amazon stack (AWS - amazon web services ?)

- Distruibuted systems: http://book.mixu.net/distsys/ebook.html

- Tematy z ogłoszeń rekrutacyjnych (linkedin/gmail/ nofluffjobs-> scala krakow !!!! )  
eg: (virtuslab): Great knowledge of Scala
Good knowledge of Akka
Good knowledge of asynchronous programming
Good knowledge of distributed systems/computing
Experience with NoSQL

e.g. : The tech stack we are looking at is Scala, **Akka** (including persistence), **Play**, **Kafka** and **Cassandra** (Clustered), Postgres, DC/OS, Marathon, **Docker**, Gitlab. Spring Framework 4.x, **Apache Tomcat**, Hadoop 2.x, Apache Kafka, Apache **ActiveMQ**, Apache **Camus**, Apache **Spark**, Apache HBase, PostgreSQL 9.x, Apache Hive, Apache Oozie, HP Vertica, Apache Hawq, Tableau, **AngularJS**, Splunk, Hunk, **ScalaJS**.


- monitoring: grafana (+influx DB) / kibana (online logging)

### ------- KATA ----------------------------
- Codility - used for recruitment processes
- Kata: https://www.hackerrank.com
- Kata: THE RED BOOK - exercises in playground
- Kata: 99 scala problems !!! (21 done)


### ------------- in case of sleepless nights -------------
- fajne artykuły (nawigacja w prawo i lewo) https://softwaremill.com/waste-no-time-in-queue/
- CleanCode / Clean Coder (Best Practice for All Programmers)


### To Refresh
 - java 8 / 9 / ... ?
 - web sockets
 - ssl / https / certs / keytool / keystore
 - web services
 - JVM / GC (różne GC - GC1 ... https://www.optaplanner.org/blog/2015/07/31/WhatIsTheFastestGarbageCollectorInJava8.html )
 - tcp/udp , protocols (sh/scp/ftp/telnet) MAC(WAN vs LAN), WIFI (crypting algorithms ,AES/Txxx, channels etc)
 - queues (dynamic queues, message brokers, JMS ActiveMQ)
 - memory mgmt (-Xms and -Xmx, http://www.linuxatemyram.com/, Full GC: CPU consuming, heap/stack)
 - -Xms3g -Xmx3g -Xss4m -XX:MaxPermSize=256m -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/opt/OTC/JAWP/dump -verbose:gc -XX:+PrintGCTimeStamps -XX:+PrintGCDateStamps -XX:+PrintGCDetails -Xloggc:logs/jawp-gc-2017-08-23-21-11.log

 - restful principles: https://en.wikipedia.org/wiki/Representational_state_transfer  (best way of transfering)
 - DevOps book (general healthy pipeline principles)
 - kolekcje w scali
 - algorytmy (np sortowania?)

### GangOfFour patterns :

+ Iterator ( next():A , hasNext():Boolean - without exposing elements to outside world)
+ Strategy (implementation chosen at runtime eg parse(fName:String) for *.txt use TextParser, for *.xml XmlParser )
+ Observer (Observer.update() , notify() )

### DONE

 - Scala for the Impatients
 - Programming in Scala (By Odersky)
 - Functional Programming in Scala 

 - WIRING (DI):
    + PiotrTarsa way (http://forum.4programmers.net/Inzynieria_oprogramowania/276798-wstrzykiwanie_zaleznosci_a_testy_jednostkowe_-_zloty_srodek?p=1292297#id1292297)
    + Mc Wire (DI for scala, by Warski: http://di-in-scala.github.io/) - discusses other DI :-)
    + Pattern: "Thin Cake" Pattern (DI by Warski)  http://www.warski.org/blog/2014/02/using-scala-traits-as-modules-or-the-thin-cake-pattern/

### OTC Clearing

Giełda - regulowana z każdej strony, zapewnia liquidity (zawsze będzie można kupić/sprzedać akcje), zabezpieczenie klientów przed niemożnością kupna / sprzedaży

OTC (over the counter) - nie jest tak regulowana - nie ma takiego wspólnego miejsca jak giełda - trzeba się dogadywać osobno z CCP  żeby zrobić swapa np CDS (creditd default swap) albo IRS (interest rate swap).. a Swap to jest zamiana/zabezpieczenie ryzykownej tranzakcji na inną - droższą ale bardziej bezpieczną..

client ________ Seller     (robią CDS, np client dał jakiś kredyt komuś i chce się zabezpieczyc ze jak nie dostanie jakiejś raty od spłacającego to Seller mu odpali jakas rekompensate.. .za takie zabezpieczenie client bedzie płacił Sellerowi co miesiąc jakąś składkę - to jest CDS)

ale co jeśli Seller w razie potrzeby nie wypłaci clientowi tej rekompensary (tutaj kolejne ryzyko) - wiec trzeba zClearować tego swapa (przez LCH - London Clearing house)

client________(LCH)________ Seller     

Clearing House bierze na siebie ryzyko swapów ale nie kazdy moze u niego clearowac- client musi to zrobic przez brokera (w jego warstwie jest JAWP)

client______HsbcBroker(JAWP)_______(LCH)______Seller

Każde clearowanie swapa w LCH kosztuje (swapom jest naliczany Initial Margin), wiec HSBCBoker musi wiedzieć ile może naliczyć IM swapowi żeby go automatycznie sclearować w LCH. Dlatego Hsbc Broker (JAWP) posiada portfel klienta: Limit, Utilisation i sposób kalkulacji IM dla Swapów. Jak wpływaja kolejne Swapy to HsbcBroker może zdecydować czy automatycznie puścić swapa do clearowania (gdy Utilisation + bierzący IM nie przekroczy Limitów)

W kazdym Clearing House są inne software'y do liczenia IM (LCH - Smart, Eurex - Prisma) i robią to na podstawie danych/raportów.

Każdy swap (produkt finansowy) jest traktowany inaczej. Dodatkowo są operacje nettingu (mergowanie swapów - usuwanie starych i wrzucanie efektu merga)..

### notes
HM -700  31.01.2018
HM -1,5k 02.03.2018
HM   0   18.03.2018
HM -1,5k 07.05.2018
HM -700  24.09.2018