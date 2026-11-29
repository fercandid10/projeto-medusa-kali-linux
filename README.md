# Simulação de Ataques de Força Bruta com Medusa e Kali Linux

## Sobre o projeto

Este projeto foi desenvolvido como desafio prático da DIO.me, utilizando Kali Linux e Metasploitable 2 em um ambiente virtualizado e isolado.

O objetivo é estudar técnicas de auditoria de segurança, identificar configurações inadequadas e documentar os resultados obtidos.

## Ambiente utilizado

- Kali Linux
- Metasploitable 2
- Oracle VirtualBox
- Rede Host-Only
- Medusa
- Nmap
- SMBClient
- DVWA

## Cenários estudados

### 1. FTP
- Reconhecimento do serviço.
- Análise em ambiente de laboratório.
- Registro dos resultados.
- Documentação das recomendações de segurança.

### 2. SMB
- Identificação das portas 139 e 445.
- Reconhecimento dos compartilhamentos.
- Identificação das informações do Samba.
- Análise da autenticação anônima.

### 3. DVWA
- Acesso à aplicação web.
- Configuração do nível de segurança.
- Identificação do formulário de autenticação.
- Documentação do módulo Brute Force.

## Estrutura do projeto

```text
projeto-medusa/
├── README.md
├── docs/
├── evidencias/
├── images/
└── wordlists/
```

## Evidências

As capturas de tela e os resultados dos testes estão organizados nas pastas `images/` e `evidencias/`.

## Recomendações de segurança

- Utilizar senhas fortes.
- Implementar mecanismos de bloqueio de tentativas.
- Restringir acessos anônimos.
- Manter serviços atualizados.
- Monitorar eventos de autenticação.
- Aplicar controles de acesso adequados.

## Conclusão

O projeto proporcionou conhecimentos práticos sobre reconhecimento de serviços, auditoria de autenticação e identificação de configurações inseguras.

Todos os testes foram realizados em ambiente virtualizado e isolado, com finalidade exclusivamente educacional.

---

Projeto desenvolvido como desafio prático da DIO.me.
