<div align="center">

<img src="assets/banner.png" alt="brute-force-medusa" width="100%">

![Kali Linux](https://img.shields.io/badge/Kali_Linux-4A3F4B?style=for-the-badge&labelColor=16131F&logo=kalilinux&logoColor=F0D9E4) ![Medusa](https://img.shields.io/badge/Medusa-4A3F4B?style=for-the-badge&labelColor=16131F&logoColor=F0D9E4) ![OpenSSH](https://img.shields.io/badge/OpenSSH-4A3F4B?style=for-the-badge&labelColor=16131F&logo=openssh&logoColor=F0D9E4) ![fail2ban](https://img.shields.io/badge/fail2ban-4A3F4B?style=for-the-badge&labelColor=16131F&logoColor=F0D9E4) ![OPNsense](https://img.shields.io/badge/OPNsense-4A3F4B?style=for-the-badge&labelColor=16131F&logo=opnsense&logoColor=F0D9E4) ![VirtualBox](https://img.shields.io/badge/VirtualBox-4A3F4B?style=for-the-badge&labelColor=16131F&logo=virtualbox&logoColor=F0D9E4) ![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-4A3F4B?style=for-the-badge&labelColor=16131F&logo=ubuntu&logoColor=F0D9E4)

</div>

## Sobre o projeto

Neste projeto eu uso o Medusa, a partir de uma VM Kali Linux, para fazer um ataque de força bruta por SSH contra o Ubuntu Server do meu home lab. Criei um usuário de teste com uma senha fraca de propósito, rodei o ataque até descobrir a senha e depois liguei o fail2ban para barrar o mesmo ataque. Está tudo em rede isolada host-only, só contra uma máquina minha.

O foco é defensivo: entender como a força bruta funciona para saber como parar ela. Por isso o projeto não termina no ataque. Ele mostra também o fail2ban banindo o IP do atacante e uma senha forte fazendo o ataque de dicionário não achar nada.

Aqui eu pratiquei SSH e criação de usuário no Linux, o uso do Medusa com wordlist e a configuração do fail2ban. É um assunto que cai na Security+ e aparece em vaga de SOC. O projeto roda em cima do meu [homelab-firewall](https://github.com/isabella18pgdc/homelab-firewall).

Comecei este projeto a partir de um desafio do bootcamp de cibersegurança da Santander Open Academy (na DIO) e adaptei ao meu home lab, indo além do pedido ao incluir a defesa com fail2ban e a parte de senha forte.

## Prints

| Momento | Print |
|---|---|
| Medusa descobre a senha fraca | ![Medusa acha a senha](screenshots/01-medusa-acha-senha.png) |
| fail2ban antes do ataque | ![fail2ban sem banimentos](screenshots/02-fail2ban-status-inicial.png) |
| Medusa travando na 3ª tentativa | ![Medusa bloqueado](screenshots/03-medusa-bloqueado.png) |
| fail2ban banindo o IP do Kali | ![IP banido](screenshots/04-fail2ban-ip-banido.png) |
| Senha forte, ataque não acha nada | ![Senha forte](screenshots/05-senha-forte-sem-sucesso.png) |

## Topologia

```mermaid
flowchart LR
    subgraph lab[LAB-LAN - rede host-only isolada]
        direction LR
        kali["Kali Linux<br/>10.10.10.60<br/>atacante"]
        gw["OPNsense<br/>10.10.10.1<br/>gateway"]
        ubuntu["Ubuntu Server<br/>10.10.10.50<br/>alvo + fail2ban"]
    end
    kali -->|"1 · força bruta SSH com Medusa"| ubuntu
    ubuntu -->|"2 · fail2ban bane o IP"| kali
    gw --- kali
    gw --- ubuntu
    classDef atk fill:#4A3F4B,stroke:#C1A0AC,color:#F0D9E4
    classDef tgt fill:#2A2330,stroke:#F0D9E4,color:#F0D9E4
    classDef net fill:#806C79,stroke:#F0D9E4,color:#16131F
    class kali atk
    class ubuntu tgt
    class gw net
```

| Máquina | Papel | Rede | IP |
|---|---|---|---|
| Kali Linux | Atacante | LAB-LAN (rede interna host-only) | 10.10.10.60 |
| Ubuntu Server | Alvo, com SSH e fail2ban | LAB-LAN | 10.10.10.50 |
| OPNsense | Gateway do lab | LAB-LAN | 10.10.10.1 |

## Tecnologias utilizadas

- Virtualização: VirtualBox
- Ataque: Kali Linux, Medusa
- Alvo e servidor: Ubuntu Server, OpenSSH
- Defesa: fail2ban
- Rede: rede interna host-only (LAB-LAN), OPNsense como gateway

## O que o projeto faz

- Faz um ataque de força bruta por SSH com o Medusa, usando uma wordlist que eu montei
- Descobre uma senha fraca em poucos segundos
- Bloqueia o mesmo ataque com o fail2ban, banindo o IP depois de 3 tentativas
- Mostra que uma senha forte derruba o ataque de dicionário

## Comandos e o que encontrei

| Comando | O que faz | O que encontrei |
|---|---|---|
| `medusa -h 10.10.10.50 -u alvoteste -P wordlists/senhas.txt -M ssh` | Testa cada senha da lista no SSH do alvo | Achou `teste123` na 10ª tentativa, em cerca de 20 segundos |
| `medusa ... -O resultados/medusa-ssh.txt` | Mesmo ataque salvando a saída em arquivo | Gerou o `resultados/medusa-ssh.txt` com a linha ACCOUNT FOUND |
| `sudo fail2ban-client status sshd` | Mostra o estado da jail do SSH | Depois do ataque: Currently banned 1, IP 10.10.10.60 |
| `medusa ...` com a senha trocada por uma forte | Mesmo ataque depois de trocar a senha | Testou as 20 senhas e não achou nenhuma |

## Antes e depois do fail2ban

| | Sem fail2ban | Com fail2ban |
|---|---|---|
| Resultado do ataque | Achou a senha `teste123` | Parou na 3ª tentativa |
| IP do atacante | Livre | Banido (10.10.10.60) |
| O que o atacante vê | Login liberado | Conexão recusada |

## O que aprendi

- Uma senha fraca cai rápido. O Medusa achou a `teste123` na 10ª tentativa, em cerca de 20 segundos. Vi na prática por que senha curta e comum é um risco de verdade.
- O fail2ban dá conta disso lendo o log do SSH: depois de 3 falhas ele bane o IP de quem está tentando. O mesmo ataque que antes achava a senha passou a travar na 3ª.
- As defesas se somam. Só a senha forte já fez o ataque de dicionário testar a lista toda sem achar nada. Com senha forte, bloqueio por tentativas e, num próximo passo, login só por chave, o SSH fica bem mais difícil de atacar.

## Próximos passos

- Refazer o ataque com uma wordlist maior, como a rockyou.txt, e comparar o tempo
- Desligar o login por senha no SSH e deixar só chave, e tentar o ataque de novo
- Fazer o projeto de Nmap e juntar com este, pra mostrar a sequência: descobrir o serviço, testar a senha e bloquear

## Autora

Feito por **Isabella Pinheiro Galuski da Cruz** · [LinkedIn](https://www.linkedin.com/in/isabella-pinheiro-cruz/)
