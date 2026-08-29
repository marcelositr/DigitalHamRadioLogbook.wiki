# D-STAR

O aplicativo modela um subconjunto específico de D-STAR.

## Campos do editor

| Campo | Uso |
|---|---|
| Reflector | reflector informado, por exemplo `REF001 C` |
| Module | módulo |
| MYCALL | callsign local do QSO |
| URCALL | destino, frequentemente `CQCQCQ` |
| RPT1 | rota RPT1 |
| RPT2 | rota RPT2 |
| D-STAR notes | observação específica |

## Filtros

O Logbook oferece:

- Reflector;
- Module;
- RPT1.

## Nome interno

O modo de domínio é:

```text
DSTAR
```

## ADIF

A forma canônica exportada é:

```text
MODE=DIGITALVOICE
SUBMODE=DSTAR
```

Na importação, o aplicativo também aceita a forma histórica:

```text
MODE=DSTAR
```

`STATION_CALLSIGN` é usado como campo canônico para MYCALL na exportação.

Campos como reflector, module, URCALL, RPT1, RPT2 e notes utilizam extensões privadas documentadas.

Veja [Compatibilidade ADIF](ADIF-Compatibility).

## Escopo

Não há promessa de suporte a todos os equipamentos, reflectors ou extensões D-STAR existentes.

### Veja também

- [Novo e editar QSO](New-and-Edit-QSO)
- [Busca e filtros](Search-and-Filters)
