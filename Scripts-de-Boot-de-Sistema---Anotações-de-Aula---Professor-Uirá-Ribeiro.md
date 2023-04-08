Pontos a serem vistos:

Configurações de Targets no Systemd
Iniciar / Parar serviços
Mudança de Target
Escolha do Target padrão
Principais comandos do Upstart


O systemd é um gerenciador de serviços muito robusto. E ele conta com um comando muito especial que é o systemctl.Este comando é utilizado para quase tudo no systemd. O primeiro uso dele é o systemctl status. E o nome do serviço. Este comando vai revelar qual o status de um determinado serviço.No caso, nesse exemplo o cron esta em execução. Deve-se se observar se o running esta ativo.

Para iniciar o serviço a sintaxe também é muito simples:

#systemctl start cron.service

Para reiniciar o serviço:

#systemctl restar cron.service

Systemctl também serve para mudar o runlevel ou o runtarget:

#systemctl isolate multi-user.target


Para mudar o runlevel para o modo gráfico (runlevel 5)

# systemctl isolate graphical.target

#system set-default multi-user.target

Apagar o link simbólico:

# rm /etc/systemd/system/default.target

Para colocar o padrão runlevel3:

# in -sf /lib/systemd/system/multi-user.target /etc/systemd/system/default.target

O sistema systemd é bem mais robusto do que o init do systemV. O systemd tem algumas melhorias bem mais importantes. Por exemplo, criação de imagem de execução para que você possa gravar um estado de memória para que você possa repeti-lo ou salva-lo para ser utilizado depois. Também possibilita a paralelização dos processos, ou seja, você pode ter vários processos de carga do sistema operacional executando de modo paralelo. Aproveitando as várias possibilidades que a CPU tem hoje. Ele suporta também grupos, ou seja, você pode ter grupos de execução. 

Comando: 

#systemctl   -> é utilizado para ver os serviços (processos) que estão em execução. Para que determinados serviços entrem e parem da execução. Ele utiliza os parâmetros chamados de units. 
São unidades de execução, que podem executar um ou mais serviços. 


#systemctl status  -> vai trazer todos os sistemas ou serviços em execução. 

#systemctl status crond.service



# systemctl stop crond.service  -> este comando vai parar o serviço de cron. 


# cd /usr/lib/systemd   -> Neste diretório ficam os principais serviços instalados no sistema. Provenientes dos pacotes e das instalações. Não deve-se mexer aqui.

#systemctl enable crond.service

systemctl disable crond.service


Upstart

O fundionamento do Upstart é muito parecido com o systemV. Nenhuma distribuição utiliza o Upstart.


Comandos do Upstart

Para iniciar um serviço:
# start serviço
# inictl start serviço

Para parar o serviço:
#stop serviço
#initctl stop serviço


Para ver o status do serviço:
# status serviço
# init status serviço

Para alterar o runlevel em execução, o comando é o mesmo do systemv:

# telinit 3

O mesmo vale para os comando reboot e shutdown










