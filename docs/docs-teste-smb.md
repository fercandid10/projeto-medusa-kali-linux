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

## 6. Análise de segurança

A auditoria identificou que o serviço SMB aceita conexões anônimas, permitindo a enumeração de compartilhamentos sem autenticação convencional.

**Informações identificadas:**
- Sistema operacional: Unix.
- Serviço Samba: versão 3.0.20-Debian.
- Nome do computador: metasploitable.
- Domínio: localdomain.
- Portas identificadas: 139 e 445.

A configuração pode facilitar o reconhecimento da infraestrutura e a exposição de informações internas. A extensão do acesso aos arquivos depende das permissões configuradas em cada compartilhamento.

## 7. Recomendações de segurança

- Desabilitar o acesso anônimo quando não for necessário.
- Exigir autenticação para acessar compartilhamentos.
- Aplicar permissões individuais aos usuários.
- Restringir o acesso às portas 139 e 445.
- Monitorar conexões e tentativas de acesso não autorizado.
- Manter o Samba atualizado.

## 8. Evidências

- evidencias/reconhecimento-smb.txt
- evidencias/nmap-smb.txt
- images/teste-smb.png

## 9. Conclusão

O teste demonstrou que o serviço SMB do Metasploitable 2 permite conexão anônima e enumeração de compartilhamentos.

Os resultados evidenciam a importância de configurar corretamente as permissões, autenticação e exposição dos serviços de rede.

**Observação:** Teste realizado exclusivamente em ambiente laboratorial controlado.
