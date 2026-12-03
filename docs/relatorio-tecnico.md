# RELATÓRIO TÉCNICO — AUDITORIA DE SENHAS COM KALI LINUX E MEDUSA

**Autor:** Ryan Reynald  
**Projeto:** Desafio DIO — Criando um Ataque Brute Force de Senhas com Medusa e Kali Linux  
**Ambiente:** Oracle VirtualBox  
**Sistema de auditoria:** Kali Linux  
**Máquina-alvo:** Metasploitable 2  
**Aplicação web:** DVWA  

---

## 1. Objetivo

O objetivo deste projeto foi colocar em prática os conhecimentos adquiridos durante as aulas sobre auditoria de segurança e identificação de vulnerabilidades relacionadas aos mecanismos de autenticação.

Foram realizados testes em ambiente virtual controlado utilizando Kali Linux, Medusa, Nmap e Enum4linux, explorando cenários envolvendo serviços FTP, aplicações web e SMB.

A atividade teve como finalidade compreender o funcionamento dos ataques de força bruta, a enumeração de usuários e as técnicas de password spraying, além de identificar os riscos relacionados à utilização de senhas fracas e serviços vulneráveis.

## 2. Configuração do laboratório

O ambiente foi desenvolvido utilizando o Oracle VirtualBox, com duas máquinas virtuais conectadas por uma rede interna do tipo Host-only.

**Máquinas utilizadas:**

- Kali Linux: sistema utilizado para executar as ferramentas de reconhecimento e auditoria.
- Metasploitable 2: máquina vulnerável utilizada como alvo dos testes.
- DVWA: aplicação web vulnerável utilizada para simular tentativas de autenticação, hospedada no ambiente de laboratório.

**Endereço IP identificado da máquina-alvo:** `192.168.56.101`

A comunicação entre as máquinas permitiu executar os procedimentos de reconhecimento e testes de autenticação dentro do ambiente controlado.

### Evidência do ambiente

![Ambiente VirtualBox](../images/01-ambiente-virtualbox.png)

## 3. Reconhecimento e identificação de serviços com Nmap

Inicialmente, foi realizado o reconhecimento da máquina-alvo utilizando o Nmap, com o objetivo de identificar portas abertas, serviços ativos e suas respectivas versões.

**Comando utilizado:**

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

**Resultado do reconhecimento:**

Foram identificados os seguintes serviços:

| Porta | Serviço | Versão identificada |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 80 | HTTP | Apache httpd 2.2.8 |
| 139 | NetBIOS-SSN | Samba smbd 3.X |
| 445 | NetBIOS-SSN | Samba smbd 3.X |

A varredura confirmou que a máquina estava ativa e apresentava serviços acessíveis pelas portas identificadas.

A identificação dessas portas permitiu selecionar os serviços FTP e SMB para os testes posteriores.

### Evidência do reconhecimento Nmap

![Reconhecimento Nmap](../images/02-reconhecimento-nmap.png)

## 4. Cenário 1 — Auditoria de autenticação FTP

Após o reconhecimento realizado com Nmap, foi identificada a porta 21 aberta, indicando a disponibilidade do serviço FTP na máquina-alvo.

Inicialmente, foi realizada uma conexão manual para verificar o funcionamento do serviço.

**Comando utilizado:**

```bash
ftp 192.168.56.101
```

A conexão foi estabelecida com sucesso. O serviço apresentou a identificação `vsFTPd 2.3.4` e solicitou as credenciais de autenticação. Foi informado o usuário `msfadmin`, seguido da solicitação de senha.

### Preparação das wordlists

Foram criados arquivos de texto contendo possíveis usuários e senhas.

**Lista de usuários — users.txt:**

```text
user
msfadmin
aadmin
root
```

**Lista de senhas — pass.txt:**

```text
123456
password
qwerty
msfadmin
```

### Comando Medusa registrado

```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/pass.txt -M ftp -t 6
```

O comando foi registrado nas anotações da atividade para realizar testes automatizados de autenticação FTP, utilizando as listas de usuários e senhas.

### Resultado e análise

A evidência disponível confirma a conexão manual com o serviço FTP no endereço `192.168.56.101`, a identificação da versão do serviço e a solicitação de senha.

