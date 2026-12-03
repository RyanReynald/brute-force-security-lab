# Auditoria de Senhas com Kali Linux e Medusa

Projeto prático desenvolvido como desafio da DIO, com o objetivo de estudar técnicas de auditoria de autenticação utilizando Kali Linux, Medusa e ambientes vulneráveis.

## Sobre o projeto

Este projeto apresenta a configuração de um laboratório virtual e a realização de testes controlados de segurança envolvendo serviços FTP, aplicações web e SMB.

Durante as atividades foram utilizadas ferramentas de reconhecimento, enumeração e auditoria de autenticação, permitindo compreender os riscos relacionados a senhas fracas, exposição de serviços e tentativas automatizadas de acesso.

## Objetivos

- Compreender o funcionamento dos ataques de força bruta.
- Estudar a técnica de password spraying.
- Identificar portas e serviços utilizando Nmap.
- Realizar enumeração de usuários com Enum4linux.
- Utilizar Medusa para auditoria de autenticação.
- Analisar requisições HTTP em formulários de login.
- Identificar riscos e propor medidas de mitigação.

## Ambiente utilizado

| Componente | Descrição |
|---|---|
| VirtualBox | Virtualização das máquinas |
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Máquina vulnerável de laboratório |
| DVWA | Aplicação web vulnerável |
| Rede | Host-only |
| Medusa | Auditoria de autenticação |
| Nmap | Reconhecimento de portas e serviços |
| Enum4linux | Enumeração SMB |
| SMBClient | Consulta de compartilhamentos SMB |

## Estrutura do laboratório

As máquinas virtuais foram configuradas no Oracle VirtualBox utilizando uma rede Host-only, permitindo a comunicação entre o Kali Linux e a máquina vulnerável dentro do ambiente de laboratório.

O endereço `192.168.56.101` foi utilizado nos testes documentados de reconhecimento, FTP, DVWA e SMB.

Um comando de auditoria FTP registrado nas anotações utilizou também o endereço `192.168.56.102`, correspondente a outro cenário de teste. Os dois endereços não devem ser confundidos.

## Cenários realizados

### 1. Reconhecimento com Nmap

Foi utilizado o comando:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

Foram identificados os seguintes serviços:

| Porta | Serviço | Versão |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 80 | HTTP | Apache 2.2.8 |
| 139 | NetBIOS-SSN | Samba 3.X |
| 445 | NetBIOS-SSN | Samba 3.X |

### 2. Auditoria FTP

Foi realizada uma conexão manual com o serviço FTP utilizando:

```bash
ftp 192.168.56.101
```

O serviço respondeu e solicitou as credenciais de autenticação. O usuário `msfadmin` foi informado.

Também foram documentadas listas de usuários e senhas e o comando Medusa utilizado nas anotações para testes de autenticação FTP.

### 3. Teste de autenticação web com DVWA

Foi acessada a aplicação DVWA pelo endereço:

`http://192.168.56.101/dvwa/login.php`

Foi realizada uma tentativa de autenticação com credenciais de teste. A ferramenta de desenvolvedor do navegador foi utilizada para analisar a requisição HTTP.

Foi identificada uma requisição POST para `login.php`, com resposta HTTP 302 e mensagem `Login failed`.

### 4. Enumeração SMB

Foi utilizada a ferramenta Enum4linux:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

A ferramenta permitiu obter informações sobre o serviço SMB, incluindo o domínio/workgroup e informações de usuários conhecidos.

### 5. Password spraying com Medusa

Foram preparadas listas de usuários e senhas para testar a autenticação SMB.

Comando utilizado:

```bash
medusa -h 192.168.56.101 -U wordlists/smb_users.txt -P wordlists/senhas_spray.txt -M smbnt -t 2 -T 50
```

Durante a execução, foi identificada uma combinação válida:

- Usuário: `msfadmin`
- Senha: `msfadmin`
- Resultado: `SUCCESS (ADMIN$ - Access Allowed)`

O resultado demonstrou que a combinação de credenciais permitiu acesso ao compartilhamento administrativo ADMIN$ no ambiente vulnerável.

## Resultados e aprendizados

A realização dos testes permitiu compreender como serviços de rede podem apresentar riscos quando utilizam mecanismos de autenticação inadequados.

Os principais aprendizados foram:

- Identificação de portas e versões de serviços com Nmap.
- Compreensão do processo de autenticação FTP.
- Análise de requisições HTTP utilizando a aba Network do navegador.
- Enumeração de informações SMB com Enum4linux.
- Preparação de wordlists para auditoria.
- Utilização do Medusa para testes de autenticação.
- Compreensão e execução de password spraying em ambiente controlado.
- Identificação de uma combinação de credenciais válida no serviço SMB.

## Medidas de mitigação

- Utilizar senhas fortes e evitar senhas previsíveis.
- Implementar autenticação multifator.
- Limitar tentativas de autenticação.
- Monitorar logs e identificar tentativas repetidas de acesso.
- Restringir o acesso aos serviços FTP e SMB.
- Substituir FTP sem criptografia por SFTP ou FTPS.
- Manter sistemas e serviços atualizados.
- Aplicar o princípio do menor privilégio.
- Monitorar acessos a compartilhamentos administrativos.

## Estrutura do repositório

```text
medusa-kali-dio/
│
├── README.md
│
├── docs/
│   └── relatorio-tecnico.md
│
├── images/
│   ├── 01-ambiente-virtualbox.png
│   ├── 02-reconhecimento-nmap.png
│   ├── 03-ftp-conexao.png
│   ├── 04-dvwa-login.png
│   ├── 05-smb-enumeracao.png
│   └── 06-smb-password-spraying.png
│
├── wordlists/
│   ├── ftp-users.txt
│   ├── ftp-passwords.txt
│   ├── smb-users.txt
│   └── smb-passwords.txt
│
├── .gitignore
└── LICENSE
```

## Conclusão

O projeto possibilitou colocar em prática os conhecimentos adquiridos durante as aulas, utilizando ferramentas de segurança para reconhecer serviços, analisar mecanismos de autenticação e compreender vulnerabilidades relacionadas ao uso de credenciais fracas.

A experiência contribuiu para o desenvolvimento de conhecimentos práticos em Segurança da Informação e Cibersegurança, reforçando a importância da auditoria responsável e da aplicação de medidas preventivas.

## Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa – Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap – Manual Oficial](https://nmap.org/book/)
- [DVWA – GitHub](https://github.com/digininja/DVWA)
- [Metasploitable 2 – Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [Documentação GitHub](https://docs.github.com/pt)

---

**Autor:** Ryan Reynald  
**Projeto:** Desafio DIO — Kali Linux e Medusa  
**Área:** Segurança da Informação e Cibersegurança