# Project goals in details (draft)
## Tomcat Native

**Is the following completely irrelevant ?**
* 1.2.0 (28.10.2015) is first release containing direct communication with SSL (OpenSSL BIO)
* From which commit do the development of OpenSSL BIO start ? [ef71627f1eec](https://github.com/apache/tomcat-native/commit/ef71627f1eec4f6df2f50fb7f605a5a765f9a840) ?


## Dispense with the APR in Tomcat-native
According to our understanding, APR JNIs contain APIs for:

1. OpenSSL crypto functions
2. Sockets managed by APR encrypted internally using OpenSSL
3. Other stuff

Our goal is to write our own JNIs for OpenSSL crypto functions and remove everything related to the APR in tomcat-native.

This will result in a new, non-backward compatible version of tomcat-native (tomcat-native2 ?), providing OpenSSL bindings for tomcat's OpenSSL JSSE implementation.

Tomcat-native includes OpenSSL support since 1.2.x, and we should only look at version 1.2.4+. We plan to start from version 1.2.5 for now.

Note that tc-native depends on APR, but not APR-Util. It doesn't use the crypto functions provided by APR-Util, but uses its own bindings for OpenSSL. However some APR features are used in these bindings.

The resulting tc-native must be compatible with Linux, OSX Windows, HPUX and Solaris. However, we can get help from Jean-Frederic Clere for supporting the last 2 platforms.

## Tomcat-native for Undertow
In short, the goal is to use OpenSSL instead of the native JSSE implementation in Undertow.
To achieve this goal, we want to refactor tomcat-native to make it compatible both with Undertow and Tomcat.
* Since Tomcat and Undertow can both use JSSE for SSL, we should take a look at Tomcat's JSSE implementation for OpenSSL (`org.apache.tomcat.util.net.jsse.JSSEImplementation`) and compare it with Undertow's ssl-experiments.

* Note that the code in ssl-experiments is based on tc-native, but some functions are renamed and there are some new ones. For example: 
in SSLExperiments in ssl.c `makeSSLContext` corresponds to `make` in tomcat-native in sslcontext.c 
or, `UT_OPENSSL(jint, initialize) (JNIEnv *e, jobject o, jstring openSSLPath)` is a new one in ssl.c of SSLExperiments