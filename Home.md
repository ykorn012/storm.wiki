1. Reference Site
   - https://stackoverflow.com/questions/38608271/apache-storm-nimbus-error-could-not-find-or-load-main-class
2. Download
   - http://storm.apache.org/releases/1.1.2/Setting-up-a-Storm-cluster.html

3. 설치 
   1) conf/storm.yaml
      storm.zookeeper.servers:
    - "127.0.0.1"
storm.zookeeper.servers:
    - "127.0.0.1"
storm.local.dir: "D:\\SWTools\\storm\\apache-storm-1.2.2\\storm-local"
nimbus.seeds: ["127.0.0.1"]
supervisor.slots.ports:
    - 6700
    - 6701
    - 6702
    - 6703

    2) Use PROGRA~1 instead of Program files in System variables' path.
       JAVA_HOME = C:\Progra~1\Java\jdk1.8.0_152
    3) 환경변수 : CLASSPATH = %JAVA_HOME%\lib
                 STORM_HOME = D:\SWTools\storm\apache-storm-1.2.2
                 ZOOKEEPER_HOME = D:\SWTools\zookeeper\zookeeper-3.4.11
       