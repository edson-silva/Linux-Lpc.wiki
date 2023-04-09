Emulação de um tipo de computador.

Opera Baseado na arquitetura e funções de um computador real.
Pode envolver software, hardware  ou ambos.
Permite instalar um sistema operacional em outro sistema operacional.
Ambos compartilham o mesmo hardware
A máquina virtual fica isolada do hardware e se comunica com ele através do hypervisor.

Full - o sistema operacional convidado não sabe que é uma virtual machine.

Paravirtualização - o sistema operacional convidado sabe que é uma má´quina virtual e e usa drivers apropriados (geralmente com performance melhor)


As máquinas virtuais podem ser clonadas ou virarem templates, que facilita muito a criação de novos sistemas convidados.

No linux, é necessário criar um novo D-Bus ID, através do comando dbus-uuidgen

As máquinas virtuais podem ser provisionadas em provedores de cloud computing

Geralmente usam o cloud-init para gerar:

- novas chaves ssh
- locale do sistema
- hostname
- pontos de montagem
- realizar outras configurações

Containers:

- Isola os pacotes, bibliotecas e aplicações.
- Roda no Kernel existente
- Isola o ambiente do container do ambiente do host
- Possibilita criar uma arquitetura de micro-serviços
- Muito fácil de criar containers
- Os containeres são executados de forma rápida e podem ser parados e reinicidados e trocados em segundos.



