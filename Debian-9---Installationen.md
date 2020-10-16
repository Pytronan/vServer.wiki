## One-Command Installationen


### apache2 (Webserver)
**apt install apache2**

### htop
**apt install htop**

Um in die grafische Oberfläche zu kommen, muss "htop" eingegeben werden. Heraus kommt man mit F10.

### fail2ban
**apt install fail2ban -y**

### screen
**apt install screen**

### Java 8
**apt-get install default-jre -y && apt-get install default-jdk && apt-get install software-properties-common dirmngr && apt-get install software-properties-common dirmngr && apt update && apt-key adv --keyserver keyserver.ubuntu.com --recv-keys C2518248EEA14886 && apt-get install oracle-java8-installer && java -version**

Die Ausgabe sollte folgender Maßen aussehen:

_java version "1.8.0_131"

Java(TM) SE Runtime Environment (build 1.8.0_131-b11)

Java HotSpot(TM) 64-Bit Server VM (build 25.131-b11, mixed mode)_

Seht ihr diese auch, ist die Installation geglückt und ihr könnt anfangen, Java 8 zu nutzen.