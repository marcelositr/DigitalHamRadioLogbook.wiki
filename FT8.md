# FT8

O modo FT8 possui metadata própria para o contexto de sinal e software.

## Campos do editor

| Campo | Uso |
|---|---|
| SNR sent (dB) | relatório enviado |
| SNR received (dB) | relatório recebido |
| Power (W) | potência |
| Audio frequency (Hz) | frequência de áudio |
| Source software | software de origem, quando informado |
| Protocol | protocolo informado |
| Final message | mensagem final, por exemplo `RR73` |

## Filtros FT8

O Logbook permite filtrar por:

- Callsign;
- Grid;
- Band;
- Min SNR;
- Max SNR;
- Start UTC;
- End UTC.

## ADIF

O projeto usa campos padrão quando apropriado, como:

- `SNR` para SNR recebido;
- `TX_PWR` para potência.

Também publica campos `APP_DHRL_*` para metadata adicional, incluindo SNR enviado, frequência de áudio, software, protocolo e mensagem final.

Veja [Compatibilidade ADIF](ADIF-Compatibility).

## Período UTC

Quando um filtro utiliza início/fim UTC, o início não pode ser posterior ao fim.

Formato:

```text
YYYY-MM-DD HH:MM:SS
```

### Veja também

- [Novo e editar QSO](New-and-Edit-QSO)
- [Busca e filtros](Search-and-Filters)
- [Importar ADIF](ADIF-Import)
