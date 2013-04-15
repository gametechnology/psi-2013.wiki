|_. Packet type|_. Reliable |_. Info |_. Data |_. Team responsible |
| CLIENT_JOIN | Yes | Try to join the server. | string - playerName | Wait | Team test|
| CLIENT_SHIP_MOVEMENT | Yes | updates the ships movement | vec3- position| Wait | Team 2|

				
|_. Packet name |_. Reliable |_. Info |_. Data |_. Wait on server or client predict |
| CLIENT_JOIN | Yes | Try to join the server. | string - playerName | Wait |
| CLIENT_QUIT | Yes |  Disconnect from the server  |  | Wait |
| CLIENT_JOIN_TEAM | Yes  | Join a team  | bool - teamId (0 = blue, 1 = red) | Wait |
| CLIENT_LEAVE_TEAM | Yes | Leave a team  | | Wait |
| CLIENT_LEAVE_STATION | Yes | Leave the current station in the ship and go to roaming mode | | Client predict |
| CLIENT_ENTER_STATION | Yes | Want to enter a specific station  | uint8 - StationType (StationType is an enum)  |  Wait |
| CLIENT_MOVE_SHIP | No  | When client is in the helm, send his keystrokes  | bool - forwardTrusters
bool - backwardsTrusters
bool - steerLeft
bool - steerRight
bool - speedUp
bool - speedDown  
bool - rollLeft
bool - rollRight | Client predict |
| CLIENT_FIRE_WEAPON | Yes | When client is in the weapon station, send his keystrokes | Vector2 - mousePosition | Client predict |
| CLIENT_DEFENSE_MODIFIER | Yes | When client is in defense station, send changes on the slider between shields and repair | uint8 - defenseModifier (0 = all power to shields, 255 = all power to repair) | Client predict|
|CLIENT_SHIELD_ADDPOINT | Yes | When client is in defense station, he can add shield points onto stations |	uint8 - StationType (StationType is an enum) | Client predict |
|CLIENT_SHIELD_REMOVEPOINT | Yes | When client is in defense station, he can remove shield points onto stations | uint8 - StationType (StationType is an enum) | Client predict|
|CLIENT_REPAIR_ADDSTATION | Yes | When client is in defense station, he can add stations which are then repaired | uint8 - StationType (StationType is an enum) | Client predict|
|CLIENT_REPAIR_REMOVESTATION | Yes | When client is in defense station, he can remove stations which are then repaired | uint8 - StationType (StationType is an enum) | Client predict|
|CLIENT_ENGINE_CHANGE | Yes |When client is in the engine station, he can add or remove power to stations| uint8 - helmPower
uint8 - weaponPower
uint8 - defensePower
uint8 - navigationPower | Client predict|
|CLIENT_NAVIGATION_USE_HYPERDRIVE | Yes | When client is in navigation station, he can choose a new sector and hyperjump to it |uint8 - sectorId | Wait|