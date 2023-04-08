Pontos da Aula:

sistema de Boot Grub Legacy
Estágios de Boot
Diretórios de Boot
Diretório /boot/grub
menu.lst ou grub.conf

Os gerenciadores de boot ou de partida são programas que são usados para dar carga ao sistema operacional.
O Grub pode ser usado para carregar o Kernel do Linux ou até mesmo a escolho de um outro sistema operacional.
Ele é flexível, funcional e poderoso, podendo carregar sistemas operacionais como o Windows, Linux, GNU Hurd e BSD.

O Grub é tão poderoso e flexível que também permite buscar imagens do Kernel pela rede, por cabos seriais, suporta discos rígidos, ide, scsi ou ssd e tem interface voltada para linha de comando ou menus.

Suporta sistemas sem discos e terminais remotos. 

Vamos relembrar no processo de boot:

   Primeiro a máquina inicia e a bios EFI toma o controle, testa o hardware e a bios tenta localizar o MBR (Master Boot Record) no setor 0. Uma vez localizado isto o bootloader assume o boot loader indica onde esta o gerenciador de boot que pode ser o GRUB, ai o GRUB toma o controle, ele pode ou não acionar o menu para o usuário aí o GRUB tem dois estágios o estágio 1 e 2. Depois do estágio 2 ele começa a ler uma partição do disco chamada initrd, que na realidade é um RAM disc e ele faz um trabalho ṕara começar a ler o Kernel. Então ele carrega o kernel para a memória, ele carrega os módulos do kernel. Na hora que o kernel termina de carregar e montar as demais partições ele sob o systemd, que é o processo 1 PID1. Este cara vai ser o pai de todos os processos. Embaixo dele podemos ter o sistema de login e também o shell que pode ser o bash.

é importante salientar que no GRUB1 não há distinção entre os discos. Tudo para o GRUB é (hdx,y). Ele sempre começa com zero. 

Linux                   Grub1                 Windows
/dev/hda1               (hd0,0)                   C:
/dev/hda2               (hd0,1)                   D:
/dev/hda5               (hd0,4)                   E:
/dev/hdb1               (hd1,0)                   F:

Verificar comando:

# cd /boot  -> neste diretório esta a sequência de boot do sistema.

Podemos também verificar o diretório:


# cd /boot/grub  ->








