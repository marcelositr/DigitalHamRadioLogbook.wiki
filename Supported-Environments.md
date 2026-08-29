# Ambientes suportados

O projeto separa ambiente testado de intenção de suporte.

## Runtime

| Ambiente | Estado |
|---|---|
| GNU/Linux x86-64 | **Primary** |
| Ubuntu 24.04 em CI | **Tested** |
| Host Debian-family local | **Tested** |
| X11 / i3 em 1050×680 | **Tested** em ciclos anteriores |
| Wayland | **Best effort** |
| Fedora | **Not yet tested** |
| openSUSE | **Not yet tested** |
| Outras arquiteturas Linux | **Not tested** |
| Windows | não suportado pela distribuição atual |
| macOS | não suportado pela distribuição atual |

A reconstrução visual v0.11 exige sua própria validação manual antes de herdar qualquer aprovação visual anterior.

## Interação

| Área | Estado |
|---|---|
| Mouse | Tested |
| Keyboard-first | Tested |
| Clipboard em text fields | Tested |
| Foco e Tab order | Tested |
| Semântica de acessibilidade Slint | Implementada/regredida |
| Múltiplos screen readers | ainda sem cobertura ampla |
| 1050×680 | baseline de QA |
| Janelas menores | best effort |

## Dados

- schema SQLite atual: **7**;
- schemas históricos 0–7: mantidos e testados para migration;
- downgrade automático: não suportado;
- backup nativo: snapshot SQLite;
- restore: procedimento assistido com aplicativo fechado;
- configuração: TOML/XDG;
- uninstall preserva dados.

## Modos

| Modo | Domain/DB/UI | Filtros | ADIF |
|---|---|---|---|
| Generic | suportado | busca geral | suportado |
| DMR | testado | testado | testado |
| FT8 | testado | testado | testado |
| D-STAR | testado | testado | formas canônica/histórica |
| YSF/C4FM | testado | testado | formas canônica/histórica |
| outros | QSO genérico | busca geral | contrato genérico |

## Rede

As funções principais operam offline.

Links externos só abrem após ação explícita.

### Veja também

- [Instalação](Installation)
- [Dados e privacidade](Data-Locations-and-Privacy)
