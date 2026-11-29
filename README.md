# 🛡️ PROJETO MEDUSA
### Auditoria de Segurança e Análise de Vulnerabilidades

![Linux](https://img.shields.io/badge/OS-Kali_Linux-blue?logo=kalilinux)
![Security](https://img.shields.io/badge/Focus-Cybersecurity-red)
![Tools](https://img.shields.io/badge/Tools-Nmap%20%7C%20Nikto%20%7C%20DVWA-green)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-success)

## 📌 Sobre o projeto

O Projeto Medusa é um laboratório prático de auditoria de segurança desenvolvido com Kali Linux e Metasploitable2.

O objetivo é identificar serviços expostos, analisar configurações inseguras, executar testes controlados de vulnerabilidade e documentar os resultados encontrados.

O projeto foi desenvolvido em ambiente laboratorial isolado, com finalidade educacional.

## 🎯 Objetivos

- Realizar reconhecimento de rede.
- Identificar portas e serviços ativos.
- Analisar serviços e versões.
- Identificar vulnerabilidades em aplicações web.
- Executar testes controlados de segurança.
- Registrar evidências técnicas.
- Documentar recomendações de correção.

## 🖥️ Ambiente utilizado

| Componente | Descrição |
|---|---|
| Sistema operacional | Kali Linux |
| Máquina de testes | Metasploitable2 |
| IP do laboratório | 192.168.56.102 |
| Aplicação web | DVWA |
| Repositório | GitHub |

## 🧰 Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Nmap | Reconhecimento e enumeração |
| Nikto | Análise de segurança HTTP |
| cURL | Inspeção de respostas HTTP |
| DVWA | Testes de vulnerabilidades web |
| Git | Controle de versão |
| GitHub | Armazenamento e documentação |

## 🔎 Atividades realizadas

### 1. Reconhecimento e enumeração

Identificação do host, portas abertas e serviços disponíveis.

Portas identificadas:

- 21 — FTP
- 22 — SSH
- 23 — Telnet
- 25 — SMTP
- 53 — DNS
- 80 — HTTP
- 111 — RPCBind

### 2. Análise HTTP

Identificação de tecnologias, diretórios expostos, métodos HTTP e configurações potencialmente inseguras.

### 3. SQL Injection

Teste controlado na aplicação DVWA, demonstrando a possibilidade de manipulação de consultas SQL.

### 4. XSS Reflected

Teste de execução de JavaScript por meio de entrada refletida pela aplicação.

### 5. XSS Stored

Teste de armazenamento de conteúdo JavaScript em formulário de comentários, com execução posterior na exibição da página.

### 6. Análise FTP e SMB

Reconhecimento dos serviços e documentação dos resultados obtidos no ambiente de laboratório.

## 📁 Estrutura do projeto

```text
projeto-medusa/
│
├── README.md
├── RELATORIO_FINAL.md
│
├── docs/
│   ├── docs-teste-dvwa.md
│   ├── docs-teste-ftp.md
│   └── docs-teste-smb.md
│
├── evidencias/
│   ├── auditoria-http.txt
│   ├── http-metodos.txt
│   ├── nikto-http.txt
│   ├── nmap-servicos.txt
│   ├── nmap-smb.txt
│   ├── reconhecimento.txt
│   ├── reconhecimento-smb.txt
│   ├── resultado-ftp.txt
│   ├── sql-injection-dvwa.txt
│   ├── xss-reflected.txt
│   └── xss-stored.txt
│
├── images/
│
└── wordlists/
```

## 🛡️ Recomendações de segurança

- Utilizar consultas SQL parametrizadas.
- Implementar validação e sanitização de entradas.
- Aplicar codificação de saída contra XSS.
- Desabilitar serviços e acessos desnecessários.
- Atualizar sistemas e serviços legados.
- Restringir acesso a diretórios e informações sensíveis.
- Implementar cabeçalhos HTTP de segurança.

## 📊 Resultados

O laboratório permitiu identificar e demonstrar vulnerabilidades de SQL Injection e Cross-Site Scripting, além de serviços expostos e configurações potencialmente inseguras.

As evidências e os resultados detalhados estão disponíveis no diretório `evidencias/` e no relatório técnico final.

## 📚 Documentação

Consulte o arquivo [RELATORIO_FINAL.md](RELATORIO_FINAL.md) para conhecer a metodologia, os resultados e as recomendações da auditoria.

## ⚠️ Aviso legal

Este projeto foi desenvolvido exclusivamente para fins educacionais, em ambiente de laboratório controlado.

Não utilize as técnicas apresentadas contra sistemas, redes ou aplicações sem autorização expressa.

---

**Projeto Medusa — Estudos práticos em Cybersecurity e Pentest.**
