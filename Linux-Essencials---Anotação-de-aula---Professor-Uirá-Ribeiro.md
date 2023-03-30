Anotações de Aula - 

O comando mais utilizado para instalar os pacotes é o apt-get
Comandos:  upgrade, update (lista de novos pacotes) , install (para instalar) , remove (para remover)

Para instalar apache: apt-get install apache2
baixa todos os arquivos do apache, desempacota e instala todos os arquivos do apache. Ele também cria e prepara uma 


Arquitetura de Hardware:

Este topico aborda o conhecimento de arquitetura de hardware de um PC principalmente como o Linux lida com o hardware. Você irá aprender quais são as camadas de software que reconhecem e abstraem o hardware para o usuario. 

O primeiro componente que iremos falar e a Bios (Basic Input Output System) que é um software especial gravado em memória flash situada na placa mãe do computador. Este software é responsavel por realizar todos os teste de hardware e reconhecer os dispositivos ligados a placa mae. Além de testar a memoria e reconhecer os discos, ela e responsavel por manter o registro de hora e data. Na maioria dos cados os dispositivos são reconhecidos automaticamente pela bios. Os mais antigos podem requerer uma configuracao manual. Na maioria dos casos a bios reconhece automaticamente os dispositivos. 





Para que tudo esteja funcionando corretamente, é necessário que os dispositvos estejam alocando recursos do computador. Estes recursos podem ser portas de entrada e saída, requisições de interrupcao(IRQ) e acesso direto a memória (DMA).

Desde 2011 os fabricantes de hardware estão instalando um novo tipo de software nas placas-maes chamado Estensible Firmaware Interface (EFI) ou Unified EF|I (UEFI). Esse novo software tem pequenas diferenas na carga do sistema operacional em relacão a bios. 

O D-Bus é um sistema de mensagens que simplifica a troca de informacao entre as aplicações. D-bus também provê um serviço para detectar eventos de hardware detectado ou impressora sem papel. O udev é a implementacao de software que suporta os dispositivos e provê um diretorio especial chamado /dev/

Todos os dispositivos conectados terão um arquivo em /dev (ex: Pendrive em /dev/sdb2)

O diretorio /dev é uma abstracao que facilita o uso dos dispositivos conectados. Todos os dispositivos conectados terão um arquivo conectado. Vai conter um arquivo que vai referenciar aos dispositivos que foram conectados. Todos os dispositivos conectados terão um arquivo em /dev. O diretorio /dev e uma abstracao, ele serve para facilitar o uso dos dispositivos conectados. Na realidade este diretorio.

