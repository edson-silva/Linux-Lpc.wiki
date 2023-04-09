Pacotes REDHAT

O gerenciador de pacotes RedHat realiza de forma simples a instalação, manutenção e remoção de pacotes de software. Cada pacote rpm contém programas binários, arquivos de configuração, documentação e informações de como eles devem ser instalados e suas dependências. 

Os pacotes rpm seguem a seguinte nomenclatura:

package -      1.0 -          2 .            i386 .          rpm
(pacote)     (versão)   (distribuição)    Arquitetura

YUM
O YUM é um acrônimo para yellow dog Updater, Modified. É uma ferramenta utilizada para gerenciar a instalação e remoção de pacotes em distribuições Linux, que utilizam o sistema RPM.

É um gerenciador de pacotes de arquivos similar ao APT-GET que lida automaticamente com dependências computando-as e resolvendo o que deve ser feito para trata-las. Ele possui um arquivo de configuração que especifica quais os repositórios que o YUM deve utulizar para procurar e baixar pacotes RPM.

# yum list  -> para descobrir os pacotes

# yum list | grep httpd

# yum whatprovides ab

# sudo yum install -> baixa o nome do pacote

os reposítórios do yum ficam no:

# in /etc/yum.repos.d


Todas as vezes que faz o update ele baixa a lista de repositórios e faz a atualização. Por isso, é preciso fazer o reboot para atualizar.  

 
RPM -> 

ver man rpm 

O RPM é um comando base para instalar e desinstalar, porém o YUM vem substituir o RPM e vem sendo pouco utilizado.







