As solicitações dos canais de informações e dos dispositivos móveis são submetidas ao webservice. Existem dois scripts que implementam esse webservice: "wschannel.php" e "wsdevice.php". Esses scripts atendem, respectivamente, os canais de informações (aplicações) e os dispositivos móveis (APPs).

Para auxiliar o envio das solicitações, o Followzup dispõe de APIs. No lado dos canais de informações, a API está disponível em PHP e Java, e consiste basicamente em montar e criptografar o XML de solicitação, bem como decriptar a resposta do webservice, proceder tratamento dos erros de sequenciamento e retornar o resultado para a aplicação. No lado dos dispositivos móveis (APP), além das funcionalidades anteriores, a API (disponível apenas em Java/Android), implementa também o processo de persistência dos dados locais, restando para o desenvolvedor apenas a implementação das "Activities" do APP.

### Envio da solicitação ao Webservice

Independente de sua origem, a solicitação intermediada pela API, é realizada por meio de **POST**. No caso das solicitações de canais de informações, a URL de chamada do POST é "http://www.followzup.com/wschannel", e no caso das solicitações de dispositivos móveis, a URL de chamada do POST é "http://www.followzup.com/wsdevice".

Identificada a URL de destino, podemos então relacionar as variáveis POST que serão recepcionadas pelo webservice, são elas:

* **id**: Identificação do solicitante (12 bytes), podendo ser a identificação do canal (IDCHANNEL), a identificação do dispositivo (IDDEVICE) ou a identificação da interface (IDINTERFACE), sendo esse último para os dispositivos que ainda não possuem registro.

* **key**: Chave AES (temporária), criptografada com a chave **pública** do respectivo par de chaves assimétricas do canal, do dispositivo ou da interface, sendo esse último no caso de registro inicial do dispositivo. Após criptografado, o string é codificado em BASE64.

* **frame**: String criptografado com a chave AES (temporária), contendo o XML que inclui o comando solicitado, o número de sequência da solicitação e demais parâmetros necessário para sua execução. Após criptografado, o string é codificado em BASE64.

### Retorno da solicitação do Webservice

Após o processamento da solicitação, o webservice monta e criptografa a resposta da solicitação em um XML com o seguinte formato:

`<?xml version="1.0" encoding="utf-8"?>`<br>
`<followzup>`<br>
`<retcode>CODIGO-DE-RETORNO</retcode>`<br>
`<retframe>FRAME-DE-RETORNO</retframe>`<br>
`<retmd5>MD5-FRAME-DE-RETORNO</retmd5>`<br>
`<reticons>ICONES</reticons>`<br>
`</followzup>`<br>

Onde:

* **CODIGO-DE-RETORNO**: String **não criptografado**, contendo o valor "0" (zero) para as solicitações executadas com sucesso, ou o código de erro correspondente, com 4 dígitos numéricos.

* **FRAME-DE-RETORNO**: String **criptografado** com a mesma chave AES utilizada no envio da solicitação (temporária), contendo o XML de resposta, cujo conteúdo depende do que foi solicitado. Além de criptografado, o string é codificado em BASE64.

* **MD5-FRAME-DE-RETORNO**: String **não criptografado** (32 bytes), contendo o hash MD5 do FRAME-DE-RETORNO. A tag "\<retmd5\>" que contém essa string, só é inserida no XML de retorno quando a origem da solicitação é um dispositivo móvel.

* **ICONES**: String **não criptografado**, contendo imagens de ícones de canais (JPG) codificados em BASE64, e separados pelo caracter ";" (Exemplo: "icon1;icon2;..."). A tag "\<reticons\>" que contém essa string, só é inserida no XML de retorno quando a origem da solicitação é um dispositivo móvel.


Vamos agora verificar o conteÃºdo dos frames de solicitaÃ§Ãµes dos canais de aplicaÃ§Ãµes e interfaces de dispositivos. A partir desse momento, nÃ£o falamos mais em criptografia, pois a criptografia do frame de solicitaÃ§Ã£o ocorre no nÃ­vel de comunicaÃ§Ã£o com o webservice.

