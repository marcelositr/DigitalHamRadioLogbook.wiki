# DMR

O Digital Ham Radio Logbook possui metadata específica para contatos DMR.

## Campos do editor

Além dos campos comuns de QSO, o grupo **DMR** oferece:

| Campo | Uso |
|---|---|
| Remote DMR ID | ID DMR da estação remota |
| Local DMR ID | ID DMR local |
| Talkgroup | TG utilizado |
| Timeslot | `1` ou `2` |
| Color code | `0` a `15` |
| Network | rede informada |
| Call type | `group` ou `private` |
| Access type | `simplex`, `repeater` ou `hotspot` |
| Repeater callsign | repetidora utilizada |
| Hotspot | identificação do hotspot |
| DMR notes | observação específica |

## Filtros DMR

No Logbook, os filtros DMR incluem:

- DMR ID;
- Talkgroup;
- Network;
- Timeslot;
- Repeater callsign;
- Hotspot.

## ADIF

O aplicativo possui extensões privadas `APP_DHRL_*` para preservar metadata DMR que não cabe de forma estável nos campos comuns usados pelo projeto.

Exemplos incluem:

- `APP_DHRL_REMOTE_DMR_ID`
- `APP_DHRL_LOCAL_DMR_ID`
- `APP_DHRL_TALKGROUP`
- `APP_DHRL_TIMESLOT`
- `APP_DHRL_COLOR_CODE`
- `APP_DHRL_NETWORK`
- `APP_DHRL_CALL_TYPE`
- `APP_DHRL_ACCESS_TYPE`
- `APP_DHRL_REPEATER`
- `APP_DHRL_HOTSPOT`
- `APP_DHRL_DMR_NOTES`

Frequências RX/TX exatas também possuem extensões próprias quando presentes.

Veja [Compatibilidade ADIF](ADIF-Compatibility).

## Limite de escopo

O suporte DMR é o subconjunto modelado pelo aplicativo. Ele não afirma compatibilidade completa com todos os equipamentos, redes ou dialetos de log.

### Veja também

- [Novo e editar QSO](New-and-Edit-QSO)
- [Busca e filtros](Search-and-Filters)
- [ADIF Compatibility](ADIF-Compatibility)
