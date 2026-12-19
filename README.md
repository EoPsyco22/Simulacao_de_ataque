# Estudo sobre ataques de força bruta com Medusa em ambiente controlado

## Sobre o projeto

Este projeto faz parte de um desafio de código da **DIO**. Nele, meu objetivo foi estudar como funcionam os ataques de força bruta e o *password spraying*, entendendo como essas técnicas podem ser aplicadas a diferentes serviços, como FTP, aplicações Web e SMB.

Para organizar o estudo, usei como referência o **Kali Linux**, a ferramenta **Medusa** e dois ambientes criados para aprendizado e testes de segurança: **Metasploitable 2** e **DVWA**.

A ideia deste README é registrar o que pesquisei, explicar os comandos que seriam utilizados em cada cenário e mostrar também quais cuidados ajudam a proteger sistemas contra esse tipo de ataque.

> **Uma observação importante:** este desafio foi desenvolvido como um estudo teórico documentado. No momento, eu estava sem acesso a um computador que permitisse executar as máquinas virtuais pelo VirtualBox, então não consegui montar o laboratório e realizar os testes na prática. Por isso, os comandos e resultados apresentados neste documento representam o procedimento planejado e o comportamento esperado, com base nas documentações consultadas. Não estou apresentando resultados simulados como se fossem capturas de testes reais.

> **Uso responsável:** todos os procedimentos descritos aqui devem ser utilizados somente em laboratórios próprios, isolados e com autorização. Para este estudo, o ambiente planejado utiliza máquinas vulneráveis destinadas justamente a testes. Tentar acessar sistemas de terceiros sem autorização é ilegal e pode trazer consequências sérias.

---

## Sumário

