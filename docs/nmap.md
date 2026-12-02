# Registro de enumeração inicial com Nmap

## Objetivo

Identificar as portas selecionadas e tentar reconhecer os serviços e suas versões no Metasploitable 2 do laboratório.

## Comando

```bash
nmap -n -sV -p 21,22,80,445,139 192.168.56.102
```

## Parâmetros

- `-n`: não realiza resolução DNS.
- `-sV`: tenta identificar o serviço e sua versão.
- `-p`: seleciona as portas TCP que serão verificadas.

## Resultado observado

| Porta | Serviço | Resultado do Nmap |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 80/tcp | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/tcp | NetBIOS/SMB | Samba smbd 3.X–4.X (WORKGROUP) |
| 445/tcp | SMB | Samba smbd 3.X–4.X (WORKGROUP) |

## Observação sobre o DNS

Sem `-n`, o Nmap abortou com uma asserção interna reportada em `massdns.cc`. A execução com `-n` terminou normalmente. Isso contornou o problema observado, mas não é diagnóstico definitivo da causa.

## Interpretação

O scan demonstrou que o host estava acessível e que as cinco portas selecionadas respondiam como abertas. As versões e banners são informações iniciais para orientar enumeração posterior. Não são, por si só, comprovação de vulnerabilidade.

## Próximas atividades

- Enumerar protocolos, informações do sistema e compartilhamentos SMB.
- Registrar comandos e saídas sanitizadas.
- Relacionar os achados a medidas de mitigação.