<p>O frame de solicitaÃ§Ã£o de um <u>canal de aplicaÃ§Ã£o</u> possui 3 argumentos separados pelo carÃ¡cter â€œ;â€ (ponto e vÃ­rgula), sendo que a omissÃ£o de alguns dos argumentos depende do tipo de comando. O formato bÃ¡sico do frame de solicitaÃ§Ã£o de um canal Ã© o seguinte:

<ul><li><i>Frame = â€œcommand;sequence;parametersâ€</i><br><br></li></ul>

<p>O frame de solicitaÃ§Ã£o de uma <u>interface de dispositivo</u> possui 3 ou mais argumentos separados pelo carÃ¡cter â€œ;â€ (ponto e vÃ­rgula), sendo que a omissÃ£o de alguns dos argumentos depende do tipo de comando. Os formatos bÃ¡sicos do frame de solicitaÃ§Ã£o de uma interface de dispositivo podem ser:

<ul><li><i>Frame = â€œstuffing;stamp;e-mail;passwordâ€</i></li>
<li><i>Frame = â€œstamp;command;sequence[;parameters;parameters]â€</i></li></ul>

<br><h4>Argumento Stuffing</h4>

<p>O argumento Stuffing Ã© um string de preenchimento utilizado apenas para registros de novos dispositivos, fazendo com que o frame possua o tamanho exato de 512 bytes. O preenchimento tem tamanho variÃ¡vel e Ã© composto de caracteres alfanumÃ©ricos aleatÃ³rios.

<p>O objetivo do recurso de preenchimento Ã© evitar a deduÃ§Ã£o dos tamanhos dos strings de login e senha dos usuÃ¡rios em uma eventual interceptaÃ§Ã£o do frame na rede de acesso.

<br><br><h4>Argumento Stamp</h4>

<p>O argumento Stamp, aplicado apenas nos frames de solicitaÃ§Ãµes de interfaces de dispositivos, corresponde um string de validaÃ§Ã£o da interface, obtida pelo desenvolvedor em sua criaÃ§Ã£o.

<p>O Stamp Ã© um string de 128 caracteres alfanumÃ©ricos, de uso reservado de cada interface e deve ser parte integrante do mÃ³dulo executÃ¡vel, preferencialmente â€œembaralhadoâ€ em seu cÃ³digo binÃ¡rio.

<p>O uso do Stamp como parte do frame de solicitaÃ§Ã£o, promove seguranÃ§a adicional ao sistema, pois nÃ£o permite o envio de solicitaÃ§Ãµes de um dispositivo com o uso de um outro Stamp (de outra interface), pois o dispositivo Ã© associado Ã  sua interface de origem quando esse Ã© registrado no sistema, e essa associaÃ§Ã£o Ã© representada pelo Stamp.

<br><br><h4>Argumento Command</h4>

<p>Os comandos estÃ£o divididos em 2 (dois) grupos:

<ul><li>Comandos de canais de aplicaÃ§Ãµes<br></li>
<li>Comandos de interfaces de dispositivos<br><br></li></ul>

<p>Para os canais de aplicaÃ§Ãµes, existem 4 (quatro) comandos disponÃ­veis para interaÃ§Ã£o com o webservice Followzup, os quais serÃ£o detalhados mais adiante. SÃ£o eles:

<ul><li><b>CMSG</b> - Cancel Message<br></li>
<li><b>LMSG</b> - List Message<br></li>
<li><b>LSUB</b> - List Subscribers<br></li>
<li><b>SMSG</b> - Send Message<br><br></li></ul>

<p>Para as interfaces de dispositivos, existem 10 (dez) comandos disponÃ­veis para interaÃ§Ã£o com o webservice Followzup e um frame de formato especial para registro de novos dispositivos, os quais serÃ£o detalhados mais adiante. SÃ£o eles:

