# Project goals in details (draft)
## Tomcat Native

**Is the following completely irrelevant ?**
* 1.2.0 (28.10.2015) is first release containing direct communication with SSL (OpenSSL BIO)
* From which commit do the development of OpenSSL BIO start ? [ef71627f1eec](https://github.com/apache/tomcat-native/commit/ef71627f1eec4f6df2f50fb7f605a5a765f9a840) ?


## APR JNIs
### Cleaning up
One of the goal of our project is to trim some JNIs to APR that we don't need in tomcat-native.
According to our understanding, APR JNIs contain APIs for:

1. OpenSSL crypto functions
2. Sockets managed by APR encrypted internally using OpenSSL
3. Other stuff

Should we only keep 1 ? or 1 and 2 ?

### OpenSSL without the APR
We can read this in the [Tomcat 9 Documentation](https://tomcat.apache.org/tomcat-9.0-doc/ssl-howto.html#Edit_the_Tomcat_Configuration_File):
> The OpenSSL JSSE implementation can also be configured explicitly if needed. If the APR library is installed (as for using the APR connector), using the sslImplementationName attribute allows enabling it.

From this we infer that the APR is always needed to use OpenSSL, even when we only use OpenSSL APIs (and not APR sockets).
However, when correcting the initial presentation, Remy Maucherat told us the following by mail:
> one goal is the "Ability to use Tomcat with OpenSSL without loading APR".

Does this mean that we should refactor some code of tomcat-native to use OpenSSL through our own JNIs instead of the one provided by APR ? So in the end, we should be able to use (in tomcat) either:
* the APR connector, where the APR uses its own interfaces to OpenSSL internally
* the Nio/Nio2 connector with tomcat's OpenSSL JSSE implementation, which would use JNIs to OpenSSL offered by tomcat-native (with no dependency to the APR)

?
### Tomcat-native for Undertow
In short, the goal is to use OpenSSL instead of the native JSSE implementation in Undertow.
To achieve this goal, we want to refactor tomcat-native to make it compatible both with Undertow and Tomcat.
* Since Tomcat and Tomcat-native can both use JSSE for SSL, does this mean that we want to reuse Tomcat's JSSE implementation for OpenSSL (`org.apache.tomcat.util.net.jsse.JSSEImplementation`) ? (_TODO: compare ssl-experiments with this to see if we understand correcty_)
* Assuming we have to keep the parts of Tomcat-native needed to use the APR connector in tomcat, this doesn't mean we have to implement another APR connector for Undertow right ? In Undertow, we only want to use OpenSSL through JSSE ?