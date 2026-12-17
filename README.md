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

## clima.json
O card El Niño lê a previsão da quadra chuvosa da FUNCEME deste arquivo, uma vez por dia.
Enquanto não sai, deixe `status` como `aguardando`. Quando a FUNCEME publicar, troque para
`publicado` e escreva em `resumo` (curto, aparece no card) e `texto` (aparece ao tocar).

O bloco `enso` é a reserva do El Niño (v11.7): o painel usa quando não consegue ler o índice
semanal da NOAA. Atualize uma vez por mês, depois do boletim da NOAA (segunda quinta-feira):
`anom` (Niño 3.4 do mês, em °C), `resumo` (curto), `referencia` (mês), `divulgado` e `texto`.
