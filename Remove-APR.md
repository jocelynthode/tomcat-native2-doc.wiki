# Remove APR
In order to remove APR we identified what is used from APR in Tomcat Native for OpenSSL.

Let's explain quickly what is needed in each remaining C file in Tomcat Native : 
* bb.c : Find out what e refers to (UNREFERENCED ?)
* info.c : Possibly remove functions linked to sockaddr as they are not needed anymore and Rewrite constants (APR_UNSPEC, APR_SUCCESS) in Tomcat Native
* jnilib.c : Here Work should focus mostly on replacing apr pool functions
* pool.c : Here we should rewrite the apr pool function so that we don't need APR anymore
* ssl.c : Here we should rewrite the struct CRYPTO_dynlock_value and find out if the functions concerning BIO are useful.
* sslcontext.c : Here APR code used concerns pool and apr_array
* sslutils.c : Functions should be cleared as a lot of them are now useless

## Rewrite memory management
We need to define functions to access a pool of shared memory which would act as the apr pool would
Functions like : apr_pool_destroy

## Rewrite thread safety
We need to create a threads.c in which we would define functions to lock/unlock a mutex
Functions like : apr_thread_mutex_lock

## Rewrite structures
Structure which needs to be rewriten are for example, apr_status_t, apr_mutex_t, apr_size_t, apr_pool_t, apr_array_header_t etc.


# Remove more functions 
* info.c : tcn_load_ainfo_class and fill_ainfo
* sslutils.c : make_socket
* We removed Npn completely as it is deprecated/replaced by ALPN (https://www.imperialviolet.org/2013/03/20/alpn.html)[https://www.imperialviolet.org/2013/03/20/alpn.html] 