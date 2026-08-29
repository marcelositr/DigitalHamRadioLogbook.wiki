# Aparência

A identidade visual do Digital Ham Radio Logbook usa **Fluent**.

O usuário não troca entre Fluent, Material, Cupertino ou Cosmic durante a execução.

## Color scheme

Em **Settings → Appearance**, existem três opções.

### System

Padrão.

A aplicação acompanha a preferência claro/escuro reportada pelo desktop.

### Light

Força a aplicação em modo claro, independentemente do sistema.

### Dark

Força a aplicação em modo escuro, independentemente do sistema.

## Aplicação imediata

A troca acontece em runtime, sem precisar reiniciar.

## Persistência

A escolha é salva no `config.toml`.

Instalações/configurações antigas que não possuem essa preferência usam **System**.

## Por que Fluent é fixo

A família de widgets faz parte da identidade do produto. O esquema de cores é uma preferência do usuário.

Isso mantém a interface consistente entre execuções e evita que cada style introduza métricas e comportamentos visuais diferentes.

### Veja também

- [Configurações](Configuration)
- [Visão da interface](Interface-Overview)
