System V init Daemon

    O sistema de carga dos processos no UNIX foi herdado pelo Linux, que recebeu o nome do System V init Daemon ou simplesmente init.

     Sua função básica é carregar os serviços e processos de carga do sistema. No entanto, esse sistema tem várias limitações. E assim, a indústria criou um novo processo de carga de serviços, chamada de systemd.

As principais desvantagens do System V são:

* Monitoramento dos serviços (daemons) em execução é limitado, gerando processos zombies.
* O reinicio de serviços problemático
* É lento, pois executa os scripts de forma sequencial.

Muitas vezes o system V gerava o que chamavamos de processos zumbi.  O reinicio dos serviços também as vezes era problemático. Isto foi resolvido com o systemD.

Novo Sistema Systemd:

Sua principais vantagens são: 

* A carga do sistema de forma mais rápida, executando os serviços e processos em paralelo.

* Monitoramento dos processos em execução melhorado. 

Entre as novidades do systemd, ele permite:

* A atiavação via socket e bus (executa os serviços sob demanda).

* A ativação via socket e bus (executa os serviços sob demanda)
* Melhor paralelização dos processos.
* Uso de cgroups (control groups) ao invés de PIDS
* Suporta criação de imagens de estado de memória para salvar e restaurar estados de execução.
* O sistema de controle de grupos permite que o systemd supervisione os processos, de forma a garantir que quando o serviço é parado, todos os processos filhos, netos e bisnetos, etc também sejam parados. 
* Tempo de carga do sistema menor.


Carga do Sistema

* O sistema é ligado
* A Bios/EFI assume o controle, reconhece e testa o hardware.
* A Bios procura por discos, e procura nos discos o "setor de boot".
* O setor de boot ou MBR (apenas 512 bytes) aponta no disco onde fica o Gerenciador de Boot assume o controle.

   Então o usuário pode ou não escolher qual o sistema operacional será carregado ou informar parâmetros para o Kernel, ou mesmo escolher entre versões de kernel disponíveis.
 
    Então o Kernel é executado. Os dispositivos são inicializados, módulos do kernel são carregados e o disco de RAM (initrd) é carregado. Até aqui os processos são iguais o system V.

     Depois que o Kernel é carregado, a particção de root é montada. Systemd é carregado. O "run target" padrão é executado, junto com os módulos.
      A partição de root é verificada. Demais partições (xe existirem) são montadas. Dispositivos de rede são habilitados. E agora o systemd vai procurar pelo "run target" padrão. O run target padrão é executado junto com os módulos desse target. E aí a partição de root é verificada. E as demais partições se existirem são montadas e os dispositivos de rede são habilitados. 

         E finalizando o processo de carga o systemd indica o runlevel apropriado indicado pelo run target.  O sistema de prompt de login é carregado no terminal, indicando que o sistema está pronto para uso. 
 
         O processo é quase similar ao system V. Mas o systemd trabalha com targets e serviços. E ai seu funcionamento interno permite que os diversos serviços e componentes da carga do sistema sejam executados de forma paralela e não sequencial igual no systemV, com isto o sistema tem uma carga mais rápida do que um sistema com systemV.


O systemd fala em targets ao invés de runlevels

Ao invés de Runlevels, o systemd fala em run targets, que são parecidos com o SystemV:

* 0 - poweroff.target (shutdown)
* 1 - rescue.target (single user)
* 2 - multi-user.target (com rede, sem x11)
* 3 - multi-user.target (com rede, sem x11)
* 4 - multi-user.target (com rede, sem x11)
* 5 -graphical.target (com rede, com x11)
* 5 - reboot.target (Reboot)

Para o exame o systemd tem dois diretórios importantes:

/etc/systemd/system/
/lib/systemd/system/ ou
/usr/lib/systemd/system


Upstart

O upstart é o substituto do init criado pelo Ubuntu em 2006
Sua função é substituir o processo de init durante a carga dos serviços no boot e na execução dos processos.
Foi criado usando a biblioteca NIH Utility Library que é bem leve e rápida.
Tem melhorias consideráveis e relação ao init, mas não é tão robusto quanto o systemd
Foi descontinuado em 2014





     

 









