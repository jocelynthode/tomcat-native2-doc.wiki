# Tomcat Native2 in Undertow

## Architecture
We plan on having everything set up in Tomcat at first for the Java classes. We would then require certain packages from Tomcat in Tomcat Native like java.org.apache.tomcat.{jni,util} and for logging we need org.apache.juli. Juli might however not make it depending on how logging is done in Undertow.

## Equivalent
* UT: SSL.clearSSLContextOptions -> TCN: SSLContext.clearOptions
* UT: SSL.setSSLVerify -> TCN: SSL.setVerify
* UT: SSL.bufferAddress -> TCN: Buffer.address
* UT: SSL.setCertificate -> TCN: SSLContext.setCertificateRaw (more or less)

## Only in UT
* SSL.clearSSLOptions -> now imported as SSL.clearOptions

## Only in TCN
* SSL.getHandshakeCount
* SSLContext.setVerify

# classes in ssl-experiments and Tomcat
## Similar (in java.org.apache.tomcat.util.net.openssl or java.org.apache.tomcat.jni)
* Authentication **- DONE**
* Cipher **- We went with Tomcat way of putting OpenSSLAltNames. We also didn't change OpenSSlv3 to TLSv1. Some protocols are disabled in ssl-experiments**
* Encryption **- Some ciphers have been removed in ssl-experiments. We keep them all for now.**
* EncryptionLevel **- DONE**
* KeyExchange **- Some key exchanges algos have been removed in ssl-experiments. Keep them all for now**
* MessageDigest **- DONE**
* OpenSSLEngine
* OpenSSLProtocols **- DONE. In Tomcat we use Constants class**
* OpenSSLCipherConfigurationParser **- We kept Tomcat way. ssl-experiments moved cipher around and used system logger**
* OpenSSlSession **- We used the one in Tomcat**
* OpenSSLSessionContext **- We used the one in Tomcat**
* OpenSSLSessionStats **- Kept the full Tomcat file. In ssl-experiments most of function calls were in SSL class. In Tomcat most are in SSLContext**
* OpenSslX509Certificate **- ssl-experiments used OpenSSLContextSPI for the factory where as Tomcat used OpenSSLContext. Which way is the best ?**
* Protocol **- DONE**
* SSL **- already cleaned a bit we have to take some SNI functions**
* SSLHostConfig **- A lot of stuff removed in ssl-experiments. Also Constants seems to have been merged in SSL in ssl-experiments**

## Missing in Tomcat
* CipherSuiteConverter
* OpenSSLServerSessionContext
* ServerALPNCallback
* OpenSSLProvider

## Missing in ssl-experiments
* SSLContext (Maybe == SSLContextSpi)

## Renamed and Modified
* OpenSSLContext == OpenSSLContextSPI


## Action Plan
We try to make Tomcat Native work in Undertow by importing the necessary classes. For the moment we compile and manually install the jar containing the classes we need in Undertow, and we set these jars as a dependency for maven. We imported OpenSSLContextSPI in tomcat (only on the *undercat* branch) and modified it so it uses our classes.

The OpenSSLServer example in Undertow now runs fine, but only when we run it directly:
```
# In undertow/examples/target
java "-Djava.library.path=$TCNATIVE/native/.libs" -cp alpn.jar:undertow-examples.jar io.undertow.examples.openssl.OpenSSLServer
```

This doesn't work when with run it via `io.undertow.examples.Runner` because it has issues loading classes from the tomcat package (although they actually are in the final *jar* file). The `Runner` class is used when starting the examples with the `mvn exec:exec` command.