<ul><li><b>UREG</b> - Unregister Device<br></li>
<li><b>CHCK</b> - Check New Messages<br></li>
<li><b>DMSG</b> - Delete Message<br></li>
<li><b>LSUB</b> - List Subscriptions<br></li>
<li><b>ICON</b> - Get Channel Icon<br></li>
<li><b>LKUP</b> - Lookup Channels<br></li>
<li><b>SCHN</b> - Subscribe Channel<br></li>
<li><b>UCHN</b> - Unsubscribe Channel<br></li>
<li><b>POLL</b> - Get Poll<br></li>
<li><b>VOTE</b> - Vote Poll<br></li></ul>

<br><h4>Argumento Sequence</h4>

<p>Toda solicitaÃ§Ã£o enviada ao webservice Followzup possui um nÃºmero de sequÃªncia iniciando em 1 (um) a partir da criaÃ§Ã£o das chaves assimÃ©tricas do canal ou do dispositivo.

<p>Uma vez encaminhada uma solicitaÃ§Ã£o com um determinado nÃºmero de sequÃªncia N, a prÃ³xima solicitaÃ§Ã£o deverÃ¡ obrigatoriamente possuir a sequÃªncia N + 1, exceto para os cÃ³digos de retorno onde o webservice nÃ£o consegue obter o frame de solicitaÃ§Ã£o, o comando, a sequÃªncia ou a identificaÃ§Ã£o do canal ou do dispositivo, pois essas informaÃ§Ãµes sÃ£o necessÃ¡rias para registrar a Ãºltima sequÃªncia utilizada.

<p>Caso a aplicaÃ§Ã£o ou a interface encaminhe uma solicitaÃ§Ã£o com uma sequÃªncia diferente de N + 1, o webservice simplesmente descarta a solicitaÃ§Ã£o e retorna o cÃ³digo de erro correspondente, junto com o nÃºmero da Ãºltima sequÃªncia utilizada, a qual Ã© inserida no frame de resposta criptografado.

<p>Na medida do possÃ­vel, Ã© importante que a aplicaÃ§Ã£o ou a interface guardem sempre em um arquivo ou em uma variÃ¡vel o valor da Ãºltima sequÃªncia utilizada, para que nÃ£o seja necessÃ¡rio reenviar comandos descartados pelo webservice, retardando a execuÃ§Ã£o de suas solicitaÃ§Ãµes.

<p>A verificaÃ§Ã£o do argumento de sequÃªncia Ã© essencial para a seguranÃ§a do processo, pois caso um determinado frame seja interceptado em algum ponto da rede de acesso durante sua transmissÃ£o e posteriormente reencaminhado para o webservice, este Ãºltimo serÃ¡ considerado invÃ¡lido.

<br><br><h4>Argumento Parameters</h4>

<p>Dentro de uma solicitaÃ§Ã£o, os parÃ¢metros complementam as informaÃ§Ãµes necessÃ¡rias para a execuÃ§Ã£o dos comandos, variando de acordo com a tipo de cada um.

<p>Os parÃ¢metros podem ser uma data, o cÃ³digo de um usuÃ¡rio, o e-mail de um usuÃ¡rio, uma lista de e-mails, o cÃ³digo de uma mensagem, o texto de uma mensagem, enfim, qualquer informaÃ§Ã£o necessÃ¡ria para que o comando possa ser executado com sucesso.

<br><br><br><br>
<img class="roundcorner2" alt="followzup" src="img/home1.png" width="80" height="80" style="border: 1px solid #aaa;">
<img class="roundcorner2" alt="followzup" src="img/home3.png" width="80" height="80" style="border: 1px solid #aaa;">
<img class="roundcorner2" alt="followzup" src="img/home2.png" width="80" height="80" style="border: 1px solid #aaa;">
<img class="roundcorner2" alt="followzup" src="img/home4.png" width="80" height="80" style="border: 1px solid #aaa;">

