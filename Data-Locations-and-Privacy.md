# Dados e privacidade

O Digital Ham Radio Logbook mantém seus dados mutáveis localmente.

## Paths padrão no GNU/Linux

Sem overrides XDG:

```text
Banco:
~/.local/share/digital-ham-log/logbook.sqlite3

Configuração:
~/.config/digital-ham-log/config.toml
```

Com XDG:

```text
$XDG_DATA_HOME/digital-ham-log/logbook.sqlite3
$XDG_CONFIG_HOME/digital-ham-log/config.toml
```

Valores XDG relativos são ignorados pelo aplicativo. Os fallbacks dependem de uma `HOME` absoluta.

## O que fica no banco

O SQLite é a fonte de verdade dos QSOs e metadata armazenada pelo aplicativo.

## O que fica na configuração

O `config.toml` contém preferências locais, como:

- callsign da estação;
- aparência System/Light/Dark;
- templates de consulta externa;
- estado operacional que o aplicativo decidiu persistir.

Rascunhos de QSO não são persistidos.

## Rede

As funções principais são locais:

- CRUD;
- busca;
- filtros;
- ADIF;
- backup;
- health check;
- configuração;
- logging operacional.

Não há:

- conta;
- sincronização em nuvem;
- telemetria;
- analytics;
- crash reporting automático.

## Consultas externas

Callsign e GridSquare só são enviados ao site configurado quando você ativa explicitamente o link correspondente.

Veja [Consultas externas](External-Lookups).

## Logging

Logs operacionais vão para `stderr`.

O projeto evita registrar conteúdo de QSOs e callsigns nesses logs de operação.

## Desinstalação

Os scripts/pacotes de desinstalação preservam deliberadamente o diretório `digital-ham-log`.

Remover manualmente esses dados é uma operação separada e irreversível. Faça backup antes.

### Veja também

- [Backup e saúde dos dados](Backup-and-Data-Health)
- [Recuperação de dados](Data-Recovery)
