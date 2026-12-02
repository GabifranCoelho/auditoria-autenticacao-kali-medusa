# Testes com SMB

## O que estamos verificando?

No primeiro scan do Nmap, apareceram duas portas abertas no Metasploitable:

- Porta 139: usada para comunicação SMB por meio do NetBIOS.
- Porta 445: usada diretamente pelo SMB.

O SMB é usado para compartilhar arquivos e pastas pela rede. O Samba é o programa que permite usar esse tipo de compartilhamento em sistemas Linux.

## 1. Descobrir a versão do SMB

Executei este comando no Kali:

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```

O parâmetro `-n` evita que o Nmap tente consultar nomes DNS. O trecho `-p 139,445` limita o teste às duas portas. O script `smb-protocols` verifica quais versões do SMB o servidor aceita.

### Resultado

```text
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

Host script results:
| smb-protocols:
|   dialects:
|_    NT LM 0.12 (SMBv1) [dangerous, but default]
```

### O que encontrei?

O resultado mostrou que o servidor aceita SMBv1. Essa é uma versão antiga do protocolo e não é recomendada para ambientes atuais, pois possui problemas de segurança conhecidos.

Isso não significa que encontramos uma falha específica no Metasploitable. Por enquanto, sabemos apenas que ele aceita essa versão.

## 2. Ver informações do servidor

Depois, executei outro comando para descobrir algumas informações sobre a máquina:

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

### Resultado

```text
Host script results:
| smb-os-discovery:
|   OS: Unix (Samba 3.0.20-Debian)
|   Computer name: metasploitable
|   NetBIOS computer name:
|   Domain name: localdomain
|   FQDN: metasploitable.localdomain
|_  System time: 2026-11-29T22:20:11-05:00
```

### O que descobri?

O teste mostrou mais detalhes sobre o servidor:

- O serviço Samba se identificou como versão 3.0.20-Debian.
- O nome da máquina é `metasploitable`.
- O domínio informado é `localdomain`.
- O nome completo informado é `metasploitable.localdomain`.

O resultado também mostrou que o relógio do servidor estava em 29/11/2026, enquanto o scan foi feito em 02/12/2026. Portanto, o horário da máquina parece estar atrasado.

Com isso, já sabemos um pouco mais sobre o servidor. Ainda não sabemos quais pastas estão compartilhadas.

## 4. Listar as pastas compartilhadas

Depois, executei o comando abaixo para descobrir quais pastas o servidor disponibiliza pela rede:

```bash
nmap -n -p 139,445 --script smb-enum-shares 192.168.56.102
```

### Resultado

O Nmap encontrou cinco compartilhamentos:

| Compartilhamento | Descrição exibida | Acesso anônimo indicado |
|---|---|---|
| `ADMIN$` | Compartilhamento administrativo | Nenhum |
| `IPC$` | Comunicação entre serviços | Leitura e escrita |
| `opt` | Sem descrição | Nenhum |
| `print$` | Drivers de impressão | Nenhum |
| `tmp` | `oh noes!` | Leitura e escrita |

O resultado também mostrou:

- `account_used: <blank>`: o teste não informou uma conta de usuário.
- `Users: 1`: o serviço informou uma conexão/usuário. Isso não revela o nome de uma conta.
- `Max Users: <unlimited>`: o serviço não informou um limite máximo de usuários.

### O que chamou atenção?

Os compartilhamentos `IPC$` e `tmp` apareceram com acesso anônimo de leitura e escrita.

O compartilhamento `tmp` merece atenção porque está associado ao diretório temporário do servidor e o Nmap indicou que ele pode ser acessado sem informar usuário e senha.

O `IPC$` é um compartilhamento especial usado para comunicação entre serviços. Por isso, a indicação de leitura e escrita nesse compartilhamento não deve ser entendida automaticamente como permissão para criar arquivos comuns nele.

Por enquanto, temos o resultado informado pelo Nmap. Ainda não fizemos um teste separado para confirmar se é possível listar e gravar arquivos no compartilhamento `tmp`.

## 5. Conferir o acesso à pasta tmp

Para confirmar se conseguia abrir a pasta sem usuário e senha, executei:

```bash
smbclient -N //192.168.56.102/tmp -c 'ls'
```

### Resultado

O terminal mostrou:

```text
Anonymous login successful
4531.jsvc_up
.ICE-unix
.X11-unix
.X0-lock
```

### O que aconteceu?

A mensagem `Anonymous login successful` indica que o servidor aceitou o acesso sem que eu informasse usuário e senha.

Também consegui listar os arquivos e diretórios que estavam na pasta `tmp`.

Esse teste confirma que a listagem da pasta pode ser feita sem autenticação. Não tentei criar, alterar ou apagar arquivos, então não sabemos, por este teste, se a gravação também está liberada.

## 6. Como evitar esse tipo de risco?

Em um ambiente real, algumas medidas ajudam a proteger os compartilhamentos:

- Desativar o SMBv1 quando ele não for necessário.
- Manter o Samba e o sistema operacional atualizados.
- Permitir acesso às portas 139 e 445 apenas para quem realmente precisa.
- Revisar as pastas compartilhadas e suas permissões.
- Evitar compartilhamentos com acesso livre ou sem senha, quando não forem necessários.
