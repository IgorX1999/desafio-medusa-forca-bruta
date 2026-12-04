# Desafio: Ataques de Força Bruta com Medusa

## 1. Objetivo

O seguinte projeto tem a finalidade de demonstrar e simular um ataque de força bruta em serviços FTP, DVWA e SMB. A prática estabelece a utilização de ferramentas como Kali Linux e Medusa e o alvo Metasploitable2. O objetivo é a realização de tentativas de login com a finalidade de obter acesso ao alvo explorando sua vulnerabilidade.

## 2. Aviso ético e legal

O ataque é realizado em um laboratório com ambiente isolado do Kali Linux ao alvo Metasploitable2, onde estão inseridos na mesma rede, de modo que nenhum outro sistema externo possa ser alvo dos testes, uma vez que isso configura crime e extrapola os limites éticos.

## 3. Configuração do ambiente

### 3.1 Ferramentas e versões

- **Hipervisor:** VirtualBox 7.2.22
- **Atacante:** Kali Linux 2026.3
- **Alvo:** Metasploitable 2
- **Ferramenta principal:** Medusa 2.3-3
- **Ferramenta de varredura:** Nmap 7.99

### 3.2 Configuração de rede

As máquinas precisam estar isoladas em uma rede específica. Então, colocamos nas configurações da VirtualBox em: Redes Placas de rede exclusiva de hospedeiro (host-only).

### 3.2.1 Metasploitable 2

![configuracao de rede - Metasploitable 2](images/02-config-rede-metasploitable.png)


### 3.2.2 Kali Linux
Realizamos o mesmo processo

 ![configuracao de rede - Kali Linux ](images/01-config-rede-kali.png)


### 3.3 Identificação dos IPs

A identificação é importante para sabermos se estão na mesma faixa de IP o que posteriormente será importante para a comunicação entre elas.
Para que saibamos se o endereço IP de ambas máquinas estão na mesma rede verificamos no terminal com o comando: `ifconfig`

![Kali Linux](images/03-ifconfig-kali.png)
Kali Linux: `192.168.56.103`

Repetimos o mesmo processo no Metasploitable 2

![Metas](images/04-ifconfig-metasploitable.png)

Metasploitable 2: `192.168.56.102`


### 3.4 Teste de conectividade 

Agora precisamos garantir que a comunicação entre as máquinas está ocorrendo. Digitamos o comando no terminal: `ping -c 3 192.168.56.102`


![Teste de ping entre as VMs](images/05-oteste-ping.png)

O envio e o recebimento  dos 3 pacotes refletem que a conexão está funcionando.

### 3.5 Verificação de serviços 
A seguir realizamos uma varredura com nmap para descoberta de serviços e portas do alvo. No terminal do Kali Linux com o comando: `nmap -sV -p 21,22,80,139,445 192.168.56.102`

![Varredura Nmap](images/06-nmap-varredura.png)  


Retornando serviços ativos na máquina como: FTP, HTTP, SSH, SMB assim como as portas: 21, 22, 80, 139, 445

## 4. Cenário 1: Força Bruta em FTP

### 4.1 Criação de wordlist no terminal do Kali Linux                                                                                                                                                                                           

A criação de uma wordlist será importante para realizar os testes com o medusa que deve realizar a combinação de login e senha para descoberta de credenciais.
                                                                                                                                        No terminal do Kali Linux digitamos: `echo -e 'admin\nroot\nuser\nmsfadmin\nservice\npostgres\ntest' > users.txt`

![Criação de usuários Wordlist](images/07-wordlist-usuarios.png)


Em seguida criamos as senhas: `echo -e '123456\nadmin\nroot\npassword\nmsfadmin\npostgress\nservice' > password.txt`

![Criação das Senhas](images/07-1-wordlist-senhas.png)

#### 4.2  

