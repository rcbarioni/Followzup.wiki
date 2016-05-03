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
A pasta MOD contém os scripts que implementam o servidor web do projeto. A seguir, uma breve descrição de cada módulo:

* **access.php:**
Esse script executa o acesso ao banco de dados (login), verifica e carrega os parâmetros contidos na tabela "control". Caso a tabela "control" esteja vazia, o sistema carrega o script "dbload.php", para realizar a carga inicial do banco de dados.

* **dbload.php:**
Script que faz a inicialização das tabelas do banco de dados, cria as chaves RSA do sistema, usuário "admin", etc. Esse script é executado uma única vez, quando o sistema identifica que não há registros na tabela "control" (veja script "access.php").

* **config.php:**
Script que controla as variáveis de seções, verificação de usuários ativos e identificação agentes (navegador).

* **functions.php:**
Script que contém as funções de uso geral do servidor, tais como função para geração de chaves RSA, geração de identificadores (IDs), criptografia, entre outros.

* **admin.php:**
Script de gerenciamento do site, exclusivo para o usuário "admin".

* **login.php** e **logout.php:**
Scripts que implementam as telas de login e logout do sistema.

* **head.php** e **tail.php:**
Scripts que contém os cabeçalhos das páginas web (head, body), menus superiores e inferiores.

* **home.php:**
Script que implementa a página principal do site.

* **signup.php** e **signup_conf.php:**
Scripts que implementam o registro e a confirmação de novos usuários.

* **rescue.php** e **rescue_conf.php:**
Scrips que implementam as atividade des solicitação e confirmação de recuperação de senhas.

* **profile.php:**
Script que implementa atividade de atualização do perfil (nome, senha)

* **help[...].php:**
Scripts que implementam as telas de ajuda.

* **contact.php:**
Script que implementa o formulário de contato.

* **chn[...].php:**
Scripts que implementam as funções de gerenciamento de canais de informações, tais como: criação, alteração, upload de ícones, download de APIs, enter outros.

* **dev[...].php:**
Scripts que implementam as funções de gerenciamento de dispositivos móveis, tais como: criação, edição e exclusão.

* **int[...].php:**
Scripts que implementam as funções de gestão de interfaces. Essa funcionalidade é de uso privativo do usuário "admin".

* **fzup.java** e **fzup.php:**
Scripts "modelos" das APIs PHP e JAVA, utilizados no processo de download das APIs.

* **wschannel.php** e **wsdevice.php:**
Scripts que implementam o webservice, para atendimento das solicitações dos canais de informações (wschannel.php) e dos dispositivos móveis (wsdevice.php).