# Definição da base de dados

Esse documento descreve o arquivo **tbfollowzup.sql** contido no repositório do projeto. O arquivo contém as diretivas para criação das tabelas que dão suporte ao serviço. A aplicação utiliza o SGDB MySql.

A seguir, a descrição de cada uma das tabelas utilizadas no serviço, e quando necessário, os detalhes de seu conteúdo.

## Tabela CONTROL

A tabela control contem apenas 1 registro, que é criado na carga inicial do sistema (dbload.php).
O conteúdo do registro inclui os flags que indicam a disponibilidade dos scripts do webservice: chnstatus e intstatus, respsctivamente, o webservice "wschannel.php" e "wsdevice.php".

Os demais atributos (seqzup e zeqzop) estão sendo usados na implementação do projeto (www.followzup.com).

## Tabela LOG

A tabela LOG contem os registros das interações realizadas por seus usuários, seja no acesso ao site ou nas requisições ao webservice. Os registros podem ser melhor visualizados com o módulo "admin.php", pois este acrescenta a descrição do atributo "operation".

Essa tabela pode ser usada na verificação e no rastreamento de acessos, para identificação de bugs e auditoria do sistema.

## Tabela AGENTS

A tabela AGENTS contém a lista de agentes (navegadores) utilizados no acesso aos serviços.

## Tabela USERS

A tabela USERS contém a lista de usuários do sistema (registrados e anônimos). Os usuários registrados são aqueles que fazem seu cadastro do site para criação de canais e registro de dispositivos. Os usuários anônimos são criados apenas para registro de dispositivos.

A chave primária da tabela é o IDUSER, mas também inclui o índice "unique" para o atributo "email", evitando assim o cadastramento de mais de um usuário com o mesmo e-mail.

O atributo "daterescue" é usado para registrar a data e hora de solicitação de recuperação de senha, sendo enviado por e-mail (criptografado) como parte da URL utilizada pelo usuário para redefinir sua senha.

O atributo "datetry" (próxima tentativa), é atualizada para a hora atual + 5 segundos, quando o usuário informa a senha errada, forçando a próxima tentativa após 5 segundos. Esse atributo tem o objetivo de evitar o uso de "bots" para tentativa de acesso não autorizado.

O atributo "pass" contém o hash (MD5) da senha do usuário armazenada com o seguinte algoritmo:
MD5 da senha (32 bytes), concatenado com o MD5 do string reverso da senha (32 bytes).

O atributo "maxchannels" (default = 10), permite limitar o usuário ao cadastramento de até 10 canais. Essa limitação tem por objetivo evitar que os usuários mantenham "reservas" de nomes de canais sem uso. Esse atributo pode ser alterado pelo gestor da base para permitir a determinados usuários o cadastramento de canais acima do limite estipulado.


    DROP TABLE IF EXISTS users;

    CREATE TABLE users (

        iduser          char(12)      collate utf8_general_ci not null default '',
        email           varchar(270)  collate utf8_general_ci not null default '',
        pass            char(64)      collate utf8_general_ci not null default '',
        daterescue      timestamp     not null default 0,
        dateincl        timestamp     not null default 0,
        datetry         timestamp     not null default 0,
        name            varchar(80)   collate utf8_general_ci not null default '',
        maxchannels     smallint      unsigned not null default 10,
        regstatus       char(1)       collate utf8_general_ci not null default '',

        /* regstatus:   (n)new, (a)active, (d)deleted */

        PRIMARY KEY (iduser) )
        ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

    /* pesquisa email para verificar duplicidade */
    ALTER TABLE users ADD UNIQUE INDEX (email);

