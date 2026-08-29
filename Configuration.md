# Configurações

A página **Settings** possui três grupos.

## Appearance

Escolhe o esquema de cores:

- System;
- Light;
- Dark.

O style do produto é Fluent.

Veja [Aparência](Appearance).

## Local station

Permite salvar o callsign da estação local.

O callsign é armazenado na configuração local e pode aparecer na navegação do aplicativo.

## External lookup links

Permite configurar os templates de URL para:

- callsign;
- GridSquare.

Os templates precisam manter seus placeholders:

```text
{callsign}
{grid}
```

Veja [Consultas externas](External-Lookups).

## Persistência

As preferências ficam no `config.toml`.

Com path padrão:

```text
~/.config/digital-ham-log/config.toml
```

Configurações antigas que não possuem opções novas continuam válidas quando existem defaults retrocompatíveis.

## Configuração inválida

O aplicativo não deve sobrescrever silenciosamente um TOML inválido.

Preserve o arquivo para diagnóstico. Se necessário, com o programa fechado, mova o arquivo para outro nome e permita que defaults sejam recriados.

Veja [Solução de problemas](Troubleshooting).
