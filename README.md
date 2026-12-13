# Desafio: Tentativas de autenticação baseadas em wordlists com Medusa

## 1. Objetivo

O seguinte projeto tem a finalidade de demonstrar e simular tentativas de autenticação nos serviços FTP e SMB, além da aplicação web DVWA.  A prática consiste na utilização da ferramenta Medusa, executada no Kali Linux, tendo como alvo a máquina Metasploitable 2. O objetivo é realizar tentativas de autenticação utilizando combinações de usuários e senhas previamente definidas.

## 2. Aviso ético e legal

Os testes são realizados em um laboratório isolado, composto pelas máquinas virtuais Kali Linux e Metasploitable 2, conectados por meio de uma rede Host-Only no VirtualBox.
O ambiente configurado serve para restringir a um ambiente de testes evitando que sistemas externos possam ser afetados. As tentativas de autenticação são exclusivamente realizadas em um sistema autorizado para fins educacionais.

## 3. Configuração do ambiente

### 3.1 Ferramentas e versões

- **Hipervisor:** VirtualBox 7.2.22
- **Atacante:** Kali Linux 2026.3
- **Alvo:** Metasploitable 2
- **Ferramenta principal:** Medusa 2.3-3
- **Ferramenta de varredura:** Nmap 7.99

### 3.2 Configuração de rede

Para isolar o ambiente de testes, configuramos as interfaces de rede das duas máquinas virtuais no VirtualBox utilizando o modo Host-Only (Placa de rede exclusiva hospedeiro).

### 3.2.1 Metasploitable 2

![configuracao de rede - Metasploitable 2](images/02-config-rede-metasploitable.png)


### 3.2.2 Kali Linux
Realizamos o mesmo processo

 ![configuracao de rede - Kali Linux ](images/01-config-rede-kali.png)


### 3.3 Identificação dos IPs

A identificação é importante para sabermos se estamos na mesma faixa de IP nas respectivas máquinas e com isso avaliamos a sub-rede e o endereço IP. Para a identificação utilizamos no terminal de cada uma das máquinas o seguinte comando:  `ifconfig`

![Kali Linux](images/03-ifconfig-kali.png)
Kali Linux: `192.168.56.103`

Repetimos o mesmo processo no Metasploitable 2

![Metas](images/04-ifconfig-metasploitable.png)

Metasploitable 2: `192.168.56.102`


### 3.4 Teste de conectividade 

Agora precisamos garantir que a comunicação entre as máquinas está ocorrendo. Digitamos o comando no terminal: `ping -c 3 192.168.56.102`


![Teste de ping entre as VMs](images/05-oteste-ping.png)

A transmissão e o recebimento dos pacotes demonstram que existe comunicação entre as máquinas por meio do protocolo ICMP.

### 3.5 Verificação de serviços 
A seguir realizamos uma varredura com Nmap para descoberta de serviços e portas do alvo. No terminal do Kali Linux com o comando: `nmap -sV -p 21,22,80,139,445 192.168.56.102`

![Varredura Nmap](images/06-nmap-varredura.png)  


Retornando serviços ativos na máquina como: FTP, HTTP, SSH, SMB assim como as portas: 21, 22, 80, 139, 445
Flags:

`-sV`: Identifica os serviços e versões  
`-p`: Especifica portas que serão verificadas

## 4. Força Bruta/ tentativa de credenciais em FTP

### 4.1 Criação de wordlist no terminal do Kali Linux                                                                                                                                                                                           

A criação de uma wordlist será importante para realizar os testes com o medusa que deve realizar a combinação de login e senha para descoberta de credenciais.
No terminal do Kali Linux digitamos: `echo -e 'admin\nroot\nuser\nmsfadmin\nservice\npostgres\ntest' > users.txt`

![Criação de usuários Wordlist](images/07-wordlist-usuarios.png)


Em seguida criamos as senhas: `echo -e '123456\nadmin\nroot\npassword\nmsfadmin\npostgress\nservice' > password.txt`

![Criação das Senhas](images/07-1-wordlist-senhas.png)

### 4.2 Execução do Medusa

Nesta etapa, utilizamos a ferramenta Medusa com uma tentativa de combinação de autenticação de usuários e senhas previamente armazenados através da wordlist que criamos

