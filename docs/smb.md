# Testes com SMB

## O que estamos verificando?

No primeiro scan do Nmap, apareceram duas portas abertas no Metasploitable:

- Porta 139: usada para comunicação SMB por meio do NetBIOS.
- Porta 445: usada diretamente pelo SMB.

O SMB é um protocolo usado para compartilhar arquivos e pastas pela rede. O Samba é o programa que permite usar esse tipo de compartilhamento em sistemas Linux.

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

Isso não significa que encontramos uma falha específica no Metasploitable. Por enquanto, sabemos apenas que ele aceita essa versão do SMB.

## 2. O que falta descobrir?

Ainda não sabemos quais pastas estão compartilhadas nem quais informações o servidor disponibiliza. Para avançar, vamos fazer mais dois testes:

### Ver informações do servidor

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

Esse comando tenta descobrir informações como o nome do computador, o grupo de trabalho e o sistema operacional informado pelo serviço.

### Ver pastas compartilhadas

```bash
nmap -n -p 139,445 --script smb-enum-shares 192.168.56.102
```

Esse teste procura listar as pastas compartilhadas pelo servidor. Depois vamos conferir o resultado para entender quais estão visíveis e quais permitem acesso.

## 3. Como evitar esse tipo de risco?

Em um ambiente real, algumas medidas ajudam a proteger os compartilhamentos:

- Desativar o SMBv1 quando ele não for necessário.
- Manter o Samba e o sistema operacional atualizados.
- Permitir acesso às portas 139 e 445 apenas para quem realmente precisa.
- Revisar as pastas compartilhadas e suas permissões.
- Evitar compartilhamentos com acesso livre ou sem senha, quando não forem necessários.
