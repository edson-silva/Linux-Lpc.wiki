Trabalhando com o Shell

Pontos da Aula: 
- Trabalhar com o Shell
- Scripts de carga do shell
- Ver os comandos echo, env, export, pwd, set, unset, man, uname e.bash_history

A definição de qual shell vai ser utilizado é no momento do login do usuário. Iso fica no arquivo etc/passwd . No passwd nós temos uma lista de usuários, este arquivo é separado em colunas, nos temos o login do usuário, uma antiga senha,Id do usuário, ID do grupo, e por último o /bin/bash que vai definir qual o shell que vai ser logado no sistema. 

O /usr/sbin/nologin -> são falso shells. Quando se coloca isto não quer que este usuário log no sistema. 

É importante também saber qual a sequência de scripts durante a carga no sistema. Qual o sistema é carragado ele vai olhar principalmente o vi/etc/profile. Este arquivo profile ele vai definir algumas variáveis, ele vai definir os parâmetros. Isto muda, porque em cada definição vai existir um profile diferente. Cada profile vai ter uma sequência, vai ter um script diferente. E ai este arquivo não deve ser editado, ele define todo o ambiente do sistema. 

O etc/profile ele costuma ler o profile.d 

Aqui temos alguns outros scripts que vão ser executados. Ele procura o profile.d 

É importante dizer que tudo que esta dentro do profile, são configurações globais. Se nós olharmos o ç ele entra para localizar, para a máquina ficar bem aportuguesada. 

Tudo que for configurado no profile, irá atingir todos os usuários do sistema.




 