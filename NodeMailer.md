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
