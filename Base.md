# Definição da base de dados

Esse documento descreve o arquivo **tbfollowzup.sql** contido no repositório do projeto. O arquivo contém as diretivas para criação das tabelas que dão suporte ao serviço. A aplicação utiliza o SGDB MySql.

A seguir, a descrição de cada uma das tabelas utilizadas no serviço, e quando necessário, os detalhes de alguns de seus atributos.

<br>**CONTROL**:
<br>Contém apenas 1 registro, que é criado na carga inicial do sistema (dbload.php).
O conteúdo do registro inclui os flags que indicam a disponibilidade dos scripts do webservice: chnstatus e intstatus, respsctivamente, o webservice "wschannel.php" e "wsdevice.php".

Os demais atributos (seqzup e zeqzop) estão sendo usados na implementação do projeto (www.followzup.com).

<br>**LOG**:
<br>Contém os registros das interações realizadas por seus usuários, seja no acesso ao site ou nas requisições ao webservice. Os registros podem ser melhor visualizados com o módulo "admin.php", pois este acrescenta a descrição do atributo "operation".

Essa tabela pode ser usada na verificação e no rastreamento de acessos, para identificação de bugs e auditoria do sistema.

<br>**AGENTS**:
<br>Contém a lista de agentes (navegadores) utilizados no acesso aos serviços.

<br>**USERS**:
<br>Contém a lista de usuários do sistema (registrados e anônimos). Os usuários registrados são aqueles que fazem seu cadastro do site para criação de canais e registro de dispositivos. Os usuários anônimos são criados apenas para registro de dispositivos.

A chave primária da tabela é o IDUSER, mas também inclui o índice "unique" para o atributo "email", evitando assim o cadastramento de mais de um usuário com o mesmo e-mail.

O atributo "daterescue" é usado para registrar a data e hora de solicitação de recuperação de senha, sendo enviado por e-mail (criptografado) como parte da URL utilizada pelo usuário para redefinir sua senha.

O atributo "datetry" (próxima tentativa), é atualizada para a hora atual + 5 segundos, quando o usuário informa a senha errada, forçando a próxima tentativa após 5 segundos. Esse atributo tem o objetivo de evitar o uso de "bots" para tentativa de acesso não autorizado.

O atributo "pass" contém o hash (MD5) da senha do usuário armazenada com o seguinte algoritmo:
MD5 da senha (32 bytes), concatenado com o MD5 do string reverso da senha (32 bytes).

O atributo "maxchannels" (default = 10), permite limitar o usuário ao cadastramento de até 10 canais. Essa limitação tem por objetivo evitar que os usuários mantenham "reservas" de nomes de canais sem uso. Esse atributo pode ser alterado pelo gestor da base para permitir a determinados usuários o cadastramento de canais acima do limite estipulado.

Na carga inicial do sistema (script dbload.php), é criado o usuário "admin" (admin@followzup.com) com senha "123456". Esse usuário é utilizado para gestão dos canais institucionais e acesso ao módulo "admin.php".

<br>**CHANNELS**:
<br>Contém a lista de canais de informações associados a seus respectivos gestores. Os atributos incluem basicamente a "tag" do canal, texto de apresentação, mensagem de boas vindas, ícone, indicador de canal "privado", entre outros.

O atributo "datetransf" é usado para registrar a data e hora de solicitação de transferência de titularidade do canal (troca de gestor), sendo enviado por e-mail (criptografado) como parte da URL utilizada pelo usuário para confirmar a troca de titularidade. Esse atributo trabalha junto com o atributo "newiduser" na montagem da URL.

O atributo "idkey" faz referência à tabela "PKEYS", onde estão armazenadas as chaves assimétricas de cana canal.

O atributo "channelseq" armazena o contador de solicitações do canal, e é verificado a cada requisição enviada ao webservide (wschannel.php), para evitar a duplicidade de solicitações.

<br>**PKEYS**:
<br>Contém as chaves assimétricas dos canais, inclusive as chaves antigas que tenham sido renovadas.

<br>**DEVICES**:
<br>Contém os registros de dispositivos dos usuários (registrados e anônimos).

O atributo "deviceseq" armazena o contador de solicitações do dispositivo, e é verificado a cada requisição enviada ao webservide (wsdevice.php), para evitar a duplicidade de solicitações.

O atributo "lastact" armazena a data e hora da última solicitação enviada pelo dispositivo, permitindo identificar seu período de inatividade.

