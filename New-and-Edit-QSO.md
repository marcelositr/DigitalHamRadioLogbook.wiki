# Novo e editar QSO

O editor é usado tanto para criar quanto para atualizar um contato.

## Campos obrigatórios

No grupo **Contact**:

- **Callsign**
- **Date and time UTC**
- **Mode**
- **Frequency (MHz)**

O formato de UTC usado na interface é:

```text
YYYY-MM-DD HH:MM:SS
```

## Campos comuns opcionais

Também existem:

- Band override;
- Grid locator;
- RST sent;
- RST received;
- Name;
- QTH;
- Contact notes.

Quando Band override fica vazio, a aplicação pode usar o band derivado da frequência.

## Metadata por modo

Quando o modo é reconhecido, aparece um grupo específico:

- [DMR](DMR)
- [FT8](FT8)
- [D-STAR](D-STAR)
- [YSF / System Fusion](YSF-System-Fusion)

Outros modos usam somente os campos comuns.

## Salvar

### Save QSO

Valida e persiste o contato.

Atalho:

```text
Ctrl+S
```

### Save & New

Disponível somente durante criação.

A sequência é:

1. validar o formulário;
2. gravar exatamente um QSO;
3. atualizar o Logbook;
4. limpar campos comuns e metadata específica;
5. preparar um novo UTC;
6. manter o editor pronto para o próximo contato.

Atalho:

```text
Ctrl+Enter
```

## Possível duplicidade

Antes de salvar manualmente, a aplicação pode encontrar um contato com a mesma identidade:

```text
callsign normalizado + UTC inicial + frequência em Hz + modo normalizado
```

Isso gera um **aviso**, não um bloqueio.

Opções:

- **Review**: voltar e revisar;
- **Save anyway**: gravar intencionalmente.

Não há merge automático.

## Alterações não salvas

Se você tentar sair do editor com mudanças pendentes, a aplicação pede confirmação.

- **Continue editing** mantém o formulário;
- **Discard changes** descarta as alterações e conclui a navegação.

Rascunhos não são persistidos em disco.

## Cancelar

`Esc` é reservado para cancelar/fechar o fluxo atual.

### Veja também

- [Atalhos de teclado](Keyboard-Shortcuts)
- [Logbook](Logbook)
- [Backup e saúde dos dados](Backup-and-Data-Health)
