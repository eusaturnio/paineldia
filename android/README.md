# Painel do Dia (Android)

O mesmo painel do Kindle, deitado e com toque: o mesmo desenho em preto e branco, com as mesmas
letras, cards e posições. A tela tem 800 pontos de largura como a do Kindle; o que não cabe na
altura do celular rola para cima. Feito para o Moto E13 (Android 8 ou mais novo).

## Instalar
Baixe o `painel-do-dia.apk` no celular, abra o arquivo e permita instalar apps dessa origem.
Depois, em **Ajustes**, toque em **Importar eventos.json** e em **Entrar no site**.

O app fica sempre deitado. Em **Ajustes › Girar a tela 180°** ele vira para o outro lado.

## Música e vídeo tocando
Para o card da música aparecer, em **Ajustes › Música e vídeo tocando** toque em **Liberar acesso**
e ligue o Painel do Dia em **Acesso a notificações**. Se a chave estiver cinza, abra
Configurações › Apps › Painel do Dia, toque nos 3 pontinhos e escolha **Permitir configurações
restritas**. O app só olha o que está tocando; nada sai do celular.

## Modo Em espera
Toque na **lua** da barra de cima, ou ligue o carregador com o app aberto. Deslize para os
lados para trocar entre relógio, clima e agenda, e música (com voltar, tocar/pausar e avançar).
Das 22h às 6h a tela fica bem fraca. Para abrir sozinho com o celular travado e carregando, vá em
**Ajustes › Proteção de tela do Android** e escolha o Painel do Dia (nem todo celular tem essa opção).
Os botões da música usam o mesmo acesso do card da música.

## Atualização pelo celular
O app lê o `android/versao.json` deste repositório uma vez por dia, baixa o APK, confere o
`sha256` e pede para instalar. Para publicar uma versão nova: suba o APK novo (assinado com a
mesma chave) e, no `android/versao.json`, aumente `codigo` e troque `versao`, `sha256`,
`tamanho_kb` e `notas`.

**Nunca coloque o `eventos.json` aqui**: ele tem chaves e senhas. O app não guarda a senha,
só o passe de acesso.
