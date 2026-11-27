# Lab 2: Gestão segura de acessos remotos SSH + UFW

## Resumo

Neste laboratório reforcei a segurança do acesso remoto SSH de um servidor Ubuntu. Antes, o servidor aceitava palavras-passe, deixava o root entrar e dava 6 tentativas por ligação. Criei um par de chaves Ed25519 e instalei a chave pública no utilizador analista, e depois, com o ficheiro 00-hardening.conf, desliguei as palavras-passe, bloqueei o root, deixei entrar só o analista com chave e limitei a 3 tentativas. Por fim, ativei a firewall UFW com ufw limit na porta 22, que recusa quem tenta ligar-se 6 ou mais vezes em 30 segundos, travando ataques de força bruta. Descobri ainda que o sshd_config deste ambiente não tinha a linha Include, por isso o meu ficheiro era ignorado até a acrescentar.
