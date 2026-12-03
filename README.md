# desafio-medusa-forca-bruta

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

### 3.2.1 As máquinas precisam ser isoladas em uma rede específica. Então, colocamos o Metasploitable2 nas configurações da VirtualBox em Redes Placas de rede exclusiva de hospedeiro (host-only)

![configuracao de rede - Metasploitable 2](images/02-config-rede-metasploitable.png)


### 3.2.2 Realizamos o mesmo processo no Kali Linux. 

 ![configuracao de rede - Kali Linux ](images/01-config-rede-kali.png)


### 3.3 Identificação dos IPS

Verificamos o endereço IP de ambas as máquinas no terminal com o comando: ifconfig

![Kali Linux](images/03-ifconfig-kali.png)
Kali Linux: `192.168.56.103`

Repetimos o mesmo processo no Metasploitable 2

![Metas](images/04-ifconfig-metasploitable.png)
Metasploitable2  `192.168.56.102`
 


