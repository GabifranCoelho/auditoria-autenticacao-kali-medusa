# Enumeração SMB

## Objetivo

Identificar quais dialetos/protocolos SMB são aceitos pelo Metasploitable 2 e, nas etapas seguintes, obter informações do ambiente e dos compartilhamentos disponibilizados.

## Ambiente

- Máquina de auditoria: Kali Linux.
- Alvo: Metasploitable 2.
- Rede: Host-Only do VirtualBox.
- IP do alvo observado: `192.168.56.102`.
- Portas investigadas: TCP 139 e 445.

Confirme o IP atual do alvo com `ip addr` antes de repetir os comandos.

## Etapa 1: identificar protocolos SMB

Comando executado:

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```

Resultado observado:

```text
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

Host script results:
| smb-protocols:
|   dialects:
|_    NT LM 0.12 (SMBv1) [dangerous, but default]
```

### Interpretação

O Nmap identificou o dialeto `NT LM 0.12`, correspondente ao SMBv1.

O SMBv1 é uma versão legada do protocolo, com histórico de problemas de segurança. Em ambientes atuais, deve ser desabilitado quando não houver necessidade de compatibilidade com sistemas antigos.

A anotação `[dangerous, but default]` é um alerta exibido pelo script para destacar o caráter legado/inseguro do protocolo. O resultado não demonstra, por si só, que o alvo possua uma vulnerabilidade explorável específica. Em particular, não comprova MS17-010/EternalBlue.

### O que ainda não sabemos

Este resultado não revela:
- nome do computador ou domínio/workgroup em detalhe;
- sistema operacional reportado pelo serviço;
- lista de compartilhamentos;
- permissões de leitura/escrita;
- usuários acessíveis por enumeração.

## Próxima etapa: identificar informações do sistema

Comando planejado:

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

O script tenta coletar informações de identificação disponibilizadas pelo serviço SMB. Execute no laboratório isolado e registre a saída real antes de atualizar esta documentação.

## Etapa posterior: enumerar compartilhamentos

Comando planejado:

```bash
nmap -n -p 139,445 --script smb-enum-shares 192.168.56.102
```

O resultado deverá ser analisado para identificar compartilhamentos visíveis e eventuais permissões reportadas. Não presumir acesso de leitura ou escrita sem validar.

## Recomendações defensivas

- Desabilitar SMBv1 quando não houver dependência técnica.
- Manter Samba e sistemas operacionais atualizados.
- Restringir as portas TCP 139 e 445 por firewall e segmentação.
- Revisar compartilhamentos, permissões e contas de serviço.
- Desabilitar acesso guest/anonymous quando não necessário.
- Monitorar tentativas de enumeração e autenticações malsucedidas.