O comando Medusa registrado nas anotações utiliza o endereço `192.168.56.102`. Como essa execução não está comprovada pelas capturas disponibilizadas, não foi atribuído um resultado de autenticação ao teste automatizado.

A atividade permitiu compreender a diferença entre estabelecer uma conexão FTP manualmente e utilizar uma ferramenta para automatizar tentativas de autenticação.

### Evidência da conexão FTP

![Conexão FTP](../images/03-ftp-conexao.png)

## 5. Cenário 2 — Teste de autenticação web com DVWA

Foi utilizada a aplicação Damn Vulnerable Web Application (DVWA), acessada pelo navegador do Kali Linux.

**Endereço utilizado:**

```text
http://192.168.56.101/dvwa/login.php
```

O objetivo foi observar o funcionamento do formulário de autenticação e analisar as requisições HTTP realizadas durante uma tentativa de login.

### Procedimento realizado

Foi realizada uma tentativa de autenticação utilizando credenciais de teste:

- Usuário: `teste`
- Senha: `teste`

Durante o procedimento, foi aberta a ferramenta de desenvolvedor do navegador, na aba Network, para acompanhar a comunicação entre o navegador e o servidor.

Foi identificada uma requisição HTTP do tipo POST direcionada ao arquivo `login.php`.

### Resultado observado

- Requisição POST enviada para `login.php`.
- Resposta HTTP com status 302.
- Mensagem apresentada pela aplicação: `Login failed`.
- Autenticação não realizada com sucesso.

A análise permitiu observar os parâmetros enviados pelo formulário e compreender como ocorre a comunicação entre cliente e servidor durante uma tentativa de autenticação.

**Conclusão do cenário:** o teste demonstrou o funcionamento do formulário e a análise de requisições HTTP. A evidência não representa uma autenticação bem-sucedida nem comprova a execução de um ataque automatizado pelo Medusa.

### Evidência da autenticação web

![Login DVWA](../images/04-dvwa-login.png)

## 6. Cenário 3 — Enumeração e auditoria de autenticação SMB

Neste cenário, foi utilizado o Enum4linux para realizar a enumeração de informações disponibilizadas pelo serviço SMB da máquina-alvo.

O objetivo foi identificar informações do ambiente e preparar listas de usuários e senhas para os testes de autenticação.

### 6.1. Enumeração com Enum4linux

**Comando utilizado:**

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

O parâmetro `-a` executa diferentes técnicas de enumeração, enquanto `tee` permite salvar a saída em um arquivo de texto.

Para visualizar o resultado:

```bash
less enum4_output.txt
```

**Informações observadas:**

- Endereço IP do alvo: `192.168.56.101`.
- Workgroup identificado: `WORKGROUP`.
- Informações de NetBIOS e serviços SMB.
- Nomes de usuários conhecidos apresentados pela ferramenta.

### Evidência da enumeração SMB

![Enumeração SMB](../images/05-smb-enumeracao.png)

### 6.2. Preparação da lista de usuários

Foi criada uma lista com os usuários utilizados nos testes.

**Arquivo: smb_users.txt**

```text
user
msfadmin
service
```

### 6.3. Preparação da lista de senhas

Foi criada uma lista contendo quatro possíveis senhas.

**Arquivo: senhas_spray.txt**

```text
password
123456
Welcome123
msfadmin
```

### 6.4. Execução da auditoria com Medusa

Com as listas preparadas, foi utilizado o Medusa para testar a autenticação no serviço SMB.

**Comando executado:**

```bash
medusa -h 192.168.56.101 -U wordlists/smb_users.txt -P wordlists/senhas_spray.txt -M smbnt -t 2 -T 50
```

Neste experimento, foram utilizadas listas de usuários e senhas para realizar testes automatizados de autenticação SMB.

Embora o cenário tenha sido proposto como estudo de password spraying, a execução registrada utiliza múltiplas senhas para múltiplos usuários, caracterizando testes de múltiplas combinações de credenciais.

### 6.5. Resultado obtido

