Here we list the different files we were able to remove from Tomcat and still have Tomcat + tc-native working

# Files Removed
* java/org/apache/coyote/ajp/AjpAprProtocol.java
* java/org/apache/coyote/http11/Http11AprProtocol.java
* java/org/apache/tomcat/jni/Address.java
* java/org/apache/tomcat/jni/Directory.java
* java/org/apache/tomcat/jni/File.java
* java/org/apache/tomcat/jni/Global.java
* java/org/apache/tomcat/jni/Local.java
* java/org/apache/tomcat/jni/Lock.java
* java/org/apache/tomcat/jni/Mmap.java
* java/org/apache/tomcat/jni/Multicast.java
* java/org/apache/tomcat/jni/OS.java
* java/org/apache/tomcat/jni/Shm.java
* java/org/apache/tomcat/jni/SSLSocket.java
* java/org/apache/tomcat/jni/Socket.java
* java/org/apache/tomcat/jni/Status.java
* java/org/apache/tomcat/jni/Stdlib.java
* java/org/apache/tomcat/jni/Thread.java
* java/org/apache/tomcat/jni/Time.java
* java/org/apache/tomcat/jni/User.java
* java/org/apache/tomcat/util/net/AprEndpoint.java
* java/org/apache/tomcat/util/net/AprSSLSupport.java
* test/org/apache/tomcat/util/net/TestXxxEndpoint.java  

# Files we can't remove (yet?)

* java/org/apache/tomcat/jni/Sockaddr.java
* java/org/apache/tomcat/jni/FileInfo.java
