# Agendamento para salão de beleza (com banco de dados na nuvem)

Um único arquivo (`index.html`) com: agendamento online para as clientes, painel do salão, clientes, fichas, retornos, recibos e extrato em PDF. Login e banco de dados no **Firebase** (grátis para um salão), publicação no **GitHub Pages**.

**Como os dados são protegidos**

| Quem | O que consegue |
|---|---|
| Qualquer pessoa (cliente) | Ver serviços, profissionais e horários ocupados (sem nomes). Criar um agendamento. Consultar os próprios agendamentos informando nome completo + WhatsApp. |
| Só você (e-mail confirmado) | Ver e editar tudo: clientes, agendamentos, fichas, valores, recibos. |

Essa separação é feita pelas **regras do Firestore** (arquivo `firestore.rules`), que valem no servidor do Google, não só no app.

---

## Parte 1 — Criar o projeto e o login (Firebase)

1. Entre em **https://console.firebase.google.com** com sua conta Google.
2. **Adicionar projeto** › dê um nome (ex.: `meu-salao`) › conclua (Analytics pode ficar desligado).
3. Na tela inicial, clique no ícone **`</>` (Web)** › apelido `agenda` › **não** marque Hosting › **Registrar app**. Deixe aberta a tela com o bloco `firebaseConfig`.
4. **Authentication › Começar › Método de login › E-mail/senha** › ative e salve.
5. **Authentication › Modelos (Templates)**: em *Verificação de endereço de e-mail* e *Redefinição de senha*, escolha o idioma **Português (Brasil)** e, se quiser, o nome do remetente.
6. **Authentication › Configurações › Domínios autorizados**: adicione `SEU-USUARIO.github.io`.

## Parte 2 — Criar o banco de dados (Firestore)

1. No menu esquerdo: **Criação (Build) › Firestore Database › Criar banco de dados**.
2. Escolha **Modo de produção** e o local **`southamerica-east1` (São Paulo)**. O local **não pode ser mudado depois**.
3. Abra a aba **Regras (Rules)**. Apague tudo, cole o conteúdo do arquivo **`firestore.rules`** deste pacote.
4. Na função `isOwner()`, troque `SEU_EMAIL@exemplo.com` pelo **seu e-mail** (o mesmo que você vai usar para entrar no painel). Clique em **Publicar**.
5. (Opcional) Na aba Regras, use o **Simulador de regras (Rules Playground)** para conferir: uma leitura de `bookings/qualquer` **sem login** deve ser **negada**, e uma leitura de `config/main` **sem login** deve ser **permitida**.

## Parte 3 — Colocar as chaves no app

1. Abra o `index.html` em um editor de texto simples.
2. Procure `FB_CONFIG` e troque cada `COLE_AQUI` pelos valores do `firebaseConfig`:

```js
const FB_CONFIG={apiKey:'AIza...',authDomain:'meu-salao.firebaseapp.com',projectId:'meu-salao',appId:'1:123456:web:abcdef'};
```

3. Logo abaixo, coloque o seu e-mail (igual ao das regras):

```js
const OWNER_EMAIL='seuemail@exemplo.com';
```

## Parte 4 — Publicar no GitHub Pages

1. Crie uma conta em **https://github.com**.
2. **+ › New repository** › nome `salao` › **Public** › **Create repository**. (O Pages grátis exige repositório público.)
3. **uploading an existing file** › arraste **`index.html`** e **`.nojekyll`** › **Commit changes**. (O `firestore.rules` e este README não precisam ir para o GitHub.)
4. **Settings › Pages › Build and deployment › Source: Deploy from a branch › Branch `main` / `(root)` › Save**.
5. Em 1 a 3 minutos o site estará em `https://SEU-USUARIO.github.io/salao/`.

> O repositório é público. **Nunca** envie backups ou dados de clientes para ele.

## Parte 5 — Primeiro acesso

