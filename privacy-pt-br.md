---
title: DailyFlow – Política de Privacidade
layout: page
permalink: /dailyflow/privacy/pt-br/
---

# DailyFlow – Política de Privacidade

**Idiomas:** [English](/dailyflow/privacy/) · [Deutsch](/dailyflow/privacy/de/) · [Español](/dailyflow/privacy/es/) · Português (BR)

**Aplicativo:** DailyFlow / Alltagshelfer (`com.marvelsofcode.dailyflow`)
**Data de vigência:** 25 de dezembro de 2026

## 1. Responsável

Tobias Wilker
E-mail: [tobias.wilker@gmail.com](mailto:tobias.wilker@gmail.com)

Controlador dos dados descritos aqui. Para dúvidas sobre esta política ou sobre os seus dados, escreva para o endereço acima.

## 2. Resumo

O DailyFlow é um aplicativo «local first». Suas tarefas, tarefas recorrentes, rotinas, checklists, estatísticas, histórico e configurações ficam **somente no seu aparelho**, salvo as exceções indicadas abaixo. Não há conta, cadastro nem perfil de usuário em qualquer servidor meu. Não coleto, recebo, vendo nem compartilho seus dados pessoais.

O aplicativo **não tem anúncios, rastreamento nem analytics**. O SDK do Firebase Analytics foi removido deliberadamente.

Dois recursos opcionais enviam dados para fora do aparelho, e apenas se você os usar: **compartilhamento em grupo / delegação** e **backup no Google Drive**. Ambos são descritos a seguir. Além disso, o backup do próprio Android pode copiar os dados do aplicativo para a sua conta Google se estiver ativado nas configurações do sistema do seu telefone (seção 5).

## 3. Dados armazenados no seu aparelho

São gravados localmente: tarefas e seus vencimentos, regras de repetição, rotinas, checklists e seus itens, o histórico de tarefas concluídas, estatísticas, perfis, a participação em grupos com as respectivas chaves criptográficas e as suas configurações. Esses dados nunca são transmitidos, exceto pelos dois recursos opcionais das seções 4 e 5 e pelo backup do próprio Android (seção 5).

O histórico de tarefas concluídas é limpo automaticamente conforme o período de retenção que você define nas configurações.

**Eventos da agenda (opcional, Premium).** Se você ativar a sincronização da agenda, o DailyFlow mostra como tarefas os eventos das agendas do seu telefone. O aplicativo apenas lê a sua agenda; ele nunca adiciona, altera ou apaga nada nela. Na primeira ativação da sincronização, as suas próprias agendas já vêm selecionadas (sem as agendas de aniversários e feriados do Google) e são lidas imediatamente. Você pode mudar a seleção nas configurações a qualquer momento; somente eventos das agendas selecionadas são lidos. Para que você possa escolher, o aplicativo lista os nomes e as contas das agendas do seu telefone. O DailyFlow processa os eventos somente no seu aparelho e nunca os envia a mim nem a membros de um grupo. Os registros gravados podem ser incluídos em backups (seção 5).

Sobre os eventos da agenda, o aplicativo grava o seguinte: as agendas selecionadas (identificadas pela conta e pelo proprietário da agenda, muitas vezes um endereço de e-mail); marcações que registram quais eventos foram concluídos ou excluídos (identificadores internos do evento, datas e horários, sem título), removidas automaticamente cerca de 90 dias após o fim do evento, mas somente enquanto a sincronização da agenda estiver ativa (se estiver desativada ou pausada, elas permanecem até que volte a funcionar ou você desinstale o aplicativo); e o título, o local e o horário dos eventos concluídos no Diário, onde permanecem até você apagá-los, e dos eventos concluídos ou excluídos no histórico curto em “Tarefas concluídas”, pelo período de retenção indicado acima. As descrições dos eventos podem ser lidas no aplicativo, mas não são gravadas.

Desinstalar o aplicativo apaga todos esses dados do seu aparelho. As cópias em um backup (seção 5) não são apagadas com isso; você as gerencia na sua conta Google.

## 4. Compartilhamento em grupo e delegação (opcional)

Ao entrar em um grupo lendo o QR code de outro aparelho, você pode compartilhar tarefas, rotinas e checklists com os demais membros e delegar tarefas a eles.

