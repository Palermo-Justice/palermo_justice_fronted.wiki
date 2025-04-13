# High level structure

```
/rooms
  /{roomId}
    /roomId: "ABCDEF"
    /state: "WAITING"
    /hostName: "PlayerName"
    /hostPlayerId: "generatedPlayerId"
    /currentPhase: "LOBBY"
    /settings: {...}
    /createdAt: timestamp
    /players
      /{playerId1}
        /name: "Player1"
        /isAlive: true
        /role: "PAESANO"
        /joinedAt: timestamp
      /{playerId2}
        ...
    /messages
      /{messageId}
        /type: "MESSAGE_TYPE"
        /data: {...}
        /timestamp: timestamp
```