<h2>Exemplos (SolicitaÃ§Ãµes de Canais)</h2>

<p>A seguir, exemplos de Frames de SolicitaÃ§Ãµes para comandos de Canal. O detalhamento do formato dos comandos e a estrutura do string XML de resposta estÃ£o documentados nos capÃ­tulos respectivos. Embora sejam apenas 5, os comandos de canais possuem diferentes formas de uso, tambÃ©m apresentadas nos exemplos.

<br><br>
<table><tr><td style="background-color: #eee; text-align: center; padding: 30px; padding-right: 30px; font-size: 9px;">
<table border=1 style="background-color: #fff; border: 1px solid #666; border-collapse: collapse; text-align: left; font-size: 12px;"><tr><td>

<br><b>"lsub;nseq;2014-12-31 22:30:00"</b>

<p>Frame para listar as prÃ³ximas 200 assinaturas do canal, registradas a partir da data e hora indicadas, onde "lsub" Ã© o cÃ³digo do comando (List Subscription), "nseq" Ã© nÃºmero de sequÃªncia do comando e "2014-12-31 21:34:00" Ã© o parÃ¢metro indicando a data e hora de registro da assinatura.

<hr><br><b>"lsub;nseq;z00000000000;999999"</b>

<p>Frame para consultar as informaÃ§Ãµes de um assinante especÃ­fico e verificar o subscription code, onde "lsub" Ã© o cÃ³digo do comando (List Subscription), "nseq" Ã© nÃºmero de sequÃªncia do comando, "z00000000000" Ã© o parÃ¢metro indicando o User-ID do usuÃ¡rio e "999999" Ã© o parÃ¢metro indicando o subscription code da assinatura a ser verificado.

<hr><br><b>"lsub;nseq;user@anymail.com;999999"</b>

<p>Frame para consultar as informaÃ§Ãµes de um assinante especÃ­fico e verificar o subscription code, onde "lsub" Ã© o cÃ³digo do comando (List Subscription), "nseq" Ã© nÃºmero de sequÃªncia do comando, "user@anymail.com" Ã© o parÃ¢metro indicando o e-mail do usuÃ¡rio e "999999" Ã© o parÃ¢metro indicando o subscription code a ser verificado.

<!-- ============================================================================================================================================================

<hr><br><b>"csub;nseq;z00000000000"</b>

<p>Frame para cancelar a assinatura de um usuÃ¡rio especÃ­fico, onde "csub" Ã© o cÃ³digo do comando (Cancel Subscription), "nseq" Ã© nÃºmero de sequÃªncia do comando e "z00000000000" Ã© o parÃ¢metro indicando o User-ID do usuÃ¡rio cuja assinatura deve ser cancelada.

<hr><br><b>"csub;nseq;user@anymail.com"</b>

<p>Frame para cancelar a assinatura de um usuÃ¡rio especÃ­fico, onde "csub" Ã© o cÃ³digo do comando (Cancel Subscription), "nseq" Ã© nÃºmero de sequÃªncia do comando e "user@anymail.com" Ã© o parÃ¢metro indicando o e-mail do usuÃ¡rio cuja assinatura deve ser cancelada.

============================================================================================================================================================= -->

<hr><br><b>"smsg;nseq;filter=any/any;24;Hello Buddy!"</b>

<p>Frame para enviar mensagem de broadcast aos assinantes do canal, conforme o filtro indicado, onde "smsg" Ã© o cÃ³digo do comando (Send Message), "nseq" Ã© nÃºmero de sequÃªncia do comando, "filter=any/any" Ã© o parÃ¢metro indicando o filtro de broadcast, "24" Ã© o parÃ¢metro indicando o tempo de vida da mensagem em horas e "Hello Buddy!" Ã© o parÃ¢metro indicando o texto da mensagem a ser enviada.

<hr><br><b>"smsg;nseq;filter=any/any;p00000000000;New Poll!"</b>

