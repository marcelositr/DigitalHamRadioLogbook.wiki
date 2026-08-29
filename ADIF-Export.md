# Exportar ADIF

O aplicativo oferece duas formas principais de exportação.

## Export all QSOs

Exporta o acervo completo.

Use em **Tools → ADIF import and export**.

## Export current results

Exporta **todos** os QSOs que correspondem à busca ou ao filtro atual do Logbook.

Isso atravessa todas as páginas de resultado, não apenas os 100 registros visíveis no momento.

Se o filtro não possui resultados, a operação informa a situação sem criar um arquivo vazio.

## Selecionar destino

Use **Select export** ou informe o caminho manualmente.

O destino não é sobrescrito silenciosamente. Escolha um nome de arquivo novo.

## Publicação segura

A exportação utiliza arquivo temporário no diretório de destino, sincroniza e publica por rename.

Uma falha não deve deixar um arquivo final parcialmente publicado.

## Header

O exporter gera header canônico com:

```text
ADIF_VER=3.1.4
PROGRAMID=Digital Ham Radio Logbook
PROGRAMVERSION=<versão compilada>
```

## Modos específicos

D-STAR é exportado como:

```text
MODE=DIGITALVOICE
SUBMODE=DSTAR
```

YSF/System Fusion como:

```text
MODE=DIGITALVOICE
SUBMODE=C4FM
```

## Backup não é ADIF

ADIF é formato de **intercâmbio**.

Para recuperação integral do aplicativo, prefira um snapshot SQLite.

Veja [Backup e saúde dos dados](Backup-and-Data-Health).

### Veja também

- [Importar ADIF](ADIF-Import)
- [Compatibilidade ADIF](ADIF-Compatibility)
