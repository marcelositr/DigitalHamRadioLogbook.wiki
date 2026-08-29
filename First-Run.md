# Primeira execução

O Digital Ham Radio Logbook foi projetado para começar sem servidor, conta ou assistente obrigatório.

## Inicialização do banco

Na primeira abertura, o aplicativo cria a estrutura local quando o banco não existe.

Ao abrir um banco existente, ele:

1. verifica a versão do schema;
2. recusa schemas mais novos que a aplicação;
3. executa migrations suportadas de forma transacional;
4. verifica objetos esperados;
5. executa checks de integridade SQLite e foreign keys.

## Configure a estação

Abra **Settings → Local station**.

Informe o callsign e use **Save station**.

A configuração é separada do banco de QSOs.

## Escolha a aparência

Em **Settings → Appearance**:

- **System** é o padrão;
- **Light** força modo claro;
- **Dark** força modo escuro.

A mudança é aplicada imediatamente e persiste no `config.toml`.

## Consultas externas são opcionais

Os links de callsign e GridSquare só abrem após ação explícita do usuário. O aplicativo não consulta serviços externos automaticamente.

Você pode manter os defaults ou alterar os templates em Settings.

Veja [Consultas externas](External-Lookups).

## Crie seu primeiro QSO

Abra **New QSO**.

Campos obrigatórios:

- Callsign;
- Date and time UTC;
- Mode;
- Frequency (MHz).

Depois use **Save QSO**.

Se você pretende registrar vários contatos em sequência, use **Save & New**.

## Onde os dados ficam

Em Linux com paths padrão:

```text
~/.local/share/digital-ham-log/logbook.sqlite3
~/.config/digital-ham-log/config.toml
```

Veja [Dados e privacidade](Data-Locations-and-Privacy).

## Recomendação inicial

Depois de validar que o aplicativo abriu e salvou um QSO de teste:

1. vá a **Tools**;
2. execute **Check data health**;
3. crie um backup para um arquivo novo terminado em `.sqlite3`.

Veja [Backup e saúde dos dados](Backup-and-Data-Health).
