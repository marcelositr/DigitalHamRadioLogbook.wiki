# Guia do desenvolvedor

O projeto é um aplicativo desktop local, síncrono e deliberadamente simples na infraestrutura.

## Stack

- Rust 2021;
- Slint;
- rusqlite com SQLite bundled;
- serde/toml para configuração;
- chrono;
- rfd para seleção gráfica de arquivos;
- webbrowser/urlencoding para consultas externas.

## Camadas

```text
ui/             interface Slint
src/app/        handlers/serviços de apresentação
src/domain/     entidades e validações
src/database/   SQLite, migrations, queries, ADIF, backup e health
src/main.rs     composition root
```

A UI não executa SQL e a camada de banco não depende de Slint.

## Princípios

- SQLite é a fonte de verdade;
- migrations publicadas não são reescritas;
- operações que exigem atomicidade permanecem transacionais;
- campos de modo específicos ficam explícitos;
- abstração só é adicionada quando remove duplicação real sem esconder contratos;
- ADIF preserva unknown fields dentro do contrato;
- UI v0.11 prefere widgets nativos antes de componentes customizados.

## Começar a desenvolver

Veja [Build e ambiente](Build-and-Development).

## Entender o sistema

Leia:

1. [Arquitetura](Architecture)
2. [Arquitetura da UI](UI-Architecture)
3. [Compatibilidade ADIF](ADIF-Compatibility)

## Adicionar modo digital

Siga [Adicionar modo digital](Adding-a-Digital-Mode).

## Antes de enviar mudança

Execute os gates:

```sh
cargo fmt --check
cargo check --locked
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked
cargo build --locked
```

Mudanças de release têm gates adicionais. Veja [Processo de release](Release-Process).
