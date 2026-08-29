# Primeiros passos

Esta página é a rota curta para sair de uma instalação nova até o primeiro QSO salvo.

## 1. Instale o aplicativo

Consulte [Instalação](Installation) para escolher entre:

- pacote `.deb` para Debian/Ubuntu;
- AppImage;
- pacote user-local `tar.gz`;
- execução a partir do código-fonte.

## 2. Abra Settings

Na primeira execução, vá para **Settings**.

Configure pelo menos:

### Local station

Informe o callsign da estação local e use **Save station**.

O callsign fica no `config.toml` local e aparece na interface quando a navegação está expandida.

### Appearance

Escolha:

- **System**: segue o claro/escuro informado pelo desktop;
- **Light**: força modo claro;
- **Dark**: força modo escuro.

O style do produto é sempre **Fluent**.

Veja [Aparência](Appearance).

## 3. Conheça as quatro áreas

A navegação principal possui:

- **Logbook**: lista, busca, filtros, edição e exclusão;
- **New QSO**: criação de contatos;
- **Tools**: ADIF, health check e backups;
- **Settings**: aparência, estação e consultas externas.

Veja [Visão da interface](Interface-Overview).

## 4. Registre um QSO

Abra **New QSO** e preencha os campos obrigatórios:

- Callsign;
- Date and time UTC;
- Mode;
- Frequency (MHz).

Band pode ser calculada automaticamente quando o override fica vazio.

Dependendo do modo, o editor abre um grupo adicional com metadata específica.

Veja:

- [Novo e editar QSO](New-and-Edit-QSO)
- [DMR](DMR)
- [FT8](FT8)
- [D-STAR](D-STAR)
- [YSF / System Fusion](YSF-System-Fusion)

## 5. Salve

Use **Save QSO** ou `Ctrl+S`.

Durante criação, **Save & New** ou `Ctrl+Enter` salva o contato atual e prepara um formulário limpo para o próximo QSO.

## 6. Proteja o acervo

Depois de começar a usar o logbook, visite **Tools** e crie um backup SQLite.

ADIF é ótimo para intercâmbio, mas o snapshot SQLite é o formato recomendado para recuperação integral.

Veja [Backup e saúde dos dados](Backup-and-Data-Health).

## Próximos passos

- [Busca e filtros](Search-and-Filters)
- [Importar ADIF](ADIF-Import)
- [Exportar ADIF](ADIF-Export)
- [Atalhos de teclado](Keyboard-Shortcuts)
