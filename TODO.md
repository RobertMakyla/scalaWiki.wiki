### --------------- FP --------------------------

 - *Functional Programming in Scala* exercises (**now part 4**)
 - semi groups endofunctors, (missing in red book)

### ----------------- to commit in funProgInScala --- START
Monoid
	String, + , ""
	Int   , * , 1
	Int   , + , 0
	X => Monad[X], flatMap(), unit()	

Monad	
	associativity:   m1 op ( m2 op m3)  == (m1 op m2 ) op m3 = 
	
					x => f0(x).flatMap( x => f1(x).flatMap(f2) ) == x => f0(x).flatMap(f1).flatMap(f2)
	
	
	(f0.flatMap(f1)).flatMap(f2).flatMap(f3).flatMap( x => f4(x).flatMap(f5) )
	
	(0+1) + 2 + 3 + (4+5)
	
	Przez to że X => Monad[X], flatMap(), unit() jest monoidą, możemy skorzystać z associativity czyli możemy nestowac jak chcemy flatMapy w for -comprehension, dekomponując kod na osobne funkcje tóre zwracają monadę.. albo wszystko płasko m1.flatMap(f).flatMap(f).flatMap(f) ... jak chcemy
	Bo to że samo składanie funcji można zrownoleglić teoretycznie na 2 wątki to nie ma dużego gaina (składanie funkcji jest trywialne - to komuptacje zajmują dużo czasu i chcemy je zparallelizować) 
	
a.flatMap { i =>
  b(i).flatMap { j =>
    c(i, j).map { k =>
	  d(i, j, k)
	}
  }
}

for { 
  n <- m
  (i, j) <-
    for {
	  i <- a(n)
	  j <- b(i)
	} yield (i, j)
  k <- c(i, j)
} yield d(i, j, k)
### ----------------- to commit in funProgInScala --- END


 - WIRING (DI):
    + PiotrTarsa way (http://forum.4programmers.net/Inzynieria_oprogramowania/276798-wstrzykiwanie_zaleznosci_a_testy_jednostkowe_-_zloty_srodek?p=1292297#id1292297)
    + PiotrTarsa way (extended in testinator)
    + Mc Wire (DI for scala, by Warski: http://di-in-scala.github.io/) - discusses other DI :-)
    + Pattern: "Thin Cake" Pattern (DI by Warski)  http://www.warski.org/blog/2014/02/using-scala-traits-as-modules-or-the-thin-cake-pattern/

 - *ScalaZ* ( \/- http://eed3si9n.com/learning-scalaz/ ) 3 weeks

 - *Scala Design Patterns* - from Safari

### --------- frameworks ----------------------

 - *Akka Actors* ( http://doc.akka.io/) - mailboxes / let it crash pattern
 - *Akka Actors* Visualisation !
 - *Akka Actors* error kernel pattern - in actors: https://petabridge.com/blog/how-actors-recover-from-failure-hierarchy-and-supervision/
 - Akka Streams !!!
 - AWS Amazon - cert web services - (RafG znalazl) https://aws.amazon.com/certification/certified-solutions-architect-associate/  (ksiazka: AWS Certified Solutions Architect Official Study Guide) cloud, load balancing, distributed web services

 - Scala.JS ( Scala-to-js compilator, could cooperate with ReactJS lib like in fb, eg: on Akka HTTP + ActorSystem as server), ..., 
 - ReactJS -nie ma zarządzania stanem, tylko do renderowania widoku z danych (nie ma modelu ani controlera)
 - DIODE (https://github.com/ochrons/diode) unidirectional data flow in Frontend
 - Json Web tokens - alternatywa dla Session/Cookies (po restarcie, user ciagle może działać bo ma tokeny w ktorych jest info do autentykacji)
 - *AngularJS jest mniej funkcyjny od ReackJS bo ma 2way data binding (duzo mutowalnego stanu)
 - Play (whole server on netty)
 - Spark, Hadoop
 - KAFKA
 
- Slick - persistance for Scala
- SBT  - some fast tutorial (http://www.scala-sbt.org/0.13/tutorial/index.html)


- Tematy z ogłoszeń rekrutacyjnych (linkedin/gmail)  
eg: (virtuslab): Great knowledge of Scala
Good knowledge of Akka
Good knowledge of asynchronous programming
Good knowledge of distributed systems/computing
Experience with NoSQL

e.g. : The tech stack we are looking at is Scala, **Akka** (including persistence), **Play**, **Kafka** and **Cassandra** (Clustered), Postgres, DC/OS, Marathon, **Docker**, Gitlab. Spring Framework 4.x, **Apache Tomcat**, Hadoop 2.x, Apache Kafka, Apache **ActiveMQ**, Apache **Camus**, Apache **Spark**, Apache HBase, PostgreSQL 9.x, Apache Hive, Apache Oozie, HP Vertica, Apache Hawq, Tableau, **AngularJS**, Splunk, Hunk, **ScalaJS**.


### ------- KATA ----------------------------

- Kata: https://www.hackerrank.com
- Kata: THE RED BOOK - exercises in playground
- Kata: 99 scala problems !!! (21 done)


### ------------- in case of sleepless nights -------------

- CleanCode (Best Practice for All Programmers)
- CATS: https://www.scala-exercises.org/ 


### To Refresh

 - web sockets
 - ssl / https / certs
 - web services
 - JVM / GC
 - tcp/udp , protocols (sh/scp/ftp/telnet) MAC(WAN vs LAN), WIFI (crypting algorithms ,AES/Txxx, channels etc)
 - queues (dynamic queues, message brokers)
 - memory mgmt (-Xms and -Xmx, http://www.linuxatemyram.com/, Full GC: CPU consuming, heap/stack)
 - restful principles: https://en.wikipedia.org/wiki/Representational_state_transfer  (best way of transfering)
 - DevOps book (general healthy pipeline principles)
 - kolekcje w scali
 - algorytmy (np sortowania?)