1. Abra o site › **Painel › Criar conta** com o e-mail do `OWNER_EMAIL`. Confirme pelo link que chega por e-mail (veja o spam) e toque em **Já confirmei**.
2. Ao entrar pela primeira vez, o app cria o banco de dados automaticamente. **Se você já usava o app neste navegador, os dados antigos são enviados para a nuvem.**
3. Preencha **Salão** (logo, nome, telefone) e ajuste **Procedimentos** e **Profissionais**.
4. Em **Agenda**, copie o **link de agendamento** e envie às clientes (WhatsApp, Instagram etc.).
5. Quando uma cliente agendar, o pedido aparece no seu painel **em tempo real**, com aviso na tela. Toque em **Confirmar** para abrir o WhatsApp com a mensagem pronta.
6. A cliente pode consultar o pedido em **Meus agendamentos**, informando o **nome completo, igual ao do agendamento**, e o WhatsApp.

O indicador **☁ Salvo** no topo mostra que o painel está sincronizado. Se aparecer **⚠ Erro ao salvar**, confira a internet e as regras.

## Segurança e manutenção

- **Restrinja a chave da API:** em https://console.cloud.google.com › APIs e serviços › Credenciais, abra a chave de navegador do projeto › **Restrições de aplicativo › Sites** › adicione `https://SEU-USUARIO.github.io/*`.
- **Desative novos cadastros** depois de criar sua conta (Authentication › Configurações, ações do usuário), se a opção existir. Mesmo sem isso, só o e-mail das regras acessa os dados.
- **Faça backup** de vez em quando: **Painel › Ajustes › Exportar backup**. Guarde fora do repositório.
- **Para atualizar o app:** no GitHub, abra `index.html`, clique no lápis e edite.
- **Custos:** o plano gratuito do Firebase (Spark) cobre um salão pequeno com folga. Confira as cotas atuais no site do Firebase.

## Limitações

- **Spam:** como qualquer pessoa pode criar um agendamento (é isso que permite agendar sem login), alguém mal-intencionado poderia criar pedidos falsos. Você os vê no painel e pode cancelar. As regras validam o formato dos dados, mas não limitam a quantidade de pedidos. O Firebase App Check reduz esse risco.
- **Preço do pedido:** o valor vem do app da cliente. Confira o valor no painel antes de confirmar.
- **Dois pedidos quase simultâneos** com horários diferentes que se sobrepõem (ex.: 10:00 de 60 min e 10:30 de 30 min) podem passar; o mesmo horário exato nunca duplica. Você verá os dois na agenda e pode cancelar um.
- **Consulta da cliente:** quem souber nome completo e WhatsApp de outra pessoa consegue ver os agendamentos dela. Não há outros dados expostos.
- **WhatsApp:** o app abre a conversa com a mensagem pronta e, em celulares compatíveis, compartilha o PDF. Não envia sozinho (isso exige a API oficial do WhatsApp Business).
- **Internet:** login, banco de dados e PDFs precisam de conexão.

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| "Sem permissão no banco de dados" | Publique as regras (Parte 2) e confira o e-mail dentro de `isOwner()`. |
| "O banco de dados Firestore ainda não foi criado" | Faça a Parte 2, passos 1 e 2. |
| "Este endereço não está autorizado no Firebase" | Adicione `SEU-USUARIO.github.io` em Domínios autorizados. |
| "Login por e-mail e senha não está ativado" | Parte 1, passo 4. |
| E-mail de confirmação não chega | Veja o spam e toque em **Reenviar e-mail**. |
| Painel diz "Este e-mail não tem acesso" | O e-mail é diferente do `OWNER_EMAIL`. |
| Site dá 404 | Aguarde alguns minutos; o arquivo deve se chamar `index.html` e estar na raiz. |
| Cliente não acha o agendamento | Ela precisa digitar o nome completo igual ao do agendamento e o mesmo WhatsApp. |
