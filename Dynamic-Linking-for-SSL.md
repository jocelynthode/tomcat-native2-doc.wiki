# Dynamic Linking for SSL
## Advantages
Linking SSL Dynamically can provide us with many advantages. The biggest is obviously the fact that we could use any SSL Library and not be stuck to OpenSSL. We could very well use LibreSSL for example. An other advantage is that we could switch to a newer version without having to recompile Tomcat-native in a production environment.

## Disadvantages
Dynamic linking also has disadvantages. It can be a security problem. Namely we could imagine loading bad functions that would create a security breach.

# Dynamic Linking in Tomcat Native2
## What has been done
We have taken the structures of Stuart's ssl-experiments. We now link every function in our project dynamically. But it only works for one version of OpenSSL currently.

## What needs to be done
We need to take advantages of dynamic linking. Right now it's only a prototype to test it. This is why we only support one version. Red Hat may possibly do it later based on our prototype.

We need to add all missing symbols to the dynamic structure and test it.

Finally we need to still compile if there are no SSLENgines, but output an error during initialization if we can't find one.

## Possible problems
This could take some times away on our project. Right now we can compile Tomcat Native2. However it still isn't working when integrating Tomcat native2 in Tomcat. We have no idea why and debugging might take a lot of time.