Este sistema de arquivo especial /dev/ possibilita chamar eventos de sistema (como obter informações sobre um dispositivo ou como montar um HD). O Udev também possibilita aplicacao de regras (ex: quando você conectar um penderive, suas fotos no /home serão copiadas de forma automatica para /dev/sdb1 ou /dev/meubackup.

Outro diretório muito importante e o /dev que não existe, ele é montado em memória e é montado pelo /edv e vai manter as abstraçoes para facilitar o usuário em relação aos dispositivos conectados. Eu posso montar utilizando mount/dev/sda1  posso montar no diretorio mnt. Ele permite que eu abstraia, ou seja, possa utilizar de forma fácil. Tudo que eu tenho de dispositivo conectado esta la no /dev. Pode-se ligar uma camera externa, um microfone interno. Ele vai abstrair, ele vai criar um arquivo para que se possa utilizar de forma fácil os dispositivos. 

Um segundo diretorio importante para se saber é o /sys. O /sys é onde o HAL mantém uma base de dados de tudo que é conectado no sistema. É um diretorio em memória, ou seja, ele não existe fisicamente no disco. É um diretório especial que tem informação sobre todos os diversos dispositivos conectaos no sistema. Ali nós temos o dispositivo block, bus, class, dev, devices, firmware, fs, hypervisor, Kernel, module, power. Vamos falar um pouco de cada um desses siretorios. O /sys tem as informações de todos os aplicativos conectados ao sistema disponíveis ao usuario. Nós temos aqui dentro do Vda informações sobre os vários dispositvos conectados. Nós temos informações sobre o tamanho do dispositivo, de energia, informações do tipo de cache, to /devse tem bad blocks, alinhamentos, etc. No bus nos temps toda as informações sobre PCI e USB. Por exemplo, dentro de USB nós temos os dispositivos, os drives, os eventos. 

O terceiro diretorio é o /proc ou procfs (proc file system). É onde o Kernel guarda suas configuracações e propriedade. Este diretorio é criado na memória e seus arquivos sao acessíveis e vários tem acesso de escrita. Significa que se você alterar o conteudo de um arquivo la no /proc isto interfere diretamente na configuracão e como este Kernel vai passar a funcionar de acordo com a sua configuracao. Por exemplo, você quer aplicar uma regra de firewall, você pode ir direto em uma em em arquivo no /proc e alterar as configurações de firewall e isto tem funcionamento imediato no Kernel. É lógico que náo é comum ficar calterando as configurações no /proc, geralmente são construidos utilitários para fazer estas alterações. Geralmente não se configura diretamente no /proc você pode utilizaro optables que é uma ferramente que vai utilizar estas regras, para que estas regras possam valer de forma imediata. Sendo assim, vários arquivos no /proc tem informações importantes no sistema tais como: CPU, Memória, Dispositivos montados, módulos de kernel, configurações de rede, informações sobre os processos. O kernel abstrai, coloca uma grande quantidade de informações para o usuario. eu tenho também grande quantidade de informações sobre entrada e saída. Tenho também informações sobre memória. É importante saber que todo programa que é executado no linux granha um PID e este número esta aqui no /proc ou /procfs. O /proc não somente serve para ver as informações, mas também para alterar as informações de como o Kernel Linux vai se comportar. O /proc não existe fisicamente no linux, mas ele é criado na memória. Vai criar um diretório com o numero do processo, com as informações sobre aquele processo. Ou quando você para ou carrega um novo processo, as informações são alteradas no /proc. 

Então quando você conecta um novo dispositivo ao seu computador a primeira coisa que acontece é: a bios fornece informações sobre o hardware conectado ao kernel. O Kernel detecta o hardware e carrega o "Device Driver" do hardware para a memória. O Kernel então exporta as informações sobre o dispositivo para o pseudo-fs (diretorio) /sys. Depois o udev cria um nó (arquivo) para referenciar esse hardware no pseudo-fs (diretoirio) /dev. Algumas informações sobre o dispositivo também podem ser disponibilizadas pelo kernel no pseudo-fs (diretorio) /proc. 

 Então quando você conecta um novo dispositivo ao seu computador: A bios fornecce informações sobre o hardware conectado ao kernel. O kernel detect o hardware e carrega o "Device Driver" do hardware para a memória. O kernel então exporta as informações sobre o dispositivo para o pseudo-fs (diretorio) /sys. Depois, o udev cria um nó (arquivo) para referenciar esse hardware no pseudo-fs (diretorio) /dev. Algumas informações sobre o dispositivo também podem ser disponibilizadas pelo kernel no pseudo-fs (diretorio) /proc. 

O kernel então detecta este hardware  e carrega o device driver e as informações de software e carrega na memoŕia para que as informações possam ser utilizado. O kernel então exporta as informações sobre aquele dispositivo para um pseudo file system ou seja um sistema de arquivos de mentirinha (porque ele não existe no disco - é montado na memória). Através de um diretório que é o /sys. Depois disso, o dev que é o sistema, ele cria um nó que na realidade pode ser um arquivo ou um diretório, para referenciar este hardware para ficar fácil para o usuário poder utilizar em seu pseudo file system. Na realidade montado em memória, por isso chama pseudo file system.  E algumas informações sobre os dispositivos também podem ser disponibilizadas no /proc. 

Anotações de Aula - Ferramentas de Hardware

Ferramentas de Hardware
Módulos do Kernel
Lidar com dispositivos USB
Comandos: Lspci, Isusb, Ismod e modprobe
Arquivos: ioprts, dma e interrupts e outros.

Atualmente, devido ao seu kernel robusto, bem como disseminação do Linux como sistema operacional, o reconhecimento, instalação e utilização de hardware no linux se tornou se tornou muito transparente, bem no estilo "plug and play". Mesmo assim, o linux dispõe de ferramentas que auxiliam no trabalho de lidar com o hardware.

Um dos primeiros comandos a lidar com o hardware é o Lspci. O comando lspci poderá ser útil para identificar o fabricante e o modelo de dispositivos PCI. O comando lspci vai trazer todos os modelos, fabricantes e informações sobre o Hardware. 

Módulos do Kernel são pedaços de software que podem ser incorporados ao sistema operacional especificamente no "espaço do kernel". O "espaço do kernel" é uma abstração para dizer que é uma parte do programa do sistema operação ao qual o usuário e programas não tem acesso direto. É o próprio espaço de memória que o Kernel reservou para ele de forma isolada do usuário e dos outros programas. Esses pedaços de software podem ser compilados diretamente no Kernel ou spodem ser compilados como "Módulos" que podem ser carregadfos sob demanda. Tenha em mente que: um módulo do quernel precisa ser compilado para aquele kernel específico. Qualquer alteração em versão do kernel precisam ser compilados também os módulos. 

Esses pedaços de software podem ser compilados diretamente no Kernel ou podem ser compilados como "Módulos" que podem ser carregados sob demanda. Tenha em mente que: um módulo do kernel precisa ser compilado para aquele kernel específico. Qualquer alteração em versão do kernel precisam ser compilados também os módulos. Para que este faça parte do kernel do sistema operacional ou podem ser compilados de forma separada, como pedaços que podem ser carregados sob demanda. Ou sob demanda podem ser carregados para que possam habilitar uma determinada função. Toda vez que instala um kernel novo instala os modulos para aquela versão. Vamos supor que se tem uma placa VGA para jogos, você baixou o código fonte e trocou a versão do kernel do linux, e preciso neste caso compilar este módulo desta placa VGA. Os módulos sempre acompnham o kernel, todas as vezes que se muda o kernel muda-se também os modulos. 

Geralmente os módulos habilitam alguma nova funcionalidade, como por exemplo:

Um "driver " de algum hardware como uma placa SCSI, ou placa de vídeo. 
Um sistema de arquivos como o NTFS do Windows, ou FAT;
Módulo para gerenciamenteo de máquina virtual, como KVM.
Módulo de criptografia para discos.
Módulo de Firewall, como IP tables.

Listando Módulos

O comando lsmod pode ser usado para listar os módulos que estão carregados na memória.
O comando modinfo pode ser usado para obter informações sobre um determinado módulo.

Carregando um módulo - O comando insmod pode ser usado para carregar um módulo.

# insmod nome-do-arquivo-módulo

No entando, este comando não é muito usado, pois não resolve as dependências (outros softwares que podem ser necessários).
Este comando somente serve para a prova, pois na prática não é muito utilizado. Este comando não resolve as dependências.

Modprobe

O comando modprobe pode ser usado para carregar um módulo. Se você carregar um módulo manualmente, a cada boot ele precisa ser carregado novamente. 

RMMod
O comando rmmod pode ser usado para descarregar um módulo. Tirar ele da memória e desabilitar alguma determinada funcionalidade. Seu uso e simples: rmmod nome_do_modulo.

Vamos ver na prática como trabalhar com módulos:

Em primeiro lugar precisamos saber qual o kernel estamos trabalhando. Utilizamos o comando: 

 uname -a 

Depois vou no diretório modules, e para isso eu dou o comando:

cd /lib/modules

com isto vai mostrar os kernel que existem e eu entro no kernel que esta sendo utilizado, e ao entrar dou um ls. E ao entrar no kernel eu posso ver os módulos. 

Módulo no Boot

Cada distribuição Linux pode implementar sua forma de carregar módulos no boot. No Ubuntu/Debian geralmente você pode colocar o nome do módulo no arquivo:

/etc/modules

Módulo no Boot

No RedHat/CentOS/Fedora geralmente você pode criar um script com qualquer nome, terminado .modules no diretório:

/etc/sysconfig/modules

Ex:

/etc/sysconfig/modules/vfat.modules








 


 