<p>Frame para enviar mensagem de broadcast, associada a uma enquete, conforme o filtro indicado, onde "smsg" Ã© o cÃ³digo do comando (Send Message), "nseq" Ã© nÃºmero de sequÃªncia do comando, "filter=any/any" Ã© o parÃ¢metro indicando o filtro de broadcast, "p00000000000" Ã© o parÃ¢metro indicando o Poll-ID da enquete e "New Poll!" Ã© o parÃ¢metro indicando o texto da mensagem a ser enviada.

<hr><br><b>"smsg;nseq;z00000000000,user1@followzup.com;24;Hello Buddy!"</b>

<p>Frame para enviar mensagem de unicast/multicast para a lista de User-IDs e e-mails indicados, onde "smsg" Ã© o cÃ³digo do comando (Send Message), "nseq" Ã© nÃºmero de sequÃªncia do comando, "z00000000000,user1@followzup.com" Ã© o parÃ¢metro indicando a lista de usuÃ¡rios (atÃ© 200), "24" Ã© o parÃ¢metro indicando o tempo de vida da mensagem em horas e "Hello Buddy!" Ã© o parÃ¢metro indicando o texto da mensagem a ser enviada.

<hr><br><b>"smsg;nseq;z00000000000,user1@followzup.com;p00000000000;New Poll!"</b>

<p>Frame para enviar mensagem de unicast/multicast para a lista de User-IDs e e-mails indicados, associada a uma enquete, onde "smsg" Ã© o cÃ³digo do comando (Send Message), "nseq" Ã© nÃºmero de sequÃªncia do comando, "z00000000000,user1@followzup.com" Ã© o parÃ¢metro indicando a lista de usuÃ¡rios (atÃ© 200), "p00000000000" Ã© o parÃ¢metro indicando o Poll-ID da enquete e "New Poll!" Ã© o parÃ¢metro indicando o texto da mensagem a ser enviada.

<hr><br><b>"cmsg;nseq;all"</b>

<p>Frame para cancelar todas as mensagens pendentes do canal, onde "cmsg" Ã© o cÃ³digo do comando (Cancel Message), "nseq" Ã© nÃºmero de sequÃªncia do comando e "all" Ã© o parÃ¢metro indicando o cancelamento de todas as mensagens pendentes.

<hr><br><b>"cmsg;nseq;z00000000000"</b>

<p>Frame para cancelar todas as mensagens pendentes de um usuÃ¡rio especÃ­fico, onde "cmsg" Ã© o cÃ³digo do comando (Cancel Message), "nseq" Ã© nÃºmero de sequÃªncia do comando e "z00000000000" Ã© o parÃ¢metro indicando o User-ID do usuÃ¡rio cujas mensagens pendentes devem ser canceladas.

<hr><br><b>"cmsg;nseq;user@anymail.com"</b>

<p>Frame para cancelar todas as mensagens pendentes de um usuÃ¡rio especÃ­fico, onde "cmsg" Ã© o cÃ³digo do comando (Cancel Message), "nseq" Ã© nÃºmero de sequÃªncia do comando e "user@anymail.com" Ã© o parÃ¢metro indicando o e-mail do usuÃ¡rio cujas mensagens pendentes devem ser canceladas.

<hr><br><b>"cmsg;nseq;9999"</b>

<p>Frame para cancelar uma mensagem especÃ­fica, onde "cmsg" Ã© o cÃ³digo do comando (Cancel Message), "nseq" Ã© nÃºmero de sequÃªncia do comando e "9999" Ã© o parÃ¢metro indicando o nÃºmero da mensagem a ser cancelada.

<hr><br><b>"lmsg;nseq;all;9999"</b>

<p>Frame para listar, de todos os usuÃ¡rios, os prÃ³ximos 200 cÃ³digos de mensagens pendentes maiores que o cÃ³digo da mensagem indicada, onde "lmsg" Ã© o cÃ³digo do comando (List Message), "nseq" Ã© nÃºmero de sequÃªncia do comando, "all" Ã© o parÃ¢metro indicando todos os usuÃ¡rios e "9999" Ã© o parÃ¢metro indicando o cÃ³digo da mensagem.