- **Criptografia de ponta a ponta.** Tudo o que sai do seu aparelho para outro membro é criptografado no seu aparelho com AES-256-GCM (um vetor de inicialização aleatório por mensagem e tag de autenticação de 128 bits).
- **A chave nunca chega a um servidor.** A chave de grupo de 256 bits é gerada no seu aparelho e trafega apenas dentro do QR code que você mostra à outra pessoa. Ela nunca é enviada para a nuvem e eu não a possuo.
- **O que o transporte enxerga.** As mensagens criptografadas são repassadas por uma Cloud Function do Google de minha propriedade (projeto Firebase `dailyflow-502909`) e entregues pelo Firebase Cloud Messaging. O relay vê apenas o token de mensageria do destinatário, o texto cifrado opaco, uma collapse key e um identificador do aparelho remetente. Ele não consegue ler o conteúdo, e o conteúdo não é gravado em nenhum banco de dados meu.
- **Retenção.** Mensagens que não podem ser entregues de imediato ficam no Firebase Cloud Messaging no máximo pelo tempo de vida máximo de quatro semanas e depois são descartadas. A fila de envio local correspondente no seu aparelho é limpa no mesmo ritmo.
- **Proteção contra abuso.** O Firebase App Check (Play Integrity) impede que outros clientes abusem do endpoint do relay.
- **Operador.** Google Ireland Limited / Google LLC para o Firebase Cloud Messaging e as Cloud Functions. Informações de privacidade do Google: <https://firebase.google.com/support/privacy>.
- **Base legal.** Art. 6(1)(b) do GDPR — tratamento necessário para prestar o recurso de compartilhamento que você solicitou. Se você não entrar em nenhum grupo, nenhum dado é transmitido.

Lembre-se de que os demais membros do grupo podem, por natureza, ver o conteúdo que você compartilha. Compartilhe apenas com pessoas de sua confiança.

## 5. Backup no Google Drive (opcional)

Ao iniciar um backup, o aplicativo solicita autorização para um único escopo do Google Drive: `https://www.googleapis.com/auth/drive.appdata`. Esse escopo dá acesso **exclusivamente à pasta oculta de dados do próprio aplicativo** no seu Drive. O aplicativo nunca pode ver, ler ou alterar os seus outros arquivos do Google Drive, e não solicita seu nome, e-mail ou perfil.

O arquivo de backup contém o seu banco de dados local, as suas configurações e um retrato da sua configuração de grupo. Ele fica **na sua própria conta do Google Drive**, sob o seu controle, protegido pela criptografia em repouso do Google. O aplicativo não o criptografa adicionalmente. Eu não tenho acesso ao seu Drive nem ao arquivo de backup. Você pode excluí-lo a qualquer momento no armazenamento de dados de aplicativos da sua conta Google e revogar a autorização em <https://myaccount.google.com/permissions>.

Se você usar a sincronização da agenda, os registros gravados a partir de eventos da agenda (seção 3) fazem parte deste backup.

**Base legal.** Art. 6(1)(a)/(b) do GDPR — é você quem aciona o backup expressamente.

**Backup do Android.** Independentemente do backup no Drive, o próprio Android pode copiar os dados do aplicativo, incluindo os registros gravados a partir de eventos da agenda, para a sua conta Google e restaurá-los quando você reinstalar o aplicativo. Isso acontece automaticamente se o backup do aparelho estiver ativado nas configurações do sistema do seu telefone; o aplicativo não o inicia. Você pode desativá-lo ali e gerenciar as cópias na sua conta Google. Eu não tenho acesso a elas.

## 6. Permissões e por que são necessárias

| Permissão | Finalidade |
| --- | --- |
| Notificações | Alarmes de tarefas vencidas e o resumo diário opcional |
| Alarmes exatos | Tocar exatamente no horário definido; um alarme de lembrete impreciso seria inútil |
| Intent em tela cheia | Exibir e dispensar o alarme pela tela de bloqueio |
| Serviço em primeiro plano (reprodução) | Manter o som do alarme tocando enquanto ele soa |
| Executar na inicialização | Reagendar os alarmes pendentes após reiniciar o aparelho |
| Internet / estado da rede | Apenas para o relay criptografado (seção 4) e o backup no Drive (seção 5) |
| Câmera | Ler o QR code de convite para um grupo. Nenhuma foto ou vídeo é armazenado ou transmitido |
| Agenda (somente leitura) | Mostrar os eventos da sua agenda como tarefas. Solicitada apenas quando você ativa a sincronização da agenda |

## 7. Crianças

O DailyFlow é um aplicativo de produtividade para o público em geral. Não é direcionado a crianças e não coleta conscientemente dados delas.

## 8. Seus direitos

Sob o GDPR, você tem direito de acesso, retificação, exclusão, limitação do tratamento, portabilidade e oposição, além do direito de reclamar a uma autoridade de controle.

Como não guardo dados pessoais sobre você, na prática não há nada que eu possa fornecer ou apagar. Você exerce esses direitos diretamente: desinstale o aplicativo para apagar todos os dados locais, exclua o backup no Drive e, se houver, o backup do Android, revogue a autorização na sua conta Google e saia dos grupos dos quais participa. Em caso de dúvida, escreva para [tobias.wilker@gmail.com](mailto:tobias.wilker@gmail.com).

## 9. Alterações desta política

As alterações são publicadas nesta página com uma nova data de vigência. Mudanças substanciais também serão indicadas nas notas de versão do aplicativo.
