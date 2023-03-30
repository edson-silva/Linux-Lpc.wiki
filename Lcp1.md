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

O UDEV também possibilita aplicação de regras (ex: quando você conectar um pendrive, suas fotos no /home srão 

 


