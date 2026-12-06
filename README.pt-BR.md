# omp_allow

[English](README.md) | Português (Brasil)

[![open.mp](https://img.shields.io/badge/open.mp-✔-green.svg)](https://www.open.mp/)
[![License](https://img.shields.io/badge/License-MPL--2.0-blue.svg)](LICENSE)

omp_allow é uma include simples de lista de permissão (allowlist) de jogadores para open.mp. Você adiciona os nomes que podem entrar e confere os jogadores quando eles conectam.

## Instalação

1. Baixe o `omp_allow.inc`.
2. Coloque na sua pasta de includes.
3. Inclua o arquivo no seu script:

```pawn
#include <omp_allow>
```

## Uso

### Funções

#### IsPlayerAllowed

```pawn
bool:IsPlayerAllowed(playerid)
```

Retorna `true` se o jogador tiver permissão e `false` caso contrário. Já verifica automaticamente se o jogador está conectado.

#### AllowPlayer

```pawn
AllowPlayer(const szName[])
```

Adiciona um jogador à lista. Retorna `1` se der certo, ou `0` se o nome estiver vazio, já estiver na lista ou se a lista estiver cheia (ela guarda até `MAX_PLAYERS` nomes). A comparação de nomes não diferencia maiúsculas de minúsculas.

#### AllowPlayers

```pawn
AllowPlayers(const names[][], size = sizeof(names))
```

Função auxiliar para adicionar vários nomes de uma vez. Retorna `1` ao terminar.

### Usando a função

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

### Usando um array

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

## Contribuindo

Sugestões e correções são bem-vindas. Abra uma issue ou um pull request.

## Créditos

- Criado por [itsneufox](https://github.com/itsneufox)
- [Dobby](https://github.com/DobbysGamertag) - Pela ideia.
- A comunidade open.mp pelos recursos e pelo suporte.

## Licença

Este projeto está licenciado sob a Mozilla Public License 2.0. Veja [LICENSE](LICENSE).
