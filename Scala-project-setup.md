### start project
ScalaTest 템플릿 이용
```
sbt new scala/scalatest-example.g8
```
### lint
project/plugins.sbt
```
addSbtPlugin("ch.epfl.scala" % "sbt-scalafix" % "0.9.8")
```
build.sbt 
```
scalafixDependencies in ThisBuild += "org.scalalint" %% "rules" % "0.1.4"
```
### run test
```
cd {project root}
sbt
~test
```
