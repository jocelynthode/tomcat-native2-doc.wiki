# Tomcat Native2 in Undertow

## Equivalent
* UT: SSL.clearSSLContextOptions -> TCN: SSLContext.clearOptions
* UT: SSL.setSSLVerify -> TCN: SSL.setVerify
* UT: SSL.bufferAddress -> TCN: Buffer.address

## Only in UT
* SSL.clearSSLOptions -> now imported as SSL.clearOptions

## Only in TCN
* SSL.getHandshakeCount
* SSLContext.setVerify