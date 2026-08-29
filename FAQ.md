# Perguntas frequentes

## Preciso de internet?

Não para as funções principais. CRUD, pesquisa, filtros, SQLite, ADIF, backup, health check e configuração são locais.

Internet só é usada quando você abre explicitamente um link externo de callsign ou grid.

## Onde meus QSOs ficam?

Por padrão:

```text
~/.local/share/digital-ham-log/logbook.sqlite3
```

Veja [Dados e privacidade](Data-Locations-and-Privacy).

## ADIF é meu backup?

ADIF é o formato de intercâmbio.

Para recuperação integral, use o snapshot SQLite criado em Tools.

## O aplicativo sobrescreve backups/exportações?

Não silenciosamente. Destinos existentes são recusados.

## Posso registrar um QSO duplicado?

Sim, manualmente. A aplicação pode avisar sobre possível duplicidade e oferecer **Review** ou **Save anyway**.

## A importação ADIF duplica contatos?

Ela identifica duplicados por callsign normalizado + UTC inicial + frequência + modo e os ignora.

## Quais modos têm campos próprios?

- DMR;
- FT8;
- D-STAR;
- YSF/System Fusion (C4FM).

Outros modos podem ser registrados como QSO genérico.

## Posso trocar o tema?

A família visual é Fluent. Você pode escolher **System, Light ou Dark**.

## Existe Windows/macOS?

Não há distribuição oficialmente suportada atualmente.

## Desinstalar apaga meus QSOs?

Não. Os mecanismos de desinstalação preservam os diretórios de dados/configuração.

## Posso restaurar backup com o programa aberto?

Não é recomendado nem suportado. Feche o aplicativo e siga [Recuperação de dados](Data-Recovery).

## O projeto sincroniza com nuvem?

Não.

## Existem atualizações automáticas?

Não.

## Como registro muitos QSOs rapidamente?

Use **Save & New** ou `Ctrl+Enter` durante criação.

## Como exporto um filtro inteiro?

Use **Export current results**. Ele atravessa todas as páginas do resultado.

### Veja também

- [Primeiros passos](Getting-Started)
- [Solução de problemas](Troubleshooting)
