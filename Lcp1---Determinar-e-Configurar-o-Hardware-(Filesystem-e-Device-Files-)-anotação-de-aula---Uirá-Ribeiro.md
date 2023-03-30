Arquitetura de Hardware

Vamos saber como funciona a arquitetura de Hardware no Linux
A abstração de Hardware: Hal, dbus e udev.
/prov
/sys
/dev

Este topico Aborda o conhecimento de arquitetura de hardware de um PC e principalmente como o Linux lida com o hardware.
Você irá aprender quais são as camadas de software que reconhecem e abstraem o hardware para o usuário. 

A BIOS (BASIC INPUT OUTPUT SYSTEM) é um software especial gravado em memória flash situada na placa-mãe do computador. Este software é responsável por realizar todos os testes de hardware e reconhecer os dispositivos ligados à placa-mãe. Além de testar a memória e reconhecer os discos, ela é reponsável por manter o registro de hora e data. 

Na maioria dos cados os dispositivos são reconhecidos automaticamente pela Bios.

Os mais antigos podem requerer uma configuração manual.Que pode ser feita na própria placa do dispositivo. Para que tudo esteja funcionando corretamente é necessário que os dispositivos estejam alocando recursos do computador. 

Estes recursos podem ser portas de entrada e saída, requisições de interrupção (IRQ) e acesso direto a memória (DMA). 

EFI

Desde 2011 os fabricantes de hardware estão instalando um novo tipo de software nas placas-mãe chamado de Extensible Firmaware Interface(EFI) ou Unified EFI (UEFI). Esse novo software tem pequenas diferenças na carga do sistema operacional em relação as Bios.

HAL

Também conhecido como Hardware abstration layer ou Camada de Abstração de Hardware. Ele distancia os detalhes de hardware do usuário.

Exemplo: Uma placa de rede será conhecida simplesmente por eth0.

Uma abstração, ela distancia os detalhes de funcionamento de um Hardware para o usuário. Por exemplo, uma placa de rede vai ser reconhecida simplesmente como eth0.

D-Bus 

D-Bus é um sistema de mensagens que simplifica a troca de informação entre as aplicações. D-Bus também provê um serviço para detectar eventos de hardware (como novo hardware detectados o impressora sem papel).

UDEV

O UDEV é uma implementação de software que suporta os dispositivos de hardware conectados e provê um disretório especial chamado /dev/

Todos os dispositivos conectados terão um arquivo em /dev (ex. Pendrive em /dev/sdb2)

O diretório /dev é uma abstração que facilita o uso dos dispositivos conectados.

Este sistema de arquivo especial /dev/ possibilita chamar eventos de sistema (como obter informações sobre um dispositivo ou como montar um HD).

O UDEV também possibilita aplicação de regras (ex: quando você conectar um pendrive, suas fotos no /home serão copiados de forma automática para o /dev/sdb1 ou /dev/meubackup.

Outro diretório é o /dev  que é montado pelo UDEV (o UDEV é um serviço do linux que vai manter as abstrações) para poder colocar para o usuário de forma simples. Com todas as informações com os dispositivos conectatos. 

O /dev contém todos os dispositivos que são conectados. Pode-se ter a placa de rede, o TTY. Pode-se ter os discos, os dispositivos USB. Uma placa de som externa, um microfone externo. Todos são detectados pelo UDEV. Ele vai abstrair, ele vai criar de forma fácil o dispositivo que foi criado. 

Sysfs

O diretório /sys é onde o HAL mantém uma base de dados de tudo que é conectado no sistema. Neste diretório /sys existem vários diretórios: block, bus, class, dev, devices, module, power. 

O /sys tem todas as informações de todas as informações dos hardwares conectados no linux disponíveis para os usuários e tambem para aplicativos. 

O diretório /sys ten todas estas informações de hardware. 

Procfs

O diretório /proc é onde o kernel guarda suas configurações e propriedades. Este diretório é criado na memória e seus arquivos são acessíveis e vários tem acesso de escrita. 

Vários arquivos no /proc tem informações importantes sobre o sistema, como:

.CPU
.Memória
.Dispositivos montados
.Módulos Kernel
.Configurações de rede 
.Informações sobre os processos
.etc

O kernel coloca um monte de informações disponíveis para os usuários e na realidade disponíveis para vários utilitários e aplicativos através do /proc

Ferramentas de Hardware

Atualmente, devido ao seu Kernel robusto, bem como disseminação do Linux como sistema operacional, o reconhecimento, instalação e utilização de hardware no Linux se tornou muito transparente, bem no estilo "plug and play".

Mesmo assim, o Linux dispõe de ferramentas que auxiliam no trabalho de lidar com o hardware.


Lspci

Um dos primeiros comandos para lidar com o Hardware é o comando Lspci que poderá ser útil para identificar o fabricante e o modelo dos dispositivos PCI

O comando LSpci é importante para identificar o fabricante e o modelo do dispositivo pci conectado ao computador.  Ele mostra o fabricante, tipo, modelo. Traz informações sobre os sistemas dispositivos conectados à máquina. 

Módulos do Kernel

Módulos de Kernel são "pedaços de software" que podem ser incorporados ao sistema operacional, especificamente no "espaço do kernel".

O espaço do kernel é uma abstração para dizer que é uma parte do programa do sistema de operação ao qual o usuário e programas não tem acesso direto. 

Esses espaços de software podem ser compilados diretamente no Kernel ou podem ser compilados como Módulos que podem ser carregados sob demanda.

Tenha em mente que: um módulo do kernel precisa ser compilado para aquele kernel específico. Qualquer alteração em versão do kernel precisam ser compilados também os módulos. 

Módulos do Kernel

    Geralmente os módulos habilitam alguma nova funcionalidade, como por exemplo:

     Um driver de algum hardware, como uma placa SCSI, ou placa de vídeo. 
     Um sistema de arquivos como NTFS do windows, ou FAT
     Módulo para gerenciamento de máquina virtual como KVM
     Módulo de criptografia para discos.
     Módulo de Firewall, como IP Tables.

     Geralmente os módulos ficam no diretório:

     /lib/modules/versão-do-kernel

O linux tem uma série de comandos para lidar com módulos:

    lsmod - O comando lsmod pode ser usado para listar os módulos que estão carregados na memória. Dependendo da distribuição esta lista pode ser pequena ou grande. 






 