- [Objetivo](#objetivo)
- [Ambiente de teste planejado](#ambiente-de-teste-planejado)
- [Ferramentas utilizadas no estudo](#ferramentas-utilizadas-no-estudo)
- [Preparação do laboratório](#preparação-do-laboratório)
- [Cenário 1 — Ataque de força bruta em FTP](#cenário-1--ataque-de-força-bruta-em-ftp)
- [Cenário 2 — Tentativas automatizadas no DVWA](#cenário-2--tentativas-automatizadas-no-dvwa)
- [Cenário 3 — Password spraying em SMB](#cenário-3--password-spraying-em-smb)
- [Wordlists](#wordlists)
- [Resultados esperados](#resultados-esperados)
- [Como se proteger](#como-se-proteger)
- [O que aprendi com o desafio](#o-que-aprendi-com-o-desafio)
- [Próximos passos](#próximos-passos)
- [Referências](#referências)

---

## Objetivo

O principal objetivo foi entender como funcionam os ataques de força bruta e *password spraying*, além de conhecer melhor a ferramenta Medusa e seus módulos.

Durante a pesquisa, procurei entender três situações:

- Como testar combinações de usuários e senhas em um serviço FTP.
- Como funciona a automação de tentativas de login em um formulário Web.
- Como o *password spraying* pode ser utilizado em serviços SMB.

Além de estudar como essas técnicas funcionam, também quis identificar os riscos envolvidos e conhecer formas de evitar que esse tipo de tentativa comprometa um sistema.

## Ambiente de teste planejado

Para realizar os testes na prática, o laboratório seria montado utilizando máquinas virtuais no VirtualBox. A proposta é manter tudo em uma rede interna do tipo **Host-only**, evitando que o tráfego dos testes alcance a rede local ou a internet.

| Máquina | Função | IP de exemplo |
|---|---|---|
| Kali Linux | Máquina utilizada para os testes | `192.168.56.10` |
| Metasploitable 2 | Alvo vulnerável para FTP e SMB | `192.168.56.20` |
| DVWA | Aplicação Web vulnerável para os testes de login | `192.168.56.20` ou `192.168.56.30` |

### Topologia planejada

```text
[ Kali Linux ]  <---- Rede Host-only (vboxnet0) ---->  [ Metasploitable 2 / DVWA ]
192.168.56.10                                      192.168.56.20
```

Os endereços IP são exemplos para representar a organização do laboratório. Eles podem mudar de acordo com a configuração da rede virtual.

## Ferramentas utilizadas no estudo

Estas foram as principais ferramentas e ambientes que pesquisei para desenvolver o desafio:

| Ferramenta | Para que serve no projeto |
|---|---|
| **Kali Linux** | Distribuição Linux bastante utilizada em estudos de segurança e testes de intrusão. |
| **Medusa** | Ferramenta que automatiza tentativas de autenticação e oferece módulos para diferentes serviços. |
| **Nmap** | Utilizado para identificar portas abertas e descobrir quais serviços estão ativos em uma máquina. |
| **Metasploitable 2** | Máquina virtual propositalmente vulnerável, desenvolvida para fins educacionais. |
| **DVWA** | Aplicação Web vulnerável por design, utilizada para estudar falhas comuns de segurança. |
| **enum4linux** | Ferramenta que permite coletar informações de ambientes SMB, como usuários, grupos e compartilhamentos. |

Escolhi essas ferramentas porque elas permitem estudar diferentes pontos de uma mesma situação: primeiro identificar os serviços disponíveis, depois entender como as tentativas de autenticação funcionam e, por fim, analisar como essas falhas podem ser evitadas.

---

## Preparação do laboratório

Caso eu tivesse acesso ao computador para executar o laboratório, seguiria esta sequência:

**1. Criar as máquinas virtuais**

Instalaria o Kali Linux e o Metasploitable 2 no VirtualBox. A DVWA também seria disponibilizada para os testes relacionados à aplicação Web.

**2. Configurar a rede**

As máquinas seriam conectadas a uma rede **Host-only**, garantindo que a comunicação acontecesse somente entre os equipamentos do laboratório.

**3. Verificar a conexão**

A partir do Kali Linux, seria possível testar a comunicação com a máquina de destino:

```bash
ping 192.168.56.20
```

**4. Identificar os serviços disponíveis**

Com o Nmap, faria o reconhecimento das portas e versões dos serviços:

```bash
nmap -sV -p- 192.168.56.20
```

Com base na documentação do Metasploitable 2, é esperado encontrar serviços como FTP na porta 21, SSH na porta 22, HTTP na porta 80 e SMB nas portas 139 e 445, entre outros.

**5. Separar os serviços para cada cenário**

Depois do reconhecimento, os estudos seriam organizados em três partes:

- FTP: porta 21.
- SMB: portas 139 e 445.
- DVWA: aplicação Web acessada por HTTP, normalmente na porta 80.

---

## Cenário 1 — Ataque de força bruta em FTP

O primeiro cenário aborda o serviço FTP do Metasploitable 2. A proposta é entender como o Medusa utiliza uma lista de usuários e outra de senhas para testar combinações de credenciais.

O comando planejado seria:

```bash
medusa -h 192.168.56.20 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp
```

### Entendendo o comando

- `-h`: informa o endereço do host que será testado.
- `-U`: indica o arquivo que contém a lista de usuários.
- `-P`: indica o arquivo com as possíveis senhas.
- `-M`: define o módulo utilizado. Nesse caso, o módulo FTP.

A lógica da força bruta é testar diferentes combinações até encontrar uma credencial que seja aceita pelo serviço. Quando uma combinação funciona, o Medusa pode apresentar uma mensagem como `ACCOUNT FOUND`.

Como exemplo didático, a documentação do Metasploitable 2 apresenta a credencial padrão `msfadmin:msfadmin`.

Caso o teste fosse executado e uma credencial válida fosse identificada, o próximo passo seria verificar o acesso manualmente:

```bash
ftp 192.168.56.20
```

Esse cenário ajuda a demonstrar por que manter senhas padrão ou muito simples representa um risco para qualquer serviço que permita autenticação.

---

## Cenário 2 — Tentativas automatizadas no DVWA

No segundo cenário, o foco deixa de ser um serviço FTP e passa a ser um formulário de login em uma aplicação Web.

Para isso, foi escolhido o **DVWA (Damn Vulnerable Web Application)**, que permite estudar vulnerabilidades em um ambiente criado para esse propósito.

O Medusa possui o módulo `web-form`, utilizado para trabalhar com formulários Web. Diferentemente do cenário anterior, aqui é necessário conhecer os campos enviados pelo formulário e identificar a mensagem que aparece quando o login falha.

Comando planejado:

```bash
medusa -h 192.168.56.20 -U wordlists/users.txt -P wordlists/passwords.txt \
-M web-form \
-m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed"
```

### Alguns detalhes importantes

- É necessário identificar o endereço correto da página de login.
- Os nomes dos campos precisam corresponder aos utilizados pelo formulário.
- A opção `^USER^` representa o usuário que será testado.
- A opção `^PASS^` representa a senha utilizada na tentativa.
- `F=Login failed` indica o texto que o Medusa deve reconhecer como sinal de falha.

Essas informações podem ser verificadas analisando o formulário pelo navegador, pelo DevTools ou por ferramentas como o Burp Suite.

Também é importante considerar que alguns níveis de segurança e mecanismos de proteção do DVWA podem exigir informações adicionais, como cookies de sessão ou tokens CSRF.

### Comparação com o Hydra

Durante a pesquisa, também encontrei o Hydra, outra ferramenta utilizada para automatizar testes de autenticação. O comando abaixo aparece como uma alternativa para estudar esse tipo de formulário:

```bash
hydra -L wordlists/users.txt -P wordlists/passwords.txt 192.168.56.20 http-form-post \
"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:Login failed"
```

A intenção de citar o Hydra é mostrar que existem ferramentas diferentes para trabalhar com cenários parecidos, cada uma com seus próprios parâmetros e formas de configuração.

**Resultado esperado:** considerando o cenário de teste e a credencial padrão documentada do DVWA (`admin:password`), o Medusa indicaria sucesso caso essa combinação estivesse presente nas listas e fosse aceita pelo formulário.

---

## Cenário 3 — Password spraying em SMB

O terceiro cenário apresenta uma técnica um pouco diferente: o **password spraying**.

Na força bruta tradicional, várias senhas são testadas contra uma conta. Já no password spraying, a ideia é utilizar uma quantidade pequena de senhas contra vários usuários.

Essa diferença é importante porque muitas organizações possuem mecanismos que bloqueiam uma conta depois de várias tentativas de login incorretas. O password spraying tenta reduzir a quantidade de tentativas feitas contra cada usuário, embora continue sendo uma técnica de ataque e também possa ser detectada.

### 1. Estudo da enumeração de usuários

Antes de entender as tentativas de autenticação, é necessário conhecer o serviço SMB e as informações que podem ficar expostas por uma configuração inadequada.

Uma das ferramentas pesquisadas para essa etapa foi o enum4linux:

```bash
enum4linux -U 192.168.56.20
```

Outra possibilidade, utilizando o smbclient, seria:

```bash
smbclient -L //192.168.56.20 -N
```

O parâmetro `-N` indica que a conexão será tentada sem o envio de uma senha.

**O que se espera observar:** dependendo da configuração do serviço SMB, podem ser exibidas informações sobre compartilhamentos e outros dados disponíveis sem autenticação. A exposição dessas informações representa um risco, pois pode facilitar o reconhecimento do ambiente por alguém mal-intencionado.

### 2. Entendendo o password spraying

O comando abaixo representa a estrutura estudada para utilizar uma senha contra uma lista de usuários:

```bash
medusa -h 192.168.56.20 -U wordlists/users.txt -p "senha123" -M smbnt
```

Nesse caso:

- `-U` recebe a lista de usuários.
- `-p` define uma senha única.
- `-M smbnt` seleciona o módulo relacionado à autenticação SMB/NTLM.

### 3. Exemplo de automação documentado

Durante o estudo, também analisei como um script Bash poderia organizar a leitura de uma lista de senhas, executando uma rodada por vez:

```bash
#!/bin/bash

# scripts/smb_spray.sh

for senha in $(cat wordlists/passwords.txt); do
  echo "[*] Testando senha: $senha"
  medusa -h 192.168.56.20 -U wordlists/users.txt -p "$senha" -M smbnt
  sleep 30
done
```

O intervalo de 30 segundos entre as rodadas foi incluído como exemplo de controle do ritmo das tentativas. Isso não garante que uma conta não será bloqueada: as políticas de segurança e os mecanismos de detecção do serviço continuam sendo determinantes.

---

## Wordlists

As *wordlists* são arquivos de texto que armazenam possíveis nomes de usuários e senhas. Elas são utilizadas pelas ferramentas para organizar os dados que serão considerados durante os testes.

Para este estudo, foram planejadas listas pequenas e simples, com finalidade didática, dentro da pasta [`/wordlists`](./wordlists).

**`users.txt`**

Contém exemplos de nomes de usuários comuns ou padrões, como:

```text
msfadmin
admin
root
```

**`passwords.txt`**

Contém exemplos de senhas fracas e previsíveis, como:

```text
123456
password
msfadmin
```

O objetivo de utilizar listas pequenas é facilitar o entendimento do processo, sem transformar o estudo em uma atividade focada em grandes volumes de tentativas.

Também pesquisei a `rockyou.txt`, uma wordlist conhecida que pode ser encontrada no Kali Linux, normalmente em `/usr/share/wordlists/`. Ela é um exemplo de lista maior utilizada em estudos de segurança.

---

## Resultados esperados

Como não foi possível executar o laboratório fisicamente, não tenho capturas de tela ou resultados reais dos comandos. Para não confundir quem estiver lendo, organizei abaixo o que seria esperado observar com base na documentação das ferramentas e dos ambientes utilizados.

| Comando / ferramenta | Resultado esperado |
|---|---|
| `nmap -sV -p- 192.168.56.20` | Identificação das portas abertas e das versões dos serviços encontrados. |
| Medusa com módulo FTP | Indicação de uma credencial válida, caso uma combinação aceita pelo serviço seja encontrada. |
| Medusa com módulo `web-form` | Identificação de uma autenticação aceita pelo formulário, considerando os campos e as respostas configurados corretamente. |
| `enum4linux -U` | Exibição das informações de usuários disponíveis para enumeração, dependendo da configuração SMB. |
| Medusa com módulo `smbnt` | Resultado das tentativas de autenticação realizadas no cenário SMB. |

Se eu conseguir montar o laboratório futuramente, pretendo atualizar esta parte com evidências reais, como capturas de tela dos comandos e dos resultados.

A organização das imagens poderá seguir este padrão:

```markdown
![Nmap scan dos serviços abertos](./images/nmap-scan.png)

![Medusa encontrando credencial FTP válida](./images/medusa-ftp.png)

![Login confirmado no DVWA](./images/dvwa-login.png)

![Enumeração de usuários SMB](./images/smb-enum.png)
```

---

## Como se proteger

Uma das partes mais importantes do estudo foi entender que conhecer as técnicas de ataque também ajuda a pensar em formas de defesa.

Cada serviço apresenta riscos diferentes, mas algumas medidas podem dificultar bastante as tentativas de acesso não autorizado.

| Serviço / situação | Risco | Medidas de proteção |
|---|---|---|
| FTP | Uso de credenciais padrão ou fracas e ausência de limite de tentativas. | Desabilitar login anônimo, utilizar senhas fortes, preferir SFTP/FTPS e configurar bloqueios com ferramentas como fail2ban. |
| Aplicação Web | Formulário vulnerável a tentativas automatizadas. | Implementar rate limiting, CAPTCHA quando adequado, bloqueios temporários e autenticação multifator. |
| SMB | Exposição de informações e utilização de senhas fracas. | Desabilitar sessões anônimas quando não forem necessárias, aplicar políticas de senha e monitorar tentativas de autenticação. |
| Ambiente geral | Falta de visibilidade sobre atividades suspeitas. | Centralizar logs, configurar alertas e utilizar soluções de monitoramento e detecção. |

### Boas práticas que vale destacar

- Utilizar senhas fortes e diferentes para cada serviço.
- Ativar autenticação multifator sempre que possível.
- Limitar e monitorar tentativas de autenticação.
- Manter os serviços e sistemas atualizados.
- Desativar recursos de acesso anônimo que não sejam necessários.
- Separar serviços e máquinas em redes adequadamente protegidas.
- Conceder aos usuários somente as permissões necessárias.
- Acompanhar os logs para identificar comportamentos fora do normal.

Não existe uma única configuração que resolva todos os problemas. A segurança depende da combinação de boas práticas, monitoramento e manutenção constante.

---

## O que aprendi com o desafio

Esse desafio me ajudou a entender melhor como funcionam algumas técnicas utilizadas em testes de segurança e por que a autenticação é uma parte tão importante na proteção de sistemas.

Um dos pontos que mais chamou minha atenção foi a diferença entre força bruta e password spraying. Antes de pesquisar, eu não tinha tão clara a forma como essas duas técnicas se diferenciam e como o volume de tentativas pode influenciar os mecanismos de bloqueio e detecção.

Também consegui conhecer melhor os módulos do Medusa. Cada serviço exige uma configuração diferente, principalmente no caso de formulários Web, em que é necessário entender como os dados são enviados e como a aplicação informa que uma autenticação falhou.

Outro aprendizado importante foi perceber que uma falha aparentemente simples, como manter uma senha padrão ou permitir a enumeração de informações sem autenticação, pode facilitar bastante o trabalho de alguém tentando comprometer um ambiente.

Mesmo sem conseguir executar o laboratório na prática desta vez, procurei documentar o processo com transparência e estudar o funcionamento esperado de cada ferramenta. Para mim, essa etapa também foi importante, porque me permitiu entender o objetivo de cada comando antes de tentar reproduzi-lo.

## Próximos passos

Quando tiver acesso a um computador adequado, pretendo continuar este estudo montando o laboratório no VirtualBox e realizando os testes em ambiente isolado.

Os próximos passos serão:

1. Instalar e configurar as máquinas virtuais.
2. Validar a comunicação entre elas.
3. Executar o reconhecimento com Nmap.
4. Reproduzir os três cenários estudados.
5. Registrar as saídas reais dos comandos.
6. Adicionar capturas de tela e atualizar a documentação com os resultados obtidos.

Assim, será possível complementar a parte teórica com evidências práticas e comparar o comportamento observado com aquilo que foi estudado.

---

## Referências

As fontes abaixo foram utilizadas como base para estudar as ferramentas e os ambientes citados:

- [Kali Linux — Site oficial](https://www.kali.org/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa — Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — Manual oficial](https://nmap.org/book/)
- [Metasploitable 2 — Documentação da Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)

---

**Projeto desenvolvido como parte do Bootcamp/Trilha de Segurança da Informação da [DIO](https://www.dio.me/).**
