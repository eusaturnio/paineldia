# Painel do Dia (Android)

O mesmo painel do Kindle, deitado, em cores e com toque. Feito para o Moto E13 (Android 8 ou mais novo).

## Instalar
Baixe o `painel-do-dia.apk` no celular, abra o arquivo e permita instalar apps dessa origem.
Depois, em **Ajustes**, toque em **Importar eventos.json** e em **Entrar no site**.

O app fica sempre deitado. Em **Ajustes › Girar a tela 180°** ele vira para o outro lado.

## Música e vídeo tocando
Para o card da música aparecer, em **Ajustes › Música e vídeo tocando** toque em **Liberar acesso**
e ligue o Painel do Dia em **Acesso a notificações**. Se a chave estiver cinza, abra
Configurações › Apps › Painel do Dia, toque nos 3 pontinhos e escolha **Permitir configurações
restritas**. O app só olha o que está tocando; nada sai do celular.

## Atualização pelo celular
O app lê o `android/versao.json` deste repositório uma vez por dia, baixa o APK, confere o
`sha256` e pede para instalar. Para publicar uma versão nova: suba o APK novo (assinado com a
mesma chave) e, no `android/versao.json`, aumente `codigo` e troque `versao`, `sha256`,
`tamanho_kb` e `notas`.

**Nunca coloque o `eventos.json` aqui**: ele tem chaves e senhas. O app não guarda a senha,
só o passe de acesso.
