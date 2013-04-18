# Client to Server
Packet type| Reliable | Info | Data | Team
----|------|----|------|----
CLIENT_JOIN | True| Sent when client tries to join the server. The username is now know for the server.| string - playerName| not determined


# Server to Client
Packet type| Reliable | Info | Data | Team
----|------|----|------|----
SERVER_DISCONNECTED_MEMBER | True| Sent to all clients that a member has disconnected| string - playerName| not determined