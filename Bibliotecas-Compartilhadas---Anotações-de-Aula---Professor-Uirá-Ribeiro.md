Pontos da aula:

Bibliotecas compartilhadas
Diretório das bibliotecas
Idconfig
Ldd

Compilando o Código Fonte

Quando um programador escreve um programa, ele usa uma linguagem de alto nível, como C ou C++

Normalmente, o programador utiliza funções e procedimentos de uma determinada biblioteca para facilitar seu trabalho e não ter que reescrever a roda.

E então para transformar o código em um programa ele usa um compilador que processa as instruções e transforma em código de máquina.

Tipos de Link de Biblioteca:

Estática: o compilador copia as funções que o programa faz uso para dentro do arquivo do executável. Isso faz com que o executável final possa rodar de forma independente, mas perde-se na performance, gasto desnecessário de memória e no tamanho do programa final.

Dinâmica ou compartilhada:  o compilador faz um link no programa para as funções de uma biblioteca. Assim, quando este programa for executado, o sistema terá de carregar primeiro as bibliotecas necessárias. Com istso o programa depende da biblioteca para rodar, e pode até ter problemas com versoes diferentes de biblioteca, mas economiza tempo de execução, espaço em disco e memória. 

O linux tem um programa especial que á chamado de ld.so que mantém índice de todas as bibliotecas e sua localização em um arquivo especial chamado /etc/ld.so.chace. Ele é binário e, portanto pode ser lido rapidamente pelo ld.so.conf.d

Qualquer troca de versão de biblioteca, o cache do linker ls.so precisa ser gerenciado.


O linux mantém um arquivo cache de onde estão as bilbiotecas so sistema lá no etc em um arquivo chamado ls -l ld. Este arquivo cache é onde o linux consulta onde estão as bibliotecas compartilhadas. 

Todas as vezes que o software tem alguma biblioteca compartilhada,  é necessário incluir o caminho destas bibiotecas dentro do ld.so.conf.d para que com o comando ld so então esta biblioteca vai começar a fazer parte. 


O comando ldd possibilita checar as bibliotecas compartilhadas. 

# ldd  -> para checar as bibliotecas compartilhadas.

Estas bibliotecas compartilhadas funcionam como um arcabouço de funções ou pedaços de executáveis. Estas bibliotecas funcionam como um arcabouço de funções. Estes executáveis são amarrados nestas bibliotecas para que no momento que precisem ser executados. 


Neste tópico foi trabalhado>

O que são bibliotecas compartilhadas.
Tipos de link de bibliotecas
Ld.so.cache
Ldconfig
ldd


