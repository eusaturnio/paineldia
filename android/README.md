# Painel do Dia (Android)

O mesmo painel do Kindle, em pé, em cores e com toque. Feito para o Moto E13 (Android 8 ou mais novo).

## Instalar
Baixe o `painel-do-dia.apk` no celular, abra o arquivo e permita instalar apps dessa origem.
Depois, em **Ajustes**, toque em **Importar eventos.json** e em **Entrar no site**.

## Atualização pelo celular
O app lê o `android/versao.json` deste repositório uma vez por dia, baixa o APK, confere o
`sha256` e pede para instalar. Para publicar uma versão nova: suba o APK novo (assinado com a
mesma chave) e, no `android/versao.json`, aumente `codigo` e troque `versao`, `sha256`,
`tamanho_kb` e `notas`.

**Nunca coloque o `eventos.json` aqui**: ele tem chaves e senhas. O app não guarda a senha,
só o passe de acesso.