<hr><br><b>"lmsg;nseq;z00000000000;9999"</b>

<p>Frame para listar, de um usuÃ¡rio especÃ­fico, os prÃ³ximos 200 cÃ³digos de mensagens pendentes maiores que o cÃ³digo da mensagem indicada, onde "lmsg" Ã© o cÃ³digo do comando (List Message), "nseq" Ã© nÃºmero de sequÃªncia do comando, "z00000000000" Ã© o parÃ¢metro indicando o User-ID do usuÃ¡rio e "9999" Ã© o parÃ¢metro indicando o cÃ³digo da mensagem.

<hr><br><b>"lmsg;nseq;user@anymail.com;9999"</b>

<p>Frame para listar, de um usuÃ¡rio especÃ­fico, os prÃ³ximos 200 cÃ³digos de mensagens pendentes maiores que o cÃ³digo da mensagem indicada, onde "lmsg" Ã© o cÃ³digo do comando (List Message), "nseq" Ã© nÃºmero de sequÃªncia do comando, "user@anymail.com" Ã© o parÃ¢metro indicando o e-mail do usuÃ¡rio e "9999" Ã© o parÃ¢metro indicando o cÃ³digo da mensagem.

<hr><br><b>"lmsg;nseq;9999"</b>

<p>Frame para listar o status de uma mensagem especÃ­fica, onde "lmsg" Ã© o cÃ³digo do comando (List Message), "nseq" Ã© nÃºmero de sequÃªncia do comando e "9999" Ã© o parÃ¢metro indicando o cÃ³digo da mensagem cujo status deve ser informado.
</td></tr></table>
Table 8.1 - Channel request examples
</td></tr></table>

<br><br><br><br>
<img class="roundcorner2" alt="followzup" src="img/home1.png" width="80" height="80" style="border: 1px solid #aaa;">
<img class="roundcorner2" alt="followzup" src="img/home3.png" width="80" height="80" style="border: 1px solid #aaa;">
<img class="roundcorner2" alt="followzup" src="img/home2.png" width="80" height="80" style="border: 1px solid #aaa;">
<img class="roundcorner2" alt="followzup" src="img/home4.png" width="80" height="80" style="border: 1px solid #aaa;">

<h2>Exemplos (SolicitaÃ§Ãµes de Interfaces)</h2>

<p>A seguir, os exemplos de Frames de SolicitaÃ§Ãµes para comandos de Interface. O detalhamento do formato dos comandos e a estrutura do string XML de resposta estÃ£o documentados nos capÃ­tulos respectivos.

<p>O cÃ³digo Stamp contido em cada um dos exemplos Ã© exclusivo de cada interface e deve ser obtido pelo desenvolvedor na pÃ¡gina do Followzup apÃ³s sua criaÃ§Ã£o.

<br><br>
<table><tr><td style="background-color: #eee; text-align: center; padding: 30px; padding-right: 30px; font-size: 9px;">
<table border=1 style="background-color: #fff; border: 1px solid #666; border-collapse: collapse; text-align: left; font-size: 12px;"><tr><td>

<br><b>"stuffing...;stamp;user@anymail.com;password"</b>

<p>Frame para registro de dispositivo do usuÃ¡rio, onde "stuffing..." Ã© um string de tamanho variÃ¡vel, composto por uma sequÃªncia de caracteres alfanumÃ©ricos aleatÃ³rios para completar em 512 bytes o tamanho total do frame. Os parÃ¢metros "user@anymail.com" e "password" indicam o login e a senha do usuÃ¡rio.

<hr><br><b>"stamp;ureg;nseq"</b>

<p>Frame para excluir o registro do dispositivo, "ureg" Ã© o cÃ³digo do comando (Unregister) e "nseq" Ã© nÃºmero de sequÃªncia do comando.

