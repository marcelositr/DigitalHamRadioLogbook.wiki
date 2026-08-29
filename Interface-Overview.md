# Visão da interface

A interface v0.11 é desktop-first, construída com widgets nativos do Slint e style **Fluent**.

## Estrutura geral

A janela possui:

- um **MenuBar** real para comandos globais e secundários;
- uma **sidebar** recolhível;
- uma área central de trabalho;
- uma barra de status global.

## Sidebar

A navegação principal contém quatro destinos:

### Logbook

Lista os QSOs, permite buscar, filtrar, editar, excluir e navegar por páginas.

Veja [Logbook](Logbook).

### New QSO

Abre o editor para criar um contato.

Veja [Novo e editar QSO](New-and-Edit-QSO).

### Tools

Agrupa:

- importação/exportação ADIF;
- health check;
- criação de backup;
- verificação de backup.

Veja [Backup e saúde dos dados](Backup-and-Data-Health) e [Importar ADIF](ADIF-Import).

### Settings

Agrupa:

- Appearance;
- Local station;
- External lookup links.

Veja [Configurações](Configuration).

## Comportamento de desktop

A interface prioriza:

- layout natural pelo conteúdo;
- scroll quando necessário;
- foco de teclado visível;
- `Tab`, `Enter`, `Space` e atalhos globais;
- campos e botões nativos do toolkit;
- ausência de painéis decorativos desnecessários.

## Tamanho de referência

O projeto usa `1050×680` como tamanho de QA de referência. A interface não deve exigir fullscreen para alcançar controles essenciais nesse baseline.

## Aparência

Fluent é fixo como identidade do produto. O usuário escolhe apenas o esquema de cores:

- System;
- Light;
- Dark.

Veja [Aparência](Appearance).
