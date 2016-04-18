> :construction: **NEW PAGE!**

**Apache Maven** (`mvn`) is a build automation tool used primarly for [Java](Java) projects.

## Prerequirements

Installing [Java](Java) with the `JAVA_HOME` variable according to my instructions is a must.  Also, what's Maven without its wingman [Apache Ant](Apache Ant)?

There's probably a few other things, but I can't think of them.

## Installation

Like with Ant, we need to install the binaries, not the sources. We also need to put a file into `/etc/profile.d/`.  You can call it either `maven.sh` or `mvn.sh`.  Unlike the doucmentation, I chose to create two variables instead of one since that also worked out well with Apache Ant.

```
$ cd ~/Software
$ curl -SL http://www-us.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz | tar xvz
$ sudo mv apache-maven-3.3.9 /opt/
$ sudo bash -c 'cat > /etc/profile.d/maven.sh << EOF
> export MAVEN_HOME=/opt/apache-maven-3.3.9
> export PATH=\$MAVEN_HOME/bin:\$PATH
> EOF'
$ mvn --version        # In a new termnal, where if you call $PATH, maven will be there.
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T10:41:47-06:00)
Maven home: /opt/apache-maven-3.3.9
Java version: 1.8.0_73, vendor: Oracle Corporation
Java home: /opt/jdk1.8.0_73/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.1.19-v7+", arch: "arm", family: "unix"
```

## See Also
* [Apache Ant](Apache Ant)
* [Apache Thrift](Apache Thrift)
* [Java](Java)
* [Scala](Scala) for SBT

## Links
* https://maven.apache.org/

