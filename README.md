# Auditoria de Segurança: Simulação de Ataques de Força Bruta com Kali Linux e Medusa

![Kali
Linux](https://img.shields.io/badge/Kali%20Linux-Pentest-blue?logo=kalilinux)
![Medusa](https://img.shields.io/badge/Tool-Medusa-red)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Lab-blue?logo=virtualbox)
![Security](https://img.shields.io/badge/Área-Cibersegurança-black)
![Status](https://img.shields.io/badge/Projeto-Educacional-green)

## 1. Sobre o projeto

Este projeto tem como objetivo estudar e compreender ataques de força
bruta (*Brute Force*) em ambientes controlados, utilizando o Kali Linux
e a ferramenta Medusa.

A atividade faz parte de um desafio prático da DIO, com foco em
segurança da informação, análise de vulnerabilidades, auditoria de
serviços e aplicação de medidas preventivas.

Durante o desenvolvimento, são estudados cenários envolvendo os
protocolos FTP e SMB, além de formulários de autenticação web utilizando
o DVWA.

Todos os cenários propostos devem ser realizados exclusivamente em
ambientes virtuais próprios e autorizados.

## 2. Objetivos

-   Compreender o funcionamento dos ataques de força bruta.
-   Conhecer a ferramenta Medusa e suas funcionalidades.
-   Estudar vulnerabilidades em mecanismos de autenticação.
-   Identificar riscos relacionados a senhas fracas.
-   Conhecer técnicas de password spraying.
-   Analisar possíveis falhas em serviços FTP, SMB e aplicações web.
-   Desenvolver conhecimentos de auditoria de segurança.
-   Identificar medidas de proteção contra tentativas de acesso não
    autorizado.

## 3. Tecnologias e ferramentas utilizadas

  -----------------------------------------------------------------------
  Ferramenta                          Finalidade
  ----------------------------------- -----------------------------------
  Kali Linux                          Sistema operacional utilizado para
                                      estudos de segurança.

  Medusa                              Ferramenta de auditoria de
                                      autenticação.

  Metasploitable 2                    Máquina virtual vulnerável para
                                      laboratório.

  DVWA                                Aplicação web intencionalmente
                                      vulnerável.

  VirtualBox                          Virtualização dos ambientes.

  GitHub                              Documentação e compartilhamento do
                                      projeto.
  -----------------------------------------------------------------------

## 4. Configuração do laboratório

O laboratório é composto por máquinas virtuais isoladas, permitindo
estudar vulnerabilidades sem colocar sistemas reais em risco.

### Ambiente proposto

**Máquina 1 --- Kali Linux** - Sistema utilizado para realizar os
estudos. - Ferramentas de análise e auditoria. - Medusa instalada.

**Máquina 2 --- Metasploitable 2** - Sistema propositalmente
vulnerável. - Utilizado para estudar serviços de rede. - Ambiente de
testes para FTP e SMB.

**Aplicação complementar --- DVWA** - Aplicação web vulnerável. -
Utilizada para compreender falhas de autenticação. - Permite estudar
mecanismos de proteção.

### Configuração de rede

As máquinas devem utilizar uma rede virtual isolada, preferencialmente
uma rede interna ou Host-Only, conforme a necessidade do laboratório.

O objetivo é permitir a comunicação entre as máquinas virtuais sem expor
os serviços vulneráveis à internet.

## 5. Conhecendo a ferramenta Medusa

O Medusa é uma ferramenta de auditoria de autenticação que permite
avaliar a resistência de serviços de rede a tentativas automatizadas de
autenticação.

Entre os protocolos e serviços que podem ser estudados estão:

-   FTP
-   SMB
-   SSH
-   HTTP
-   Outros serviços compatíveis com seus módulos.

A ferramenta é importante para compreender os riscos de autenticação com
senhas fracas e a necessidade de implementar mecanismos de proteção.

## 6. Cenários estudados

### 6.1. FTP --- File Transfer Protocol

O FTP é um protocolo utilizado para transferência de arquivos entre
computadores.

**Objetivo do estudo:**

Compreender os riscos de autenticação em serviços FTP e avaliar como
senhas fracas podem comprometer a segurança de um servidor.

**Pontos analisados:** - Funcionamento da autenticação FTP. -
Importância de senhas fortes. - Riscos de credenciais previsíveis. -
Proteção do serviço de transferência de arquivos.

**Medidas de prevenção:** - Utilizar SFTP ou FTPS quando apropriado. -
Desabilitar contas desnecessárias. - Aplicar senhas fortes. - Restringir
o acesso ao serviço. - Monitorar tentativas de autenticação.

### 6.2. DVWA --- Damn Vulnerable Web Application

O DVWA é uma aplicação web desenvolvida para fins educacionais,
permitindo estudar diferentes vulnerabilidades de aplicações web.

**Objetivo do estudo:**

Compreender como formulários de autenticação podem apresentar falhas
quando não possuem mecanismos adequados de proteção.

**Pontos analisados:** - Funcionamento dos formulários de login. -
Validação de credenciais. - Proteção contra tentativas automatizadas. -
Importância do controle de sessões.

**Medidas de prevenção:** - Implementar limitação de tentativas. -
Utilizar autenticação multifator (MFA). - Aplicar proteção contra
automação abusiva. - Registrar tentativas suspeitas. - Utilizar
armazenamento seguro de senhas.

### 6.3. SMB --- Server Message Block

O SMB é um protocolo utilizado para compartilhamento de arquivos,
impressoras e outros recursos em redes.

**Objetivo do estudo:**

Compreender os riscos associados à autenticação SMB, incluindo senhas
fracas e exposição indevida de informações sobre usuários.

**Pontos analisados:** - Funcionamento do protocolo SMB. - Controle de
acesso. - Enumeração de usuários. - Riscos do password spraying. -
Importância da proteção de credenciais.

**Medidas de prevenção:** - Utilizar senhas fortes e exclusivas. -
Desabilitar SMBv1. - Restringir o acesso às portas do serviço. -
Monitorar tentativas de autenticação. - Aplicar políticas de bloqueio e
detecção. - Utilizar autenticação multifator quando disponível.

## 7. Entendendo os ataques estudados

### Brute Force

É uma técnica que consiste em realizar diversas tentativas de
autenticação utilizando combinações de credenciais.

O objetivo de um atacante é encontrar uma combinação válida de usuário e
senha.

### Password Spraying

Consiste em testar uma quantidade reduzida de senhas comuns em
diferentes contas de usuário.

Diferentemente da força bruta tradicional, essa abordagem procura evitar
que muitas tentativas sejam concentradas em uma única conta.

### Wordlists

São listas de palavras utilizadas em auditorias de segurança e testes de
resistência de senhas.

Em um laboratório educacional, podem ser utilizadas listas pequenas e
controladas para demonstrar a importância de evitar senhas previsíveis.

## 8. Metodologia dos testes

Os estudos seguem uma metodologia organizada:

1.  Preparação das máquinas virtuais.
2.  Configuração da rede isolada.
3.  Identificação dos serviços disponíveis no laboratório.
4.  Estudo dos mecanismos de autenticação.
5.  Análise dos riscos relacionados a credenciais fracas.
6.  Avaliação dos mecanismos de proteção.
7.  Registro das evidências.
8.  Elaboração de recomendações de segurança.

Os testes de autenticação devem permanecer limitados às máquinas e
aplicações próprias do laboratório.

## 9. Evidências e resultados

Nesta seção serão adicionadas as capturas de tela e observações obtidas
durante a execução prática.

### Estrutura de evidências

``` text
images/
├── 01-kali-linux.png
├── 02-virtualbox.png
├── 03-configuracao-rede.png
├── 04-metasploitable.png
├── 05-medusa.png
├── 06-dvwa.png
└── 07-analise-resultados.png
```

### Registro dos resultados

  Cenário             Resultado observado
  ------------------- ----------------------------
  FTP                 \[Preencher após o teste\]
  DVWA                \[Preencher após o teste\]
  SMB                 \[Preencher após o teste\]
  Password Spraying   \[Preencher após o teste\]

**Observação:** os resultados devem representar somente testes
efetivamente realizados e documentados.

## 10. Recomendações de segurança

Com base nos conceitos estudados, algumas medidas são fundamentais para
reduzir os riscos de ataques contra mecanismos de autenticação:

-   Criar senhas fortes e exclusivas.
-   Evitar senhas previsíveis.
-   Implementar autenticação multifator.
-   Monitorar tentativas consecutivas de login.
-   Implementar limitação de tentativas de autenticação.
-   Manter sistemas e serviços atualizados.
-   Desabilitar serviços desnecessários.
-   Restringir permissões de usuários.
-   Utilizar ferramentas de monitoramento e detecção.
-   Criar políticas de segurança para gerenciamento de credenciais.

## 11. Aprendizados adquiridos

O desenvolvimento deste projeto permite aprofundar conhecimentos
importantes na área de cibersegurança, especialmente nos seguintes
assuntos:

-   Fundamentos de segurança da informação.
-   Administração e utilização do Kali Linux.
-   Auditoria de serviços de rede.
-   Funcionamento do FTP e SMB.
-   Segurança de aplicações web.
-   Conceitos de força bruta e password spraying.
-   Identificação de riscos em mecanismos de autenticação.
-   Importância de políticas de senhas.
-   Prevenção e mitigação de vulnerabilidades.
-   Documentação técnica de procedimentos.

## 12. Conclusão

A realização deste projeto demonstra a importância de compreender como
funcionam os mecanismos de autenticação e quais riscos podem surgir
quando não existem controles de segurança adequados.

O estudo do Kali Linux, Medusa, Metasploitable 2 e DVWA proporciona uma
experiência prática de aprendizado sobre auditoria de segurança e
análise de vulnerabilidades.

Além de compreender técnicas utilizadas em ataques contra credenciais, é
fundamental desenvolver conhecimentos sobre prevenção, monitoramento e
proteção de sistemas.

A segurança da informação não consiste apenas em identificar
vulnerabilidades, mas também em compreender como preveni-las e reduzir
seus impactos.

------------------------------------------------------------------------

## 13. Autor

**André**

Estudante de Tecnologia da Informação, com interesse em cibersegurança,
infraestrutura de redes, sistemas Linux e segurança da informação.

Este projeto foi desenvolvido como atividade prática de aprendizado na
plataforma DIO.

## 14. Referências

-   [DIO --- Digital Innovation One](https://www.dio.me/)
-   [Kali Linux --- Documentação oficial](https://www.kali.org/docs/)
-   [Medusa --- Projeto oficial](https://github.com/jmk-foofus/medusa)
-   [Metasploitable 2 ---
    Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
-   [DVWA --- Damn Vulnerable Web
    Application](https://github.com/digininja/DVWA)
-   [Oracle VirtualBox](https://www.virtualbox.org/)

------------------------------------------------------------------------

**Projeto educacional desenvolvido para fins de estudo e auditoria em
ambientes controlados e autorizados.**
