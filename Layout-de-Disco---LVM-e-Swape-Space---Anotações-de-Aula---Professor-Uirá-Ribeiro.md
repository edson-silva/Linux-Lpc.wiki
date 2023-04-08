Pontos da Aula:

Logial Volume Manager
Conceito de Volumes de Disco
Principais Comandos LVM

LVM

O LVM possibilita ampliar o sistema de arquivos que tradicionalmente é visto como um conjunto de discos físicos e partições.

Seu objetivo é permitir uma flexibilidade grande para o administrador no gerenciamento dos discos.

Os dois primeiros conceitos de LVM é o conceito de Volume Físico e Grupo. 

Primeiro lugar o volume físico pode ser um hardware como um disco ou até mesmo um disco virtual. Que é o caso das máquinas virtuais. Então este volume físico pode ser um disco inteiro ou pode ser uma partição dentro de um disco físico. O que importante saber é que a partição de boot não pode ser LVM com ext2, ou ext3 ou até ext4. Uma partição tipo linux para dar carga no sistema operacional. Porque na partição de boot fica a imagem do kernel e o LVM é um recurso do kernel. Então enquanto o kernel não estiver completamente carregado ele não inicia o serviço de gerenciamento de discos do LVM. Por isso que a partição de boot precisa ser colocada a parte. Separado do LVM.
A partição raiz e qualuer outra partição da hierarquia do diretório linux pode ser no LVM menos o /boot.

Nós podemos ter um exemplo com volumes físicos com 9.1 GB e em um dos discos separa-se o /boot com 75 MB. Teremos então 9,1 GB x 3 - 75 MB do /boot.

O outro conceito importante é o de Volume Group. Você pode pegar vários discos em um determinado volume. Na realidade isto é uma abstração dentro deste volume. 

Uma vez que foi criado um volume group de 3 x 9,1 GB tirando 75 MB do /boot. Deste volume group podem ser criados vários volumes lógicos. Ou um só, dependendo da forma como se quer fazer esta configruação. Então o volume lógico vai funcionar como as partições antigas. 

Se vocẽ não desejar utilizar todo o disco como o LVM, você pode usar o fdisk para criar uma ou mais partições "8e Linux LVM".

 1. Inicializando volumes Físicos

Para inicializar volumes físicos de discos inteiros o comando é:

# pvcreate /dev/sdb  -> physical colume "/dev/sdv" suscessfully created

# pvcreate /dev/sdc -> physical volume "/dev/sdc" sucessfully created

Criando um volume group

Depois de inicializadas, é preciso criar um grupo de voulme com os discos com o comando vgcreate:

#vgcreate meuvolume /dev/sdb /dev/sdc

Volume group "meuvolume" sucessfully created


3. Ativando um volume group:

Após criar o volume group, é necessário ativá-lo com o comando vgchange:

#vgchange -a -y meuvolume
O logical volume(s) in volume group "meuvolume" now active

Após o reboot do sistema é necessário ativar o volume group novamente.


Depois de criar o volume group que congega os volumes físicos, está na hora de criar os volumes lógicos:

O comando lvcreate cria volumes lógicos. Vamos criar um volume lógico de 1GB chamado logico1 no volume meu volume:

# lvcreate -L 1000 -n logico1 meuvolume

logical volume "logico'" created


Uma vez criado o volume lógico você tem que ativá-lo. 

Ativando o volume lógico:

O comando lvchange ativa / desativa o volume lógico para uso:

Ativar:

# lvchange -a y /dev/meuvolume/logico1


Agora que o volume lógico esta criado ele se comporta igual qualquer tipo de partição que você conheça.

Agora você terá que formatar este volume lógico:

Qualquer sistema de arquivos pode ser usado para formatar o volume lógico:

#mkfs.ext4 /dev/meuvolume/logico1

filesystem label=
OS type: Linux
(...)
Writing superblocks and fylesistem
accounting information: done

7. Montando

Depois de formatar o volume lógico, é necessário monta-lo.

# mount /dev/meuvolume/logico1 /dados

Após esses dados o volume lógico estará pronto para uso.

Como exemplo, podemos verificar com o comando:

# cat /proc/partitions

# pvcreate /dev/sdb


Eu posso ter varios volumes lógicos dentro do meu volume físico.






