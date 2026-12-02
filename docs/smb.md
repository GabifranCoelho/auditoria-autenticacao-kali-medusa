# Testes com SMB

## O que estamos verificando?

O SMB é usado para compartilhar arquivos e pastas pela rede. No Metasploitable, o Nmap encontrou as portas 139 e 445 abertas.

## 1. Verificar a versão do SMB

Comando utilizado:

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```

O resultado mostrou que o servidor aceita SMBv1, uma versão antiga do protocolo.

## 2. Ver informações do servidor

Comando utilizado:

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

O teste mostrou:

- Nome da máquina: `metasploitable`.
- Sistema informado: Unix.
- Versão do Samba: 3.0.20-Debian.
- Domínio: `localdomain`.

## 3. Listar as pastas compartilhadas

Comando utilizado:

```bash
nmap -n -p 139,445 --script smb-enum-shares 192.168.56.102
```

O Nmap encontrou cinco compartilhamentos:

| Nome | Acesso anônimo indicado pelo Nmap |
|---|---|
| `ADMIN$` | Nenhum |
| `IPC$` | Leitura e escrita |
| `opt` | Nenhum |
| `print$` | Nenhum |
| `tmp` | Leitura e escrita |

## 4. Conferir o acesso à pasta tmp

Para conferir se era possível abrir a pasta sem informar usuário e senha, executei:

```bash
smbclient -N //192.168.56.102/tmp -c 'ls'
```

O terminal informou:

```text
Anonymous login successful
```

Também foi possível listar alguns arquivos e diretórios, como `4531.jsvc_up`, `.ICE-unix`, `.X11-unix` e `.X0-lock`.

Isso confirmou que a listagem da pasta `tmp` pode ser feita sem informar usuário e senha. Não testei a gravação ou alteração de arquivos.

## 5. Tentativa de listar usuários

Também tentei identificar usuários com este comando:

```bash
nmap -n -p 139,445 --script smb-enum-users 192.168.56.102
```

O comando foi executado, mas o Nmap não apresentou nomes de usuários. Isso não quer dizer que o servidor não tenha contas; apenas não conseguimos listá-las usando esse teste.

Como próxima tentativa, vou verificar se a ferramenta `enum4linux` está disponível no Kali.

## O que aprendi

O teste mostrou que é importante verificar como as pastas compartilhadas estão configuradas. Em uma rede real, deixar pastas disponíveis sem autenticação pode permitir que pessoas não autorizadas vejam arquivos.

Algumas medidas simples para evitar esse problema:

- Não permitir acesso anônimo sem necessidade.
- Revisar quem pode acessar cada pasta.
- Restringir o acesso às portas 139 e 445.
- Desativar SMBv1 quando não for necessário.
- Manter o Samba atualizado.


## 6. Consultar contas locais

Como o Nmap não mostrou nomes de usuários, consultei algumas contas cadastradas no próprio Metasploitable:

```bash
grep -E 'msfadmin|user' /etc/passwd
```

O resultado mostrou duas contas:

- `msfadmin`
- `user`

Essa consulta mostra contas locais do Linux. Ainda não sabemos se as duas estão habilitadas para acesso pelo SMB.

## 7. Teste com Medusa

Depois de consultar as contas locais, usei a Medusa para testar uma única senha nas duas contas do laboratório. O resultado desse teste está registrado em [docs/medusa.md](medusa.md).



O teste com a Medusa confirmou que a conta `msfadmin` conseguiu autenticar no SMB e acessar o compartilhamento administrativo `ADMIN$`. Não apareceu uma mensagem de sucesso para a conta `user`. O passo a passo está em [docs/medusa.md](medusa.md).