<hr><br><b>"stamp;chck;nseq"</b>

<p>Frame utilizado para obter vÃ¡rias informaÃ§Ãµes do usuÃ¡rio, em especial as novas mensagens disponÃ­veis e o "md5" da lista de canais, "chck" Ã© o cÃ³digo do comando (Check) e "nseq" Ã© nÃºmero de sequÃªncia do comando.

<hr><br><b>"stamp;dmsg;nseq;9999"</b>

<p>Frame para excluir da base de dados a mensagem indicada, "dmsg" Ã© o cÃ³digo do comando (Delete Message), "nseq" Ã© nÃºmero de sequÃªncia do comando e "9999" Ã© o parÃ¢metro indicando o cÃ³digo da mensagem.

<hr><br><b>"stamp;lsub;nseq"</b>

<p>Frame para obter a lista dos canais assinados pelo usuÃ¡rio, "lsub" Ã© o cÃ³digo do comando (List Subscriptions) e "nseq" Ã© nÃºmero de sequÃªncia do comando.

<hr><br><b>"stamp;icon;nseq;tag"</b>

<p>Frame para obter o Ã­cone de um canal assinado pelo usuÃ¡rio, "icon" Ã© o cÃ³digo do comando (Get Icon), "nseq" Ã© nÃºmero de sequÃªncia do comando e "tag" Ã© o nome do canal.

<hr><br><b>"stamp;lkup;nseq;search-tag;more-tag"</b>

<p>Frame utilizado para obter uma lista de atÃ© 10 canais ainda nÃ£o assinados pelo usuÃ¡rio, que contenham a string de pesquisa "search-tag" e que sejam maiores do que a string "more-tag". O parÃ¢metro "lkup" corresponde ao cÃ³digo do comando (Lookup Channel), "nseq" Ã© nÃºmero de sequÃªncia do comando, "search-tag" Ã© o parÃ¢metro que indica o argumento de pesquisa de novos canais e "more-tag" Ã© o parÃ¢metro que delimita o menor valor da lista resultante.

<hr><br><b>"stamp;schn;nseq;tag;privcode"</b>

<p>Frame para realizar a assinatura do canal indicado, "schn" Ã© o cÃ³digo do comando (Subscribe Channel), "nseq" Ã© nÃºmero de sequÃªncia do comando, "tag" Ã© o parÃ¢metro indicando o nome do canal a ser assinado e "privcode" Ã© o parÃ¢metro indicando o cÃ³digo secreto de assinatura do canal, quando exigido.

<hr><br><b>"stamp;uchn;nseq;tag"</b>

<p>Frame para cancelar a assinatura do canal indicado, "uchn" Ã© o cÃ³digo do comando (Unsubscribe Channel), "nseq" Ã© nÃºmero de sequÃªncia do comando e "tag" Ã© o parÃ¢metro indicando o nome do canal a ser cancelada a assinatura.

<hr><br><b>"stamp;poll;nseq;9999"</b>

<p>Frame para a obter os dados de uma enquete (pergunta da enquete, opÃ§Ãµes de respostas e instruÃ§Ãµes para resposta), "poll" Ã© o cÃ³digo do comando (Get Poll), "nseq" Ã© nÃºmero de sequÃªncia do comando e "9999" Ã© o parÃ¢metro indicando o cÃ³digo da mensagem associada Ã  enquete.

<hr><br><b>"stamp;vote;nseq;9999;1111"</b>

<p>Frame para registrar a resposta de uma enquete, "vote" Ã© o cÃ³digo do comando (Vote Poll), "nseq" Ã© nÃºmero de sequÃªncia do comando, "9999" Ã© o parÃ¢metro indicando o cÃ³digo da mensagem associada Ã  enquete e "1111" Ã© a string contendo a resposta da enquete.
</td></tr></table>
Table 8.2 - Interface request examples
</td></tr></table>
<br><br><br><br>