Esse documento descreve o conteúdo dos arquivos contidos na pasta **www** do repositório, em especial a subpasta **MOD**, onde estão armazenados os scripts PHP que implementam o servidor Followzup.

<br>
###Pasta WWW
Essa pasta contém o arquivo ".htaccess" para tradução das URLs do site e o arquivo "index.php", o qual tem a função de identificar e incluir ("include") os módulos que implementam a navegação do site e do webservice.

<br>
###Subpasta CSS
A pasta CSS contém os arquivos de folhas de estilos, CSS resets e normalizadores de prefixos.

<br>
### Subpasta IMG
A pasta IMG contém os arquivos de imagens utilizadas pela aplicação, tais como ícones, banners e backgrounds.

<br>
### Subpasta MOD
A pasta MOD contém os scripts que implementam o servido web do projeto. A seguir, uma breve descrição de cada módulo:

* **access.php:**
Esse script contém executa o acesso ao banco de dados (login), verifica e carrega os parâmetros contidos na tabela "control". Caso a tabela "control" esteja vazia, o sistema carrega o script "dbload.php", para realizar a carga inicial do bando de dados.

* **dbload.php:**
Script que faz a inicialização das tabelas do banco de dados, cria as chaves RSA do sistema, usuário "admin", etc. Esse script é executado uma única vez, quando o sistema identifica que não há registros na tabela "control" (veja script "access.php").

* **config.php:**
Script que controla as variáveis de seções, verificação de usuários ativos e identificação agentes (navegador).

* **functions.php:**
Script que contém as funções de uso geral do servidor, tais como função para geração de chaves RSA, geração de identificadores (IDs), criptografia, entre outros.

* **admin.php:**
Script de gerenciamento do site, utilizado pelo usuário "admin".

* **login.php e logout.php:**
Scripts que implementam as telas de login e logout do sistema.

* **head.php e tail.php:**
Scripts que contém os cabeçalhos das páginas web (head, body), menus superiores e inferiores.

* **home.php:**
Script que implementa a página principal do site.

* **signup.php e signup_conf.php:**
Scripts que implementam o registro de novos usuários.

* **rescue.php e rescue_conf.php:**
Scrips que implementam o serviço de recuperação de senhas.






chndowk.php
chnedit.php
chnexcl.php	Added files via upload	27 days ago
chnnewk.php	Added files via upload	27 days ago
chns.php	Added files via upload	27 days ago
chnsend.php	Added files via upload	27 days ago
chnswap.php	Added files via upload	27 days ago
chntown.php	Added files via upload	27 days ago
chntown_conf.php	Added files via upload	27 days ago
chnupld.php	Added files via upload	27 days ago

contact.php	Added files via upload	27 days ago
devedit.php	Added files via upload	2 days ago
devexcl.php	Added files via upload	27 days ago
devs.php	Added files via upload	27 days ago
devureg.php	Added files via upload	27 days ago

fzup.java	Added files via upload	27 days ago
fzup.php	Added files via upload	27 days ago
help.php	Added files via upload	9 days ago
help_aa.php	Added files via upload	18 days ago
help_ap.php	Added files via upload	9 days ago
help_cs.php	Added files via upload	18 days ago
help_in.php	Added files via upload	27 days ago
help_rs.php	Added files via upload	18 days ago
help_sm.php	Added files via upload	16 days ago
help_tu.php	Added files via upload	18 days ago
help_us.php	Added files via upload	18 days ago
intexcl.php	Added files via upload	2 days ago
ints.php	Added files via upload	27 days ago
intstamp.php	Added files via upload	27 days ago

profile.php	Added files via upload	2 days ago

wschannel.php	Added files via upload	18 days ago
wsdevice.php