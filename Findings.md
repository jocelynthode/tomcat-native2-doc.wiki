# Draft of our (potentially wrong) findings
## Tomcat Native
* 1.2.0 (28.10.2015) is first release containing direct communication with SSL (OpenSSL BIO)
* From which commit do the development of OpenSSL BIO start ? [ef71627f1eec](https://github.com/apache/tomcat-native/commit/ef71627f1eec4f6df2f50fb7f605a5a765f9a840) ?


## APR JNIs
One of the goal of our project is to trim some JNIs to APR that we don't need in tomcat-native.
According to our understanding, APR JNIs contain APIs for:
1. OpenSSL crypto functions
2. Sockets managed by APR that can be encrypted using OpenSSL
3. Other stuff

Should we only keep 1 ? or 1 and 2 ?