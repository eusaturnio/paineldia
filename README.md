# Painel do Dia (KOReader)

Plugin horizontal para Kindle 10: relógio, clima, agenda, receitas, lembrete de rega e ônibus.

## Instalar
Copie a pasta `paineldia.koplugin` do zip para `koreader/plugins/` e reinicie o KOReader.

## Atualização pelo Kindle
O painel lê o `versao.json` deste repositório, baixa o zip, confere o `sha256` e instala,
mantendo o `eventos.json` que já está no Kindle.

Para publicar uma versão nova: suba o zip novo, e no `versao.json` troque `versao`, `zip`,
`sha256` (`sha256sum arquivo.zip`) e `notas`.

**Nunca coloque o `eventos.json` aqui**: ele tem chaves e senhas.
