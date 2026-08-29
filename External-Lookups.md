# Consultas externas

O Logbook pode abrir consultas de callsign e GridSquare no navegador padrão.

Essas consultas são **opcionais** e acontecem somente após ação explícita.

## Callsign

Template padrão:

```text
https://www.qrz.com/db/{callsign}
```

O template configurado precisa:

- usar `http://` ou `https://`;
- conter `{callsign}`.

## GridSquare

Template padrão:

```text
https://www.levinecentral.com/ham/grid_square.php?Grid={grid}
```

O template precisa:

- usar `http://` ou `https://`;
- conter `{grid}`.

## Privacidade

Nenhuma consulta é enviada automaticamente.

Somente o callsign ou grid selecionado é incorporado ao URL quando você ativa o link.

## Restaurar defaults

Em **Settings → External lookup links**, use **Restore defaults** para recuperar os templates padrão e depois salve.

## Se o link não abrir

Verifique:

- se o template contém o placeholder correto;
- se começa com `http://` ou `https://`;
- se existe navegador padrão configurado no desktop;
- se o ambiente permite abrir URLs externamente.

Veja [Solução de problemas](Troubleshooting).
