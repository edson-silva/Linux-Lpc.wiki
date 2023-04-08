Pontos da aula:

Particionamento de Disco
Porque manter alguns diretórios em partições diferentes

O linux é um sistema robusto, que possibilita que o sistema de arquivos seja dividido em múltiplas partições e múltiplos discos. Este esquema pode ser um pouco confuso para usuários acostumados ao Microsoft.

A escolha de como o sistema de arquivos será organizado pode ser influenciada por diversos fatores como a quantidade de espaço em disco, tamanho do sistema, aplicações utilizadas e como os backups serão efetuados. 

Aqui nos vamos abordar somente o planejamento das repartições. 

O primeiro ponto que precisa ser abordado é a localização do gerenciador de boot no disco. As Bios antigas tem a limitação de não conseguir ler setores do disco depois do cilindro 1024. Nas BIOS/EFI e UEFI isso não é mais uma limitação. 

Desta forma, o gerenciador de boot precisa estar localizado dentro dos primeiros 1024 cilindros para que seja capaz de carregar o kernel corretamente. 

É recomendado que o gerenciador de boot fique em uma partição separada em /boot. No /boot vai estar guardado o gerenciador do boot e a imagem do kernel.

Partição Swap

O linux permite que uma partição especial chamada de Swap atue como uma memória vistual em disco permitindo que programas e dados sejam aramzenados temporariamente possibilitando que o sistema execute mais programas concorrentemente. 

Virtualmente, essa partição aumenta a memória disponível.

Via de regra é recomendado que o Swap tenha pelo menos o mesmo tamanho da memória RAM e, em sistemas com pouca memória, três vezes o seu tamanho. 

Virtualmente, esta partição aumenta o tamanho disponível. Em sistemas com pouca memória deve ter 3 vezes o tamanho da memória. 

Recomenda-se:

Separe o diretório /var em uma partição grande o suficiente para acomodar os arquivos de LOG. A vantagem é que, se esta partição ficar cheia ela não irá afetar a estabilidade do sistema. 

Separe o diretório /tmp em uma partição que acomode todos os arquivos temporários gerados pelas aplicações e usuários.

Separe o diretório /home em uma partição oferecendo aos usuários um local grande o suficiente para os arquivos, mas que não afete o sistema caso algum usuário lote o disco.

Em redes que tenham diversas máquinas com a mesma versão de linux, a pasta /usr pode ser instalada em somente um computador e comṕartilhada entre as diversas máquinas de uma rede como "somente leitura" via NFS. 