Para isso, executamos o seguinte comando: `medusa -h 192.168.56.102 -U users.txt -P password.txt -M ftp -t 6`

Significado dos parâmetros:

`-h`: trata-se do host;
`-U`: indica o arquivo que contém usuários;
`-P`: indica o arquivo que contém senhas;
`-M`: Define o protocolo/módulo que será utilizado. Neste caso, FTP;
`-t`: número total de tentativas de login testadas simultaneamente.   

Após a execução, o Medusa utiliza as listas de usuários e senhas fornecidas para realizar tentativas de autenticação no serviço FTP do host de destino, verificando se alguma combinação permite uma autenticação bem-sucedida.

![Execução do Medusa](images/08-medusa-ftp.png)


### 4.3 Validação das combinações do Medusa

Após o processo de combinação de logins e senhas a partir de uma Wordlist, o Medusa, como evidenciado na imagem anterior, localizou uma credencial válida. Então, utilizando essa credencial, realizamos a autenticação: usuário `msfadmin`; senha: `msfadmin`.


Comando no terminal Kali Linux: `ftp 192.168.56.102`


![Autenticando uma credencial válida](images/09-login-ftp-manual.png)

A realização do procedimento com o Medusa demonstrou a possibilidade de permitir a descoberta de credenciais válidas. Após a identificação, conseguimos realizar a autenticação por meio do serviço FTP, acessar o diretório remoto do usuário e visualizar o conteúdo. 

Dessa forma, fica evidente que o uso de credenciais sem adoção de medidas de segurança se torna vulnerável ao acesso indevido, bem como as permissões de serviços e recursos de um sistema, uma vez que uma senha simples pode facilmente ser descoberta por meio de tentativas automatizadas de autenticação.

## 5. Formulário WEB (DVWA)

### 5.1 Acesso ao DVWA 

A partir de agora realizaremos tentativas de autenticação a credenciais de formulário web (DVWA). Primeiramente, abrimos o navegador no Kali Linux. E inserimos o `IP` do Metasploitable 2, antecedido por http:// e seguido por /dvwa/login.php da seguinte forma: http://192.168.56.102/dvwa/login.php               
![Acesso ao DVWA](images/10-acesso-dvwa-login.png)


### 5.2 Entendendo o formulário de login (inspeção manual)

Para essa etapa é preciso primeiro pressionar F12 para que seja exibido o DevTools em seguida devemos digitar as credenciais de tentativa no DVWA  e clicar em login. O DevTools captura essa requisição que pode ser vista em Request. Então, buscamos pela opção network e clicamos, localizamos a linha que tem  `POST` na coluna Method e clicamos em login.php que aparece na coluna File onde será exibida uma mini aba que novamente devemos clicar em `REQUEST`  onde deve informar a tentativa de acesso no DVWA.                                                                                                                                                                                                                                                                                                ![Tentativa de Acesso DVWA](images/11-teste-manual-login-1.png)

Por que essas informações são úteis? Porque nós vamos utilizar no momento que escrevemos o comando no medusa para tentativas. Sendo importante compreender o padrão aceito para acesso a credenciais do formulário web.



### 5.3 Configuração do nível de segurança

O DVWA possui níveis de segurança como: low, medium, high, impossible. Cada nível impõe uma camada adicional de dificuldade ou proteção. Para a finalidade didática de força bruta, é preciso estar logado no DVWA, clicar na opção DVWA Security e selecionar a opção low e clicar em Submit. Em seguida é possível no DevTools verificar em  Cookies o nível de segurança.            

![Nível da Vulnerability: Brute Force](images/12-cookies-security-low.png)


### 5.4 Criação das wordlists

A partir de agora, no Kali Linux cria-se uma wordlist para posteriormente realizar a tentativa de combinação com o  Medusa para encontrar uma credencial válida. 

Então é preciso digitar para a criação de usuários: `echo -e "user\nmsfadmin\nadmin\nroot" > users.txt`   

![Criação de usuários](images/13-criacao-wordlist-usuarios.png)                     


E para a criação de senha digitamos: `echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt`  

![Criação de senhas](images/14-criacao-wordlist-senhas.png)

### 5.5 Execução do Medusa

![Comando executado no Medusa](images/15-comando-medusa-webform.png)

### 5.6 Validação manual do acesso

                                                                                           


![](images/)



