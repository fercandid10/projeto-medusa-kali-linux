# PROJETO MEDUSA
## Relatório Técnico de Auditoria de Segurança

**Data:** 29/11/2026  
**Responsável:** Fernando  
**Ambiente:** Kali Linux  
**Máquina auditada:** Metasploitable2  
**Endereço IP:** 192.168.56.102

---

## 1. OBJETIVO

O Projeto Medusa tem como objetivo realizar uma auditoria de segurança em um ambiente controlado, identificando vulnerabilidades, serviços expostos e possíveis falhas de configuração.

A atividade busca desenvolver conhecimentos práticos em reconhecimento, enumeração, análise de vulnerabilidades e documentação técnica.

## 2. AMBIENTE E FERRAMENTAS

- Kali Linux
- Metasploitable2
- Nmap
- Nikto
- cURL
- Git e GitHub
- DVWA
- Terminal Linux

## 3. METODOLOGIA

A auditoria foi dividida nas seguintes etapas:

1. Reconhecimento do ambiente.
2. Identificação de portas e serviços.
3. Enumeração de serviços de rede.
4. Análise do servidor HTTP.
5. Identificação de vulnerabilidades.
6. Execução de testes controlados.
7. Registro das evidências.
8. Documentação dos resultados.

## 4. RESULTADOS DO RECONHECIMENTO

O reconhecimento identificou o host 192.168.56.102 ativo.

Foram identificados os seguintes serviços:

| Porta | Serviço |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | RPCBind |

Também foram identificadas informações sobre versões dos serviços e tecnologias utilizadas.

## 5. ANÁLISE DE VULNERABILIDADES

### 5.1 FTP

Foi identificado o serviço vsftpd 2.3.4 na porta 21.

O reconhecimento identificou a possibilidade de acesso FTP anônimo e foram registrados resultados de testes de autenticação.

**Risco:** exposição indevida de arquivos e informações.

### 5.2 Servidor HTTP

Foi identificado Apache 2.2.8 com PHP 5.2.4.

A análise com Nikto identificou configurações potencialmente inseguras, diretórios listáveis e informações expostas.

### 5.3 SQL Injection

Na aplicação DVWA, foi realizado um teste controlado de SQL Injection.

O envio de uma condição lógica verdadeira permitiu retornar múltiplos registros de usuários.

**Resultado:** vulnerabilidade confirmada no nível de segurança utilizado no laboratório.

### 5.4 XSS Reflected

Foi realizado um teste de Cross-Site Scripting Reflected.

O navegador executou um código JavaScript de demonstração, exibindo uma mensagem de alerta identificada como Medusa.

**Resultado:** vulnerabilidade confirmada.

### 5.5 XSS Stored

Foi realizado um teste no formulário de comentários da aplicação DVWA.

O código JavaScript foi armazenado e posteriormente executado quando o conteúdo foi exibido.

**Resultado:** vulnerabilidade confirmada.

### 5.6 SMB

Foram realizados procedimentos de reconhecimento e enumeração do serviço SMB, com registro dos resultados nos arquivos de evidência.

## 6. CLASSIFICAÇÃO DOS RISCOS

| Vulnerabilidade | Classificação preliminar |
|---|---|
| SQL Injection | Alta |
| XSS Stored | Alta |
| XSS Reflected | Média |
| FTP e autenticação | Média |
| Exposição de informações HTTP | Média |
| Serviços legados | Média |

As classificações são avaliações qualitativas preliminares, não substituindo uma análise formal de impacto e exploração.

## 7. RECOMENDAÇÕES

- Utilizar consultas parametrizadas para prevenir SQL Injection.
- Implementar validação e sanitização de entradas.
- Aplicar codificação de saída para prevenir XSS.
- Restringir o acesso FTP e desabilitar autenticação anônima quando desnecessária.
- Atualizar serviços e sistemas operacionais antigos.
- Restringir diretórios e arquivos sensíveis.
- Implementar cabeçalhos de segurança HTTP.
- Monitorar logs e tentativas de autenticação.

## 8. EVIDÊNCIAS

As evidências técnicas estão armazenadas no diretório `evidencias/` do projeto.

Entre os arquivos registrados estão:

- auditoria-http.txt
- http-metodos.txt
- nikto-http.txt
- nmap-servicos.txt
- nmap-smb.txt
- reconhecimento-smb.txt
- reconhecimento.txt
- resultado-ftp.txt
- sql-injection-dvwa.txt
- xss-reflected.txt
- xss-stored.txt

## 9. CONCLUSÃO

O Projeto Medusa permitiu executar uma auditoria prática em um ambiente controlado, utilizando ferramentas de reconhecimento e análise de segurança.

Os testes demonstraram vulnerabilidades de SQL Injection e Cross-Site Scripting, além de identificarem serviços expostos e configurações potencialmente inseguras.

A atividade proporcionou experiência prática com Kali Linux, Nmap, Nikto, cURL, DVWA e Git, fortalecendo conhecimentos fundamentais de segurança ofensiva e análise de vulnerabilidades.

**Projeto Medusa — Auditoria de Segurança com Kali Linux.**
