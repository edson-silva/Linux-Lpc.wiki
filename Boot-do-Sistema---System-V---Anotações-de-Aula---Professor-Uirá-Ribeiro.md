No Linux existem 3 tipos de sistema de carga de processos:

- System V( vem do Unix - pouco usado)
- Systemd (Usado por 99% das Distros)
- Upstart (Nem o Ubuntu usa mais)

O systemd é amplamente utilizado, usado por 99% das distriuições. 


Carga do Sistema

O sistema é ligado.
A Bios/EFI assume o controle, reconhece e testa o hardware.
A Bios procura por discos, e procura nos discos "o setor de boot"
O setor de boot ou MBR (apenas 512 bytes) aponta no disco onde fica o Gerenciador de Boot
O Gerenciador de boot assume o controle.

Logo que o gerenciador de boot é carregado, o usuário pode ou não escolher qual o sistema será carregado ou informar parâmetros para o kernel, ou mesmo escolher entre versões de kernel disponíveis.

Então o kernel é executado.
Os dispositivos são inicializados, móduloes do kernel são carregados e o disco de RAM (initrd) é carregado.

Depois da carga initrd a partição de root é montada.
O programa "init" é executado e ganha o PID1
Então o arquivo /etc/inittab é carregado e informa qual será o runlevel que será executado.
A partição de root é verificada
Demais partições (se existirem) são montadas
Dispositivos de rede são habilitados.

Logo depois o init começa a executar os scripts do runlevel padrão em ordem numérica
As sessões de terminal TTY são carregadas
O sistema de prompt login é carregado no terminal, indicando que o sistema está pronto para uso.

Runlevels

Durante o processo de boot o linux executa diversos ṕrocessos em uma ordem programada chamada de "nível de execução" ou Runlevels.

Este nível de execução vai determinar quais os serviços serão executados durante a carga.

Existem 7 níveis de Runlevels no sistema:

0 Desliga o sistema (HALT)
1 Mono Usuário (single user)
2 Multi-usuário sem rede
3 Multi-usuário com rede, sem interface gráfica
4 Não utilizado
5 Modo multi-usuário com x11
6 Reboot

O 0 é utilizado para desligar o sistema. No nível 1 temos os multiusuário.

No sistem 5 o administrador do sistema pode a qualquer momento alterar o nível de execução através do comando init seguido do número do runlevel desejado.

# init 5
# telinit 6

O comando telinit é um link para o init. Os dois são idênticos.


Quais os processos serão executados em cada runlevel?

Os scripts de cada runlevel estão nos diretórios de cada runlevel:

/etc/rc.d<n>  ou
/etc/rc.d/init.d/rc<n>.d

Onde <n> pode variar de 0 a 6, correspondendo aos runlevels

E o número pode variar de 0 a 6 correspondendo aos runlevels. E dentro destes diretórios nós temos os scripts numerados que irão colocar sequência de programa que serão executados quando o linux entra em determinado rum level. 


Sequência de Carga:

Ainda existem no system V alguns scripts especiais:

/etc/rc.d/rc.sysinit  (Executado pelo init)
/etc/rc.d/rc.local    (Usado pelo Administrador)
/etc/rc.d/rc           Utilizado para transição


/etc/init.d/rc<n>.d    (Diversos Scripts)



/etc/rc.d/rc.sysinit  (Executado pelo init)  -> Este executado é executado durante a carta do sistema. Antes de executar qualquer nível de runlevel

/etc/rc.d/rc.local    (Usado pelo Administrador)  -> É um arquivo que pode ser utilizado pelo administrador da máquina para colocar um script, uma variável ambiental, ou seja, alguma coisa que ele queira colocar durante a carga do sistema. 


/etc/rc.d/rc   -> Este arquivo pode existir ou não e é colocado entre as transições de runlevel

/etc/init.d/rc<n>.d -> podem existir diversos scripts numerados que vão executar nesta ordem. Quando a máquina entra em um determinado runlevel. 


Definindo o Runlevel Padrão

Outro comando do system V é o comando runlevel. Ele é utilizado para saber qual o runlevel esta em execução através do comando runlevel.

Este comando retorna o nível de execução anterior e o nível de execução atual. 

Se você quer saber se a máquina esta executando um nível 3 ou 5 que são os mais comuns é só dar um comando runlevel. E ele vai lhe mostrar qual o nível de execução está em execução naquele momento. 

Definindo o Runlevel padrão

O arquivo que define qual é o runlevel que o sistema assumirá durante a carga é o /etc/inittab. Neste arquivo procure a linha:

id:n:initdefault

Onde o n definirá o runlevel pelo seu número de 0 a 6.

Nunca use 0 ou 6.


Os scripts de inicialização do Runlevels estão no diretório /etc/init.d

Neste diretório /etc e subdiretório init.d nós podemos ver vários scripts de inicialização do runlevel. Podemos ver vários scripts de carga do sistema  e nós temos os rc0.d rc1.d rc2.d ( ou seja, os níveis de runlevel). Por exemplo, no rc3.d nós temos vários links simbólicos. os começados com S. são os scripts que são utilizados para estartar os processos. E com k quais os scripts que vão ser executados para parar o runlevel. O número indica a posição, ou seja, quando ele vai executar os scripts.  






















