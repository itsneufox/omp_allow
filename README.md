# omp_allow

English | [Português (Brasil)](README.pt-BR.md)

[![open.mp](https://img.shields.io/badge/open.mp-✔-green.svg)](https://www.open.mp/)
[![License](https://img.shields.io/badge/License-MPL--2.0-blue.svg)](LICENSE)

omp_allow is a simple player allowlist include for open.mp. Add the names you want to let in, then check players when they connect.

## Installation

1. Download `omp_allow.inc`.
2. Place it in your includes folder.
3. Include the file in your script:

```pawn
#include <omp_allow>
```

## Usage

### Functions

#### IsPlayerAllowed

```pawn
bool:IsPlayerAllowed(playerid)
```

Returns `true` if the player is allowed, `false` otherwise. Automatically checks if the player is connected.

#### AllowPlayer

```pawn
AllowPlayer(const szName[])
```

Adds a single player to the allowlist. Returns `1` on success, or `0` if the name is empty, already on the list, or the list is full (it holds up to `MAX_PLAYERS` names). Names are compared case-insensitively.

#### AllowPlayers

```pawn
AllowPlayers(const names[][], size = sizeof(names))
```

Helper function to add multiple player names at once. Returns `1` when done.

### Using the function

```pawn
public OnGameModeInit()
{
    AllowPlayer("Happy_Macaco");
    AllowPlayer("Angry_Macaco");

    return true;
}

public OnPlayerConnect(playerid)
{
    if (!IsPlayerAllowed(playerid))
    {
        Kick(playerid);
        return false;
    }

    // rest of the code

    return true;
}
```

### Using an array

```pawn
public OnGameModeInit()
{
    // Array of allowed players
    new const ALLOWED_PLAYERS[][] = {
        "Happy_Macaco",
        "Angry_Macaco",
        "Sad_Macaco",
        "Excited_Macaco",
        "Relaxed_Macaco",
        "Bored_Macaco"
    };
    
    // Add all players to the allowlist
    AllowPlayers(ALLOWED_PLAYERS);

    return true;
}

public OnPlayerConnect(playerid)
{
    if (!IsPlayerAllowed(playerid))
    {
        Kick(playerid);
        return false;
    }

    // rest of the code

    return true;
}
```

## Contributing

Suggestions and fixes are welcome. Open an issue or a pull request.

## Credits

- Created by [itsneufox](https://github.com/itsneufox)
- [Dobby](https://github.com/DobbysGamertag) - For providing the idea.
- The open.mp community for their resources and support.

## License

This project is licensed under the Mozilla Public License 2.0. See [LICENSE](LICENSE).
