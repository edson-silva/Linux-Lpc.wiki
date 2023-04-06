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

* A ativação via socket 



