## Requirements

| Reference # | Requirements | Story Points | RISK | Priority | Completed? |
| --- | --- | --- | --- | --- | --- |
| US 01.01.01 | As a player, I want to add new QR codes to my account. | 1 | Low | High | |
| US 01.02.01 | As a player, I want to see what QR codes I Have added to my account. | 2 | Low | Medium | |
| US 01.03.01 | As a player, I want to remove QR codes from my account. | 1 | Low | Medium | |
| US 01.04.01 | As a player, I want to see my highest and lowest scoring QR codes. | 2 | Low | Low | |
| US 01.05.01 | As a player, I want to see the sum of scores of QR codes that I have scanned. | 1 | Low | Low | |
| US 01.06.01 | As a player, I want to see the total number of QR codes I have scanned. | 1 | Low | Low | |
| US 01.07.01 | As a player, I want to see other's player profiles | 4 | Medium | Medium | |
| US 02.01.01 | As a player, I want to be able to scan QR codes and record a photo of the location or object, and the geolocation of the location or object. | 5 | High | High | |
| US 02.02.01 | As a player, I want to be able to comment on QR codes. | 1 | Low | Low | |
| US 02.03.01 | As a player, I want to be able to browse QR codes that other players have scanned. | 2 | Low | Low | |
| US 02.04.01 | As a player, I want to see that other players have scanned the same QR code. | 2 | Low | Low | |
| US 02.05.01 | As a player, I want QR codes to have a unique human readable name. | 2 | Low | Low | |
| US 02.06.01 | As a player, I want to see a visual representation of a QR code relatively unique to that QR code. | 3 | Medium | Low | |
| US 04.01.01 | As a player, I want a profile with a unique username and my contact information. | 2 | Low | Medium | |
| US 04.02.01 | As a player, I do not want to log into my application using a username and password as my device can identify me. | 4 | Medium | High | |
| US 05.01.01 | As a player, I want to search for other players by username. | 1 | Low | Low | |
| US 05.02.01 | As a player, I want to search for nearby QR codes by using geolocation. | 3 | Medium | Medium | |
| US 06.01.01 | As a player, I want to see a map of geolocations nearby QR codes. | 5 | High | Medium | |
| US 07.01.01 | As a player, I want to see game-wide high scores of all players. | 1 | Low | Low | |
| US 07.02.01 | As a player, I want an estimate of my ranking for the highest scoring unique QR code. | 3 | Medium | Low | |
| US 08.01.01 | As a player, I don't want the actual code recoded. E.g., so I can scan and score my a vaccine passport. | 1 | Low | Medium | |
| US 08.02.01 | As a player, I want to be able to decline recording geolocation for privacy reasons. | 1 | Low | Medium | |
| US 09.01.01 | As an owner, I don't want to score big images online. | 2 | Low | Medium | |


## CRC Evaluation
| Player | |
| --- | --- |
| Responsibilities | Collaborators |
|- Scans and keeps QR Codes <br /> - Has a Profile <br /> - Can access/see the Map | QR Code <br /> Profile <br /> Map |

| Profile | |
| --- | --- |
| Responsibilities | Collaborators |
| - Displays player data | Player |

| Map | |
| --- | --- |
| Responsibilities | Collaborators |
| - Stores and displays geolocations of QR codes <br /> - Displays geolocation of player | Player <br /> QR Code |

| QR Code | |
| --- | --- |
| Responsibilities | Collaborators |
| - Can be scanned and owned by players <br /> - May or may not have an associated geolocation or photo <br /> - Has comments <br /> - Has a score | Player <br /> Map |

| Leaderboard | |
| --- | --- |
| Responsibilities | Collaborators |
| - Displays user rankings | Profile |






