# Fetching UUIDs
_**Side notes:**_ Make sure you import [me.jdog.msg.other.api.fetch.UUIDFetcher](https://github.com/Commonly/MSG-latest/blob/master/src/main/java/me/jdog/msg/other/api/fetch/UUIDFetcher.java) Also this uses OfflinePlayer methods.
```java
// New UUIDFetcher object
UUIDFetcher playerName = new UUIDFetcher("playerName");
// Get the UUID
UUID uuidOfName = playerName.getUUID();
// Get the UUID in string format.
String uuidOfNameAsString = playerName.getUUIDAsString();
```