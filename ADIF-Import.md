# Importar ADIF

A importação ADIF foi desenhada para permitir revisão antes de modificar o banco.

## Selecionar o arquivo

Abra **Tools → ADIF import and export**.

Você pode:

- digitar o caminho;
- usar **Select import**.

## Preview obrigatório

Use **Preview import**.

O preview informa:

- Total;
- New;
- Duplicates;
- Invalid;
- Modes;
- Bands;
- UTC range.

Enquanto o preview está aberto, a mensagem informa explicitamente que **o banco ainda não foi alterado**.

## Registros inválidos

Registros semanticamente inválidos aparecem no preview e não são importados.

Um arquivo ADIF pode ser estruturalmente válido e ainda possuir registros que não passam pelas validações do domínio.

## Duplicados

A regra de identidade é:

```text
callsign normalizado + início UTC + frequência em Hz + modo normalizado
```

São ignorados:

- QSOs já existentes no banco;
- repetições posteriores do mesmo QSO dentro do arquivo.

Não há merge nem sobrescrita de metadata do registro já existente.

## Confirmar

Se houver QSOs novos, use o botão **Import N QSO(s)**.

A importação é transacional.

## Cancelar

**Cancel** ou `Esc` descarta o plano de importação sem alterar o banco.

## Campos desconhecidos

Quando possível dentro do contrato do parser, campos ADIF desconhecidos são preservados com nome, valor, tipo, duplicatas e ordem relativa entre unknown fields.

Veja [Compatibilidade ADIF](ADIF-Compatibility).

## Segurança operacional

Se o arquivo foi alterado após o preview, a aplicação protege o fluxo contra inconsistências e revalida as condições necessárias no momento da gravação.

### Veja também

- [Exportar ADIF](ADIF-Export)
- [Backup e saúde dos dados](Backup-and-Data-Health)
