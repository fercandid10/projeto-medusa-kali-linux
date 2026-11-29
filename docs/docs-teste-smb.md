# Relatório de Auditoria — Serviço SMB

## 1. Identificação

- Projeto: Simulação de Brute Force com Medusa e Kali Linux
- Ferramentas: SMBClient e Nmap
- Sistema de origem: Kali Linux
- Sistema de destino: Metasploitable 2
- IP de destino: 192.168.56.102
- Serviço: SMB/Samba
- Portas: 139 e 445

## 2. Objetivo

Identificar compartilhamentos SMB disponíveis no ambiente de laboratório e verificar informações expostas pelo serviço.

## 3. Ferramentas utilizadas

- SMBClient 4.24.6
- Nmap 7.99

## 4. Comandos utilizados

Consulta de compartilhamentos:

```bash
smbclient -L //192.168.56.102 -N
```

Identificação do serviço:

```bash
nmap -p 139,445 --script smb-os-discovery 192.168.56.102
```

## 5. Resultados obtidos

O SMBClient apresentou a mensagem Anonymous login successful.

Foram identificados os seguintes compartilhamentos:

- prints$
- tmp
- opt
- IPC$
- ADMIN$

O Nmap identificou as portas 139 e 445 abertas.

Informações adicionais:

- Sistema operacional identificado: Unix.
- Serviço Samba: versão 3.0.20-Debian.
- Nome do computador: metasploitable.
- Domínio: localdomain.

## 6. Análise de segurança

A aceitação de consultas anônimas merece avaliação, pois pode permitir a exposição de informações sobre compartilhamentos de rede.

Recomendações:

- Restringir acessos anônimos quando não forem necessários.
- Aplicar controle de acesso aos compartilhamentos.
- Utilizar autenticação adequada.
- Manter o Samba atualizado.
- Monitorar acessos e tentativas de autenticação.

## 7. Evidências

- evidencias/reconhecimento-smb.txt
- evidencias/nmap-smb.txt
- images/teste-smb.png

## 8. Conclusão

O reconhecimento identificou compartilhamentos SMB disponíveis e confirmou a aceitação de consulta anônima no ambiente de laboratório.

Os resultados demonstram a importância de configurar corretamente permissões, autenticação e exposição de serviços de compartilhamento.