Os atributos com prefixo "pk*" armazenam a chave assimétrica do dispositivo.

<br>**INTERFACES**:
<br>Contém a lista de interfaces, representando cada um dos "APPs" disponíveis para registro de dispositivos. Na carga inicial do sistema, apenas 1 (uma) interface é criada (APP Android).

O atributo "stamp" representa o "carimbo de segurança" da interface (128 bytes), definido com valor aleatório na criação da interface e inserido nas solicitações (criptografadas), enviadas ao webservice (wsdevice.php).

Apenas o usuário "admin" pode cadastrar novas interfaces (menu "interfaces"). Uma vez incluída a nova interface, o atributo "stamp" pode ser enviado para o desenvolvedor da nova interface.

<br>**SUBSCRIPTIONS**:
<br>Contém a lista dos canais "assinados" por cada usuário.

O atributo "subscode" (Código da Assinatura) é definido com um número aleatório entre 10000000 e 99999999, quando a assinatura do canal é confirmada pelo usuário. O Código da Assinatura é utilizado pelas aplicações para validar e confirmar a identificação do usuário (comando CHCK). 

O atributo "datetry" (próxima tentativa), é atualizada para a hora atual + 2 segundos, quando o usuário informa o Código da Assinatura errada, forçando a próxima tentativa após 2 segundos. Esse atributo tem o objetivo de evitar o uso de "bots" nas tentativas de verificação não autorizada do Código da Assinatura.


    DROP TABLE IF EXISTS subscriptions;

    CREATE TABLE subscriptions (

        iduser          char(12)      collate utf8_general_ci not null default '',
        idchannel       char(12)      collate utf8_general_ci not null default '',
        dateincl        timestamp     not null default 0,
        datetry         timestamp     not null default 0,
        subscode        int           unsigned not null default 0,
        regstatus       char(1)       collate utf8_general_ci not null default '',

        /* regstatus:   (a)active, (d)deleted */

        PRIMARY KEY (iduser, idchannel) )
        ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

    /* obter lista de assinantes do canal */
    ALTER TABLE subscriptions ADD UNIQUE INDEX (idchannel, iduser);

# ========================================================================================

    DROP TABLE IF EXISTS messages;

    CREATE TABLE messages (

        idmessage       bigint        unsigned not null auto_increment,
        iduser          char(12)      collate utf8_general_ci not null default '',
        idchannel       char(12)      collate utf8_general_ci not null default '',
        mediamd5        char(32)      collate utf8_general_ci not null default '',
        dateincl        timestamp     not null default 0,
        dateterm        timestamp     not null default 0,
        hours           smallint      unsigned not null default 0,
        regstatus       char(1)       collate utf8_general_ci not null default '',

        /* regstatus:   (p)pending, (s)sent, (c)canceled-by-channel, (d)deleted-by-user */

    PRIMARY KEY (idmessage) )
    ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

    /* obter mensagens pendentes de envio */
    ALTER TABLE messages ADD INDEX (iduser, idchannel);

# ========================================================================================

    DROP TABLE IF EXISTS medias;

    CREATE TABLE medias (

        idchannel       char(12)      collate utf8_general_ci not null default '',
        mediamd5        char(32)      collate utf8_general_ci not null default '',
        mediatext       text          collate utf8_general_ci,
        mediaurl        varchar(200)  collate utf8_general_ci not null default '',

        PRIMARY KEY (idchannel, mediamd5) )
        ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

# ========================================================================================

    DROP TABLE IF EXISTS contacts;

    CREATE TABLE contacts (

        idcontact       int           unsigned not null auto_increment,
        dateincl        timestamp     not null default 0,
        email           varchar(256)  collate utf8_general_ci not null default '',
        name            varchar(80)   collate utf8_general_ci not null default '',
        message         varchar(2048) collate utf8_general_ci not null default '',

        PRIMARY KEY (idcontact) )
        ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

# ========================================================================================

    DROP TABLE IF EXISTS responses;

    CREATE TABLE responses (

        idresponse      int           unsigned not null auto_increment,
        idchannel       char(12)      collate utf8_general_ci not null default '',
        iduser          char(12)      collate utf8_general_ci not null default '',
        dateincl        timestamp     not null default 0,
        response        varchar(60)   collate utf8_general_ci not null default '',

        PRIMARY KEY (idresponse) )
        ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

    /* obter lista de respostas do canal */
    ALTER TABLE responses ADD INDEX (idchannel, dateincl);