# Relatório de Auditoria — Serviço FTP

## 1. Identificação do teste

- **Projeto:** Simulação de ataque de força bruta com Medusa e Kali Linux
- **Ferramenta:** Medusa
- **Sistema de origem:** Kali Linux
- **Sistema de destino:** Metasploitable 2
- **Endereço IP de destino:** 192.168.56.102
- **Serviço analisado:** FTP
- **Porta:** 21/TCP

## 2. Objetivo

Realizar um teste controlado de auditoria de autenticação no serviço FTP do Metasploitable 2, utilizando a ferramenta Medusa e uma pequena lista de senhas de laboratório.

O objetivo é demonstrar os riscos associados ao uso de credenciais fracas ou previsíveis.

## 3. Preparação

Foi criada uma wordlist contendo duas senhas de teste:

- senhaerrada123
- msfadmin

Arquivo utilizado:

`~/projeto-medusa/wordlists/ftp-test.txt`

## 4. Comando utilizado

```bash
medusa -h 192.168.56.102 -u msfadmin -P ~/projeto-medusa/wordlists/ftp-test.txt -M ftp -t 1 -f
```

## 5. Resultado obtido

O teste foi executado com sucesso utilizando a ferramenta Medusa 2.3.

Durante a auditoria, a ferramenta identificou uma credencial válida para o serviço FTP do Metasploitable 2.

- **Resultado:** Sucesso (SUCCESS).
- **Usuário identificado:** msfadmin.
- **Senha identificada:** msfadmin.
- **Serviço:** FTP.
- **Endereço de destino:** 192.168.56.102.
- **Data:** 29/11/2026.
- **Horário registrado:** 16:33:27.

A credencial padrão foi identificada na segunda tentativa da wordlist utilizada.

O resultado demonstra o risco associado à utilização de credenciais padrão e senhas previsíveis.

## 6. Evidências

Captura de tela do terminal demonstrando a execução do teste e o resultado obtido.

Arquivo sugerido:

`images/teste-ftp.png`

## 7. Análise de segurança

O uso de senhas previsíveis ou padrões facilita ataques de tentativa de autenticação.

Entre as medidas de proteção recomendadas estão:

- Utilizar senhas fortes e exclusivas.
- Desabilitar contas e credenciais padrão.
- Restringir o acesso ao serviço FTP.
- Preferir SFTP ou FTPS para transferência segura de arquivos.
- Monitorar tentativas de autenticação.
- Implementar mecanismos de bloqueio e limitação de tentativas.

## 8. Conclusão

O teste demonstra a importância de realizar auditorias periódicas nos serviços de rede e adotar políticas adequadas de autenticação.

Os resultados devem ser considerados dentro do ambiente de laboratório utilizado neste projeto.
