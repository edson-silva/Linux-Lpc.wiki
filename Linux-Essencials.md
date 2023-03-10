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

O terceiro diretorio é o /proc ou procfs (proc file system). É onde o Kernel guarda suas configuracações e propriedade. Este diretorio é criado na memória e seus arquivos sao acessíveis e vários tem acesso de escrita. Significa que se você alterar o conteudo de um arquivo la no /proc isto interfere diretamente na configuracão e como este Kernel vai passar a funcionar de acordo com a sua configuracao. Por exemplo, você quer aplicar uma regra de firewall, você pode ir direto em uma em em arquivo no /proc e alterar as configurações de firewall e isto tem funcionamento imediato no Kernel. É lógico que náo é comum ficar calterando as configurações no /proc, geralmente são construidos utilitários para fazer estas alterações. Geralmente não se configura diretamente no /proc você pode utilizaro optables que é uma ferramente que vai utilizar estas regras, para que estas regras possam valer de forma imediata. Sendo assim, vários arquivos no /proc tem informações importantes no sistema tais como: CPU, Memória, Dispositivos montados, módulos de kernel, configurações de rede, informações sobre os processos. O kernel abstrai, coloca uma grande quantidade de informações para o usuario 

 



