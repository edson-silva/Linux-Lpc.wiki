Pontos da Aula:

Grub2
Principais Aqrquivos
Principais comandos


Grand Unified Bootloader

O Grub2 foi reescrito completamente com o objetivo de permitir grande flexibilidade e ganho de performance.

Suporte a script com expressões condicionais e funcções.
Carga de módulos de forma dinâmica
Menus personalizados.
Suporte de temas
Carga de imagens ISO de Live CDs


Nova estrutura do arquivo de configuração.
Suporte a plataforma não x86 (ex:powerPC).
Suporte Universal a UUIDs (Universally Unique Identifier)
Identificador usado em sistemas distribuídos.

No GRUB 2 ele mostra um menu na carga do sistema se apertar um ask. para você saber qual sistema operacional você quer dar partida.

Tanto no GRUB um quanto no GRUB2 você pode apertar a letra e para editar a configuração de carga. Você pode editar, se der um esk sai sem salvar. Para gravar aperta o controlx.

Quanto aos Arquivos de configuração do GRUB2

Arquivo grub.cfg

O arquivo /boot/grub/menu.lst foi substituído pelo /boot/grub2/grub.cfg

Normalmente o grub.cfg não deve ser editado manualmente.

Ele é gerado com o comando grub2-mkconfig


Outro arquivo importante fica no /etc/default/grub

Este arquivo contém informações de apresentação do menu do grub.

Este arquivo pode ser usado para customizar as configurações do grub.

O grub2 ainda tem um diretório muito importante que é o /etc/grub.d

O comando grub2-mkconfig incorpora esses arquivos para gerar um novo arquivo /boot/grub2/grub.cfg

Nele vamos encontrar diversos arquivos que são scripts numerados e eles são lidos e carregados pelo comando grub2-mkconfig que incorpora esses arquivos para gerar um novo arquivo /boot/grub2/grub.cfg > Na ordem da numeração esses scripts vão montar o menu do Grub. O grub2-mkconfig vai ler estes scripts e vai gerar na realidade um novo arquivo que pode ser salvo na /boot/grub2/grub.cfg

Outro detalhe importante são os Nomes das partições

A contagem dos dispositivos permanece iniciando do zero.
Um dispositivo sda será nomeado de hd0, bem como um dispositivo sdb será chamado de hd1

No entanto as partições seguem a numeração "normal" de forma que a partição sda5 será nomeada como hd0,5. Isto facilita para entender a nomenclatura de discos no grub. 

Se entrar no cd /boot -> tem-se a mesma coisa que tinha no grub1









