## Nodemailer - Troca Credenciais de Email
* Trocar as credenciais de envio de e-mail
Nodemailer - Módulo para enviar E-mails automatizados em aplicações Node.js.
OAuth2 - Autenticação de segurança. Oauth2 permite que o aplicativo armazene e use tokens de autenticação em vez de credenciais de login reais.
Os tokens de acesso necessários para a autenticação OAuth2 são de curta duração, portanto, precisam ser regenerados de tempos em tempos.

No Acelera Mais é usadoNodemailer e OAuth2 para enviar e-mail com a senha randômica MD5 para novos mentores. 
Para trocar as credenciais de envio de e-mail implementamos na aplicação seguindo os vídeos abaixo:
* [Nodemailer e OAuth2]( https://www.youtube.com/watch?v=68GYqYeC6MQ)
* [Google Cloud API]( https://console.cloud.google.com/apis/dashboard?pli=1&project=aceleradora )
* [OAuth 2.0 Playground]( https://developers.google.com/oauthplayground )
 
* [Nodemailer]( https://www.youtube.com/watch?v=Z4J4sBKgYEE )

* [Documentação Nodemailer OAuth2]( https://nodemailer.com/smtp/oauth2/ )
* [Post auxiliar]( https://acervolima.com/como-enviar-e-mail-usando-node-js/ )

Na aplicação, foi criado `service/nodemailer/NodemailerService.ts` a implementação do nodemailer e autenticação do OAuth2

No ambiente de produção do Heroku é necessário trocar os values do:
* `NODEMAILER_EMAIL`,
* `NODEMAILER_PASSWORD`,
* `NODEMAILER_REDIRECT_URI`,
* `NODEMAILER_CLIENT_ID`,
* `NODEMAILER_CLIENT_SECRET`,
* `NODEMAILER_REFRESH_TOKEN`,

### Como obter os values
 #### NODEMAILER_EMAIL
- Acessar o Google Cloud API da Aceleradora
- Ir na aba 'Tela de Permissão OAuth' e pegar o email de usuário de teste
 #### NODEMAILER_PASSWORD
- Pegar a senha do usuário de teste
 #### NODEMAILER_REDIRECT_URI
- https://developers.google.com/oauthplayground
 #### NODEMAILER_CLIENT_ID & NODEMAILER_CLIENT_SECRET
- Na API da Aceleradora acesse a aba "Credenciais" e acesse o ID na aba "IDs do cliente OAuth 2.0"

![2022-12-01 (4)](https://user-images.githubusercontent.com/70589176/205082429-8dc16b06-e659-417a-bec4-203a47715446.png)

- Após clicar, aparecerá no lado direito o ID do Cliente e a Secret do cliente

 #### NODEMAILER_REFRESH_TOKEN
- Acesse o [oauthplayground]( https://developers.google.com/oauthplayground ) e na aba "Select & authorize APIs" adicione a url da API do Gmail (https://mail.google.com)
- Clique no botão de engrenagem no canto superior direito da página

![image (1)](https://user-images.githubusercontent.com/70589176/205084480-f7a4cb09-d35f-4ff5-97ec-456093e781bf.png)

- Marque a caixa de confirmação "Use your own OAuth credentials" e adicione o ID do Cliente e a Secret do Cliente
- Volte e clique no botão "authorize APIs"

![image](https://user-images.githubusercontent.com/70589176/205083906-6adbc550-a0dc-404d-a33a-a01535ec223d.png)

- Após isso você será redirecionado para a página do gmail e deverá logar com  o email de usuário de teste
- Depois você será redirecionado de volta para o oauthplayground e será gerado o "Authorization code"
- Clique no botão "Exchange authorization code for tokens" e o "Refresh token" será gerado