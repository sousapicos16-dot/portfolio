# Lab 2: Gestão segura de acessos remotos SSH + UFW

## Resumo

Neste laboratório reforcei a segurança do acesso remoto SSH de um servidor Ubuntu. Antes, o servidor aceitava palavras-passe, deixava o root entrar e dava 6 tentativas por ligação. Criei um par de chaves Ed25519 e instalei a chave pública no utilizador analista, e depois, com o ficheiro 00-hardening.conf, desliguei as palavras-passe, bloqueei o root, deixei entrar só o analista com chave e limitei a 3 tentativas. Por fim, ativei a firewall UFW com ufw limit na porta 22, que recusa quem tenta ligar-se 6 ou mais vezes em 30 segundos, travando ataques de força bruta. Descobri ainda que o sshd_config deste ambiente não tinha a linha Include, por isso o meu ficheiro era ignorado até a acrescentar.

## Prova 1: Chave pública e impressão digital

Comandos:

```
cat ~/.ssh/id_ed25519.pub
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

Resultado:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOkVDVBKK3Ku6lQahAPHfvDABtQiaBeNRo5FLzx8xDt2 analista-lab2
256 SHA256:8EGWCz6dvT/ihf7vY2UoUkha8ncZAZqIUvQYLY+ZrN4 analista-lab2 (ED25519)
```

Leitura: o ficheiro `id_ed25519.pub` é a fechadura (chave pública) e `id_ed25519` é a chave (privada). Ao criá-las, os dois ficheiros ficaram com permissões `-rw-------` (600). O normal para a pública seria 644, mas aqui o ambiente deu 600; a privada tem de ficar sempre em 600, porque o SSH recusa chaves privadas legíveis por outros. A impressão digital (`SHA256:...`) é um resumo curto que identifica a chave sem mostrar a chave inteira.

## Prova 2: Entrada por chave e permissões

Comandos:

```
visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 whoami
ls -la /home/analista/.ssh
```

Resultado:

```
analista
total 12
drwx------ 2 analista analista 4096 Nov 27 12:02 .
drwxr-x--- 3 analista analista 4096 Nov 27 12:02 ..
-rw------- 1 analista analista   95 Nov 27 12:02 authorized_keys
```

Leitura: o `whoami` respondeu `analista` sem pedir palavra-passe, o que prova que a chave privada abre a fechadura instalada. A pasta `.ssh` tem 700 e o `authorized_keys` tem 600, ambos do dono. Só o dono deve mexer neles porque quem puder escrever no `authorized_keys` pode acrescentar a sua própria chave e entrar como esse utilizador. O ficheiro tem 95 bytes, o mesmo tamanho do `.pub`, ou seja, lá está apenas a minha chave.

## Prova 3: Regulamento em vigor

Antes do endurecimento (`sshd -T`): `passwordauthentication yes`, `permitrootlogin yes`, `maxauthtries 6` e `logingracetime 120`.

Validação do ficheiro antes de reiniciar:

```
sshd -t && echo "Regulamento sem erros"
Regulamento sem erros
```

Comando e resultado depois de reiniciar o SSH:

```
sshd -T | grep -E '^(passwordauth|permitroot|pubkeyauthe|allowus|maxauth|logingr)'
logingracetime 30
maxauthtries 3
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
allowusers analista
```

Leitura:

- `PermitRootLogin no`: o root já não pode entrar por SSH.
- `PasswordAuthentication no`: as palavras-passe deixaram de ser aceites, por isso a força bruta de palavras-passe deixa de funcionar.
- `PubkeyAuthentication yes`: a entrada por chave continua permitida e é a única que sobra.
- `AllowUsers analista`: só o utilizador analista pode usar o SSH.
- `MaxAuthTries 3`: cada ligação só pode falhar 3 vezes (antes eram 6).
- `LoginGraceTime 30`: quem se liga tem 30 segundos para se identificar (antes eram 120).

O ficheiro tem ainda `KbdInteractiveAuthentication no`, que fecha o pedido de palavra-passe pelo teclado interativo.

Nota: neste ambiente o `sshd_config` não tinha a linha `Include /etc/ssh/sshd_config.d/*.conf`, por isso o `00-hardening.conf` era ignorado e o `sshd -T` mostrava os valores antigos. Depois de acrescentar o `Include` no topo do ficheiro e reiniciar, o regulamento entrou em vigor.

## Prova 4: Três visitas

Comandos e resultados:

