Gerenciamento de Pacotes Debian

Pontos da aula:

O que é um pacote de software.
Sobre os Pacotes Debian
Nomeclatura dos Pacotes
Dpkg
apt-get
apt-cache
Repositorios
Aptitue

O que é um pacote de Software?

Um pacote em poucas palavras é um arquivo que contém as informações necessárias para que o gerenciador de pacotes possa instalar, manter e remover os programas como também os demais arquivos necessários de um determinado aplicativo.

O gerenciamento de pacotes é uma excelente maneira de distribuir, isntalar e desinstalar software.

Pacotes Debian

O sistema DEbian de gerenciamento de pacotes facilita a instalação e remoção de software, e também possibilita a atualização do sistema sem necessidade de reinstalação. 

As ferramentas do gerenciador de pacotes possibilitam ao administrador de um sistema Debian o controle completo dos softwares instalados, uncluindo a habilidade de instalar um simples pacote ou automaticamente atualizar todo os sistema operacional.


Os nomes dos pacotes Debian seguem o seguinte padrão: 

foo_VVV-RRR_AAA.deb

foo -> nome
VVV -> Versão
RRR -> Arquitetura
deb

Quando se fala em instalar pacotes o comando mais utilizado é o apt-get

ver em man apt-get

o comando é ex:   

# apt-get install http

Um outro comando é o aptitude -> que é uma ferramenta gráfica para facilitar o gerenciamento de pacotes. 


Trabalhando com Repositórios:

O gerenciamento de repositórios no debian ficam no /etc/apt

# cd /etc/pat -> neste diretório ficam os endereços dos repositórios.

Um dos mais importantes é o source.list -> este arquivo contém uma lista dos repositórios oficiais desta instalação. 

se ocpiar e colar estes endereços no browser vai abrir o repositório para você.

você pode colocar ou retirar estes repositórios. O mais indicado é você fazer isto no source.list e ali dentro você pode