Durante a execução do Medusa, foi identificada uma combinação válida:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`
- **Serviço:** SMB
- **Resultado:** `SUCCESS (ADMIN$ - Access Allowed)`

O retorno apresentado pela ferramenta demonstrou que a combinação identificada permitiu acesso ao compartilhamento administrativo `ADMIN$` da máquina vulnerável.

Esse resultado evidencia o risco relacionado à utilização de credenciais fracas ou previsíveis em serviços de rede.

### Evidência do password spraying / auditoria SMB

![Password Spraying SMB](../images/06-smb-password-spraying.png)

## 7. Análise dos resultados

A realização dos cenários permitiu observar diferentes formas de exposição de serviços e riscos relacionados aos mecanismos de autenticação.

**FTP:** foi possível identificar o serviço ativo pelo Nmap, estabelecer conexão manual com o servidor e observar a solicitação de credenciais. Também foram documentadas listas de usuários e senhas e o comando Medusa registrado para auditoria FTP.

**DVWA:** foi possível acompanhar uma tentativa de autenticação web, identificar a requisição POST, analisar os parâmetros enviados e observar o retorno de falha no login.

**SMB:** foram realizadas enumeração de informações com Enum4linux, preparação de wordlists e auditoria de autenticação com Medusa. O teste identificou a combinação `msfadmin:msfadmin`, retornando acesso permitido ao compartilhamento administrativo `ADMIN$`.

Os resultados demonstram a importância de proteger os mecanismos de autenticação, evitar credenciais previsíveis e monitorar os serviços disponibilizados na rede.

## 8. Recomendações de segurança e mitigação

Com base nos riscos estudados durante a prática, destacam-se as seguintes medidas preventivas:

1. Implementar políticas de senhas fortes, evitando combinações simples e previsíveis.
2. Utilizar autenticação multifator (MFA) sempre que disponível.
3. Implementar limitação de tentativas de autenticação e bloqueios temporários.
4. Monitorar logs para identificar tentativas repetidas de acesso e possíveis ataques de força bruta e password spraying.
5. Restringir o acesso aos serviços FTP e SMB somente aos dispositivos autorizados.
6. Substituir FTP sem criptografia por alternativas seguras, como SFTP ou FTPS.
7. Manter sistemas operacionais e serviços atualizados.
8. Aplicar o princípio do menor privilégio às contas de usuários.
9. Revisar periodicamente permissões e compartilhamentos de rede.
10. Implementar mecanismos de proteção contra tentativas automatizadas em aplicações web.

## 9. Conclusão

O desenvolvimento deste laboratório permitiu consolidar conhecimentos relacionados à auditoria de segurança, reconhecimento de serviços, enumeração de usuários e análise de mecanismos de autenticação.

A utilização do Kali Linux em conjunto com ferramentas como Nmap, Medusa e Enum4linux possibilitou compreender, na prática, como serviços de rede podem apresentar riscos quando não possuem controles adequados de segurança.

Os testes com FTP, DVWA e SMB demonstraram a importância da análise de requisições, da utilização de wordlists e da validação de credenciais em ambientes controlados.

Além da execução técnica, a atividade reforçou a importância da documentação dos procedimentos, da análise dos resultados e da implementação de medidas preventivas para proteger ambientes computacionais contra acessos não autorizados.

O projeto contribuiu para o desenvolvimento de conhecimentos práticos em Segurança da Informação e Cibersegurança, reforçando a importância de realizar auditorias de forma ética, responsável e sempre com autorização.

## 10. Ferramentas e referências

**Ferramentas utilizadas:**

- Kali Linux — Sistema operacional utilizado no laboratório.
- Nmap — Reconhecimento de portas e serviços.
- Medusa — Auditoria automatizada de autenticação.
- Enum4linux — Enumeração de informações em serviços SMB.
- VirtualBox — Virtualização do ambiente.
- Metasploitable 2 — Ambiente vulnerável para testes.
- DVWA — Aplicação web vulnerável para estudos de segurança.

**Documentações e materiais de referência:**

- [Kali Linux — Site oficial](https://www.kali.org/)
- [Medusa — Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — Manual oficial](https://nmap.org/book/)
- [DVWA — Repositório oficial](https://github.com/digininja/DVWA)
- [Metasploitable 2 — Documentação Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)

---

**Autor:** Ryan Reynald  
**Projeto:** Desafio DIO — Kali Linux e Medusa  
**Área:** Segurança da Informação e Cibersegurança