```
root@ubuntu:~$ visitante ssh -o PubkeyAuthentication=no analista@10.10.10.1
analista@10.10.10.1: Permission denied (publickey).
root@ubuntu:~$ visitante ssh root@10.10.10.1
root@10.10.10.1: Permission denied (publickey).
root@ubuntu:~$ visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 whoami
analista
```

Leitura: sem chave, o analista foi recusado e nem chegou a ser pedida palavra-passe, porque as palavras-passe estão desligadas. O root também foi recusado (`PermitRootLogin no` e `AllowUsers analista`). Com a chave, o analista entrou normalmente. O `(publickey)` no fim da recusa indica que o único método que o servidor ainda aceita é a chave pública, por isso o atacante não tem outra coisa para tentar.

## Prova 5: Firewall UFW

Comandos:

```
ufw default deny incoming
ufw default allow outgoing
ufw limit 22/tcp
ufw enable
ufw status verbose
```

Resultado:

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     LIMIT IN    Anywhere
22/tcp (v6)                LIMIT IN    Anywhere (v6)
```

Leitura: a política por defeito é negar tudo o que entra e permitir o que sai. A única porta aberta é a 22, com `limit`, que aceita ligações normais mas recusa quem tenta 6 ou mais vezes em 30 segundos. A regra da porta 22 foi escrita antes do `ufw enable` para não ficar trancado fora do servidor.

## Prova 6: O robô que insiste

Comando e resultado (8 ligações seguidas):

```
for i in 1 2 3 4 5 6 7 8
do
visitante ssh -i ~/.ssh/id_ed25519 analista@10.10.10.1 true
echo "tentativa $i"
done

tentativa 1
tentativa 2
tentativa 3
tentativa 4
tentativa 5
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 6
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 7
ssh: connect to host 10.10.10.1 port 22: Connection refused
tentativa 8
```

Registo do porteiro:

```
dmesg | grep "UFW LIMIT" | tail -2
[ 2172.741154] [UFW LIMIT BLOCK] IN=veth-casa OUT= MAC=76:44:84:56:a1:b8:92:54:17:07:03:f8:08:00 SRC=10.10.10.2 DST=10.10.10.1 LEN=60 TOS=0x10 PREC=0x00 TTL=64 ID=10596 DF PROTO=TCP SPT=38096 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0
[ 2172.750890] [UFW LIMIT BLOCK] IN=veth-casa OUT= MAC=76:44:84:56:a1:b8:92:54:17:07:03:f8:08:00 SRC=10.10.10.2 DST=10.10.10.1 LEN=60 TOS=0x10 PREC=0x00 TTL=64 ID=43826 DF PROTO=TCP SPT=38102 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0
```

Leitura: as primeiras 5 ligações passaram e a partir da 6.ª o porteiro recusou com `Connection refused`, que é o que a regra `limit` promete (6 ou mais em 30 segundos). Houve uma ligação feita pouco antes do ciclo (o `whoami` do teste anterior), que também conta para a janela de 30 segundos. O registo `[UFW LIMIT BLOCK]` mostra `SRC=10.10.10.2`, o IP do visitante que simulou o robô, com destino ao servidor (`DST=10.10.10.1`) na porta 22 (`DPT=22`). O `SYN` indica que eram pedidos de abertura de ligação, e as portas de origem diferentes (`SPT`) mostram que cada tentativa foi uma ligação nova.

## Reflexão

**1. Porque é que uma palavra-passe no SSH é mais arriscada do que um par de chaves?**
Uma palavra-passe pode ser adivinhada, reutilizada, roubada ou descoberta por força bruta, e viaja a cada login. Uma chave Ed25519 é praticamente impossível de adivinhar e o segredo (a chave privada) nunca é enviado pela rede.

**2. Qual das duas chaves pode ser partilhada, e qual nunca pode sair do portátil?**
A chave pública (a fechadura) pode ser partilhada, porque só serve para verificar quem tenta entrar. A chave privada nunca pode sair do portátil, porque quem a tiver consegue entrar como o analista.

**3. Porque é que testámos a entrada com a chave (B4) antes de desligar a palavra-passe (C1)?**
Se desligássemos a palavra-passe com a chave por testar e ela não funcionasse, ficaríamos trancados fora do servidor, sem nenhuma forma de entrar. Testar primeiro garante que há sempre uma porta aberta.

**4. O que acontece se um atacante roubar o portátil do analista? O que deveria o administrador fazer?**
O atacante fica com a chave privada, e como foi criada sem frase-passe, pode entrar como analista. O administrador deve apagar a linha dessa chave no `authorized_keys`, instalar uma chave nova, rever os registos de acesso (por exemplo `journalctl -u ssh`) e passar a proteger as chaves com frase-passe.
