# YSF / System Fusion

O suporte a YSF/System Fusion é representado internamente pelo modo **C4FM**.

## Nomes aceitos na interface

A UI reconhece aliases como:

- `YSF`
- `SYSTEM FUSION`

Eles são normalizados para:

```text
C4FM
```

## Campos do editor

| Campo | Uso |
|---|---|
| Room | room YSF/WIRES-X |
| WIRES-X node | identificação do nó |
| Repeater | repetidora |
| Network | rede informada |
| Access type | `simplex`, `repeater` ou `hotspot` |
| TX DG-ID | `0` a `99` |
| RX DG-ID | `0` a `99` |
| YSF notes | observação específica |

## Filtros

O Logbook permite filtrar por:

- Room;
- WIRES-X node;
- DG-ID.

## ADIF

Forma canônica exportada:

```text
MODE=DIGITALVOICE
SUBMODE=C4FM
```

Forma histórica também aceita na importação:

```text
MODE=C4FM
```

DG-IDs são exportados com dois dígitos.

Veja [Compatibilidade ADIF](ADIF-Compatibility).

## Escopo

O suporte cobre o conjunto modelado pelo aplicativo. Não representa compatibilidade integral com todos os nós, rooms, equipamentos ou implementações System Fusion.

### Veja também

- [Novo e editar QSO](New-and-Edit-QSO)
- [Busca e filtros](Search-and-Filters)
