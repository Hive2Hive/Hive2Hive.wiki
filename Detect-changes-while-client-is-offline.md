When a client is offline, either the client can modify the content on his disk or another client can modify a file in the DHT. Modify can mean _add_, _delete_ or _update_.

To detect all these cases, we need three file trees to look at:

1. FileTree at client when logout
2. FileTree at client when login
3. FileTree in the UserProfile in the DHT

Thus we can draw a table:
![Synchronize](https://www.dropbox.com/s/jwudj5u4bhftgze/Synchronize.png)