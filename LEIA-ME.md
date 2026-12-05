# Jogo da Memória: guia de publicação

Esta pasta contém o app pronto para ser hospedado. Os passos marcados com (VOCÊ) precisam ser feitos na sua conta.

## Conteúdo da pasta

- index.html: o jogo
- manifest.json: nome, cores e ícones do app instalável
- sw.js: permite jogar offline depois da primeira visita
- privacy.html: política de privacidade (troque [DATA] e [SEU EMAIL DE CONTATO])
- loja.md: textos prontos para a ficha da Google Play
- icons/: ícones e imagem de destaque da loja

## 1. Hospedar o site (VOCÊ)

A Google Play exige um endereço público com HTTPS.

Opção A, GitHub Pages:
1. Crie uma conta em github.com (gratuita).
2. Crie um repositório público, por exemplo jogo-memoria.
3. Envie todos os arquivos desta pasta para o repositório.
4. Em Settings > Pages, escolha "Deploy from a branch" e a branch main.
5. O endereço ficará em https://SEU-USUARIO.github.io/jogo-memoria/

Opção B, Netlify Drop:
1. Crie uma conta gratuita em app.netlify.com.
2. Acesse app.netlify.com/drop e arraste a pasta inteira.

Depois, abra o endereço no celular e confira se o jogo funciona. Anote o endereço, você vai usá-lo nos próximos passos.

## 2. Gerar o pacote Android com o PWABuilder

1. Acesse pwabuilder.com e cole o endereço do site.
2. Clique em "Package for stores" e escolha Android.
3. Preencha o ID do pacote no formato com.seunome.jogomemoria. Esse ID não pode ser alterado depois.
4. Gere o pacote. Baixe o arquivo .aab e o assetlinks.json.
5. Guarde a chave de assinatura (keystore) e as senhas em local seguro. Sem elas, você não consegue publicar atualizações.

## 3. Vincular o site ao app (VOCÊ)

Crie a pasta .well-known dentro do site e coloque nela o arquivo assetlinks.json, para que o app abra sem barra de endereço. O caminho final deve ser https://SEU-SITE/.well-known/assetlinks.json. Se você já hospedou o site, faça este upload e confirme o endereço no navegador antes de enviar à loja.

## 4. Publicar na Google Play Console (VOCÊ)

1. Crie uma conta de desenvolvedor em play.google.com/console. A taxa é única, de US$ 25.
2. Crie um novo app e escolha Jogo, Grátis.
3. Envie o arquivo .aab na seção de versões.
4. Preencha a ficha da loja com os textos de loja.md e envie os arquivos de icons/.
5. Adicione o link da política de privacidade (privacy.html hospedado).
6. Responda o questionário de classificação etária e o formulário de segurança dos dados, conforme loja.md.
7. Tire pelo menos 2 capturas de tela no celular e envie.

Observação: contas pessoais novas costumam precisar de um teste fechado com 12 testadores por 14 dias antes de liberar o app para todos. Confira as regras atuais no próprio console, pois elas mudam com o tempo.

## Antes de enviar

- Troque [DATA] e [SEU EMAIL DE CONTATO] em privacy.html.
- Revise a política de privacidade. O texto é um modelo simples para um jogo sem coleta de dados.
- Teste o app instalado no celular: abra o menu do navegador e escolha "Adicionar à tela inicial".
