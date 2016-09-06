# Protocol

## States
1. Authentication
2. Actions
  1. Request Available Paths
  1. Upload File
  2. Download File

### 1. Authentication
```java
CLIENT -> SERVER  
   PacketTokenTransmit  
SERVER -> CLIENT  
   PacketAuthenticationStatus
```
If the `AuthenticationState` is `INVALID_TOKEN`, the connection will instantly be dropped by the server.

### 2. Actions
For all of these to work, you must be authenticated.

**1. Request Available Paths**
```java
CLIENT -> SERVER
  PacketRequestAvailablePaths
SERVER -> CLIENT
  PacketListAvailablePaths
```

**2. Upload file**
```java
CLIENT -> SERVER
  PacketPostFile
SERVER -> CLIENT
  PacketPermissionDenied | PacketOperationSuccessful
CLIENT -> SERVER
  PacketTransmitFile
SERVER -> CLIENT
  PacketWriteException   | PacketOperationSuccessful
```

**3. Download file**
```java
CLIENT -> SERVER
  PacketRequestFile
SERVER -> CLIENT
  PacketPermissionDenied | PacketReadException | PacketTransmitFile
```