# ========================================================================================

    DROP TABLE IF EXISTS channels;

    CREATE TABLE channels (

        idchannel       char(12)      collate utf8_general_ci not null default '',
        iduser          char(12)      collate utf8_general_ci not null default '',
        tag             varchar(77)   collate utf8_general_ci not null default '',
        briefing        varchar(1024) collate utf8_general_ci not null default '',
        welcome         varchar(1024) collate utf8_general_ci not null default '',
        dateincl        timestamp     not null default 0,
        datetransf      timestamp     not null default 0,
        newiduser       char(12)      collate utf8_general_ci not null default '',
        channelseq      int           unsigned not null default 0,
        channeltype     char(1)       collate utf8_general_ci not null default '',
        privcode        char(8)       collate utf8_general_ci not null default '',
        idkey           char(12)      collate utf8_general_ci not null default '',
        md5icon         char(32)      collate utf8_general_ci not null default '',
        welcomeurl      varchar(200)  collate utf8_general_ci not null default '',
        responseurl     varchar(200)  collate utf8_general_ci not null default '',
        channelicon     text          collate utf8_general_ci,
        regstatus       char(1)       collate utf8_general_ci not null default '',

        /* channeltype: (r)private, (u)public  
           regstatus:   (a)active,  (s)suspended, (d)deleted */

        PRIMARY KEY (idchannel) )
        ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

    /* pesquisa Tag para verificar duplicidade */
    ALTER TABLE channels ADD UNIQUE INDEX (tag);

    /* obter lista de canais do desenvolvedor */
    ALTER TABLE channels ADD UNIQUE INDEX (iduser, idchannel);

# ========================================================================================

    DROP TABLE IF EXISTS pkeys;

    CREATE TABLE pkeys (

        idkey           char(12)      collate utf8_general_ci not null default '',
        idchannel       char(12)      collate utf8_general_ci not null default '',
        dateincl        timestamp     not null default 0,

        pkpub           varchar(1024) collate utf8_general_ci not null default '',
        pkpri           varchar(3072) collate utf8_general_ci not null default '',
        pkmod           varchar(512)  collate utf8_general_ci not null default '',
        pkpux           varchar(512)  collate utf8_general_ci not null default '',
        pkprx           varchar(512)  collate utf8_general_ci not null default '',
        pkpr1           varchar(512)  collate utf8_general_ci not null default '',
        pkpr2           varchar(512)  collate utf8_general_ci not null default '',
        pkdmp           varchar(512)  collate utf8_general_ci not null default '',
        pkdmq           varchar(512)  collate utf8_general_ci not null default '',
        pkiqm           varchar(512)  collate utf8_general_ci not null default '',

        PRIMARY KEY (idkey) )
        ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

# ========================================================================================

    DROP TABLE IF EXISTS devices;

    CREATE TABLE devices (

        iddevice        char(12)      collate utf8_general_ci not null default '',
        idinterface     char(12)      collate utf8_general_ci not null default '',
        iduser          char(12)      collate utf8_general_ci not null default '',
        devicetag       varchar(46)   collate utf8_general_ci not null default '',
        dateincl        timestamp     not null default 0,
        lastact         timestamp     not null default 0,
        deviceseq       int           unsigned not null default 0,
        regstatus       char(1)       collate utf8_general_ci not null default '',

        pkpub           varchar(1024) collate utf8_general_ci not null default '',
        pkpri           varchar(3072) collate utf8_general_ci not null default '',
        pkmod           varchar(512)  collate utf8_general_ci not null default '',
        pkpux           varchar(512)  collate utf8_general_ci not null default '',
        pkprx           varchar(512)  collate utf8_general_ci not null default '',
        pkpr1           varchar(512)  collate utf8_general_ci not null default '',
        pkpr2           varchar(512)  collate utf8_general_ci not null default '',
        pkdmp           varchar(512)  collate utf8_general_ci not null default '',
        pkdmq           varchar(512)  collate utf8_general_ci not null default '',
        pkiqm           varchar(512)  collate utf8_general_ci not null default '',

        /* regstatus:   (a)active, (d)deleted */

        PRIMARY KEY (iddevice) )
        ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

    /* obter lista de dispositivos do usuário */
    ALTER TABLE devices ADD UNIQUE INDEX (iduser, iddevice);

    /* obter próxima Tag disponivel para registro de dispositivo do usuário */
    ALTER TABLE devices ADD UNIQUE INDEX (iduser, devicetag);

    /* obter mensagens pendentes de envio */
    ALTER TABLE devices ADD INDEX (idinterface, iduser);

# ========================================================================================

    DROP TABLE IF EXISTS interfaces;

    CREATE TABLE interfaces (

        idinterface     char(12)      collate utf8_general_ci not null default '',
        iduser          char(12)      collate utf8_general_ci not null default '',
        stamp           char(128)     collate utf8_general_ci not null default '',
        dateincl        timestamp     not null default 0,
        regstatus       char(1)       collate utf8_general_ci not null default '',

        /* regstatus:   (a)active, (t)testing, (d)deleted */

        PRIMARY KEY (idinterface) )
        ENGINE=MyISAM  DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;

# ========================================================================================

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