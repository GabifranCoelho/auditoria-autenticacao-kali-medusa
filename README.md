# Auditoria de autenticação com Kali Linux e Medusa

Este projeto faz parte de um desafio da DIO. O objetivo foi montar um laboratório, conhecer ferramentas básicas de segurança e observar como configurações e senhas frágeis podem permitir acessos indevidos.

Os testes foram realizados no VirtualBox, entre o Kali Linux e o Metasploitable 2. Também foi utilizado o DVWA, aplicação vulnerável disponibilizada no ambiente.

> **Atenção:** este projeto é exclusivamente para estudo. O Metasploitable 2 e o DVWA são ambientes intencionalmente vulneráveis. Mantenha as máquinas em uma rede virtual isolada e não execute os testes em sistemas ou redes sem autorização.

## 1. Ambiente utilizado

| Item | Configuração |
|---|---|
| Sistema hospedeiro | Windows |
| Virtualizador | Oracle VirtualBox 7.2.22 |
| Máquina de testes | Kali Linux 2026.3 |
| Máquina de destino | Metasploitable 2 |
| Rede das máquinas virtuais | Host-Only |
| IP do Kali observado no laboratório | `192.168.56.101` |
| IP do Metasploitable observado no laboratório | `192.168.56.102` |
<img width="1759" height="709" alt="image" src="https://github.com/user-attachments/assets/fe5fa219-4217-434b-beae-9535270aa976" />
<img width="1782" height="713" alt="image" src="https://github.com/user-attachments/assets/dc0b52ff-2959-476e-8b2d-c96bf9b3d6d7" />


Os endereços IP são os observados durante os testes e podem mudar. Antes de repetir os comandos, confira os endereços com `ip addr`.

## 2. Identificação de portas e serviços com Nmap

Comecei verificando algumas portas do Metasploitable para identificar os serviços disponíveis.

Comando utilizado:

```bash
nmap -n -sV -p 21,22,80,445,139 192.168.56.102
```

Resultado observado:

| Porta | Serviço | Versão informada |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 |
| 80/tcp | HTTP | Apache httpd 2.2.8 |
| 139/tcp e 445/tcp | SMB | Samba |

<img width="789" height="334" alt="{C66EB7AB-195C-45A3-82EB-A747AED0CCAC}" src="https://github.com/user-attachments/assets/fab23c38-b497-4548-88c2-d512d2300dd0" />

Usei a opção `-n` para não realizar resolução DNS. Sem essa opção, o Nmap apresentou um erro durante a execução; com `-n`, o comando foi concluído. 

O resultado ajudou a escolher os serviços para os próximos testes.

## 3. Verificações básicas de SMB

Como as portas 139 e 445 estavam abertas, fiz algumas verificações no serviço de compartilhamento de arquivos.

### Verificar os protocolos aceitos

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```
<img width="679" height="293" alt="{68EC36CB-C75F-4F88-8451-761D53268238}" src="https://github.com/user-attachments/assets/108c9e2a-e2f9-4855-b348-976ec173adc6" />

O resultado indicou que o servidor aceita SMBv1, uma versão antiga do protocolo.

### Obter informações do servidor

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```
<img width="683" height="323" alt="{B9F8FB57-F610-40E7-AE86-CE4C88409235}" src="https://github.com/user-attachments/assets/05f52a8d-a231-4856-8aff-223e6e21bb6a" />

O teste identificou o nome da máquina como `metasploitable` e informou o Samba 3.0.20-Debian.

### Listar compartilhamentos

```bash
nmap -n -p 139,445 --script smb-enum-shares 192.168.56.102
```
<img width="769" height="869" alt="{E3B3FB1B-D76F-4D7F-88D7-AA947DD83124}" src="https://github.com/user-attachments/assets/e0324365-7800-4f8d-80d9-6e4f6547ccc3" />


Foram encontrados cinco compartilhamentos: `ADMIN$`, `IPC$`, `opt`, `print$` e `tmp`.

O Nmap indicou acesso anônimo de leitura e escrita para `IPC$` e `tmp`. Para conferir o acesso à pasta `tmp`, executei:

```bash
smbclient -N //192.168.56.102/tmp -c 'ls'
```
<img width="683" height="208" alt="{A9962A4A-2632-4D3D-9859-B71EFDB11F8F}" src="https://github.com/user-attachments/assets/feef8876-1fc9-4dbb-8fcb-4e4313498a7b" />


O terminal mostrou `Anonymous login successful` e permitiu listar arquivos sem informar usuário e senha. Não testei gravação ou alteração de arquivos. Portanto, o que foi confirmado diretamente foi a listagem anônima da pasta `tmp`.

Também executei:

```bash
nmap -n -p 139,445 --script smb-enum-users 192.168.56.102
```
<img width="618" height="205" alt="{2662AC4B-ABE8-424F-B83A-5283A2282DCE}" src="https://github.com/user-attachments/assets/edc8283c-fdc1-4d0c-8bc6-c8adfc1c9f7a" />


O comando terminou, mas não retornou nomes de usuários. Isso não significa que o servidor não tenha contas; apenas que essa tentativa não conseguiu listá-las.

Depois, no próprio Metasploitable, consultei as contas locais:

```bash
grep -E 'msfadmin|user' /etc/passwd
```

Foram encontradas as contas `msfadmin` e `user`. Essa consulta identifica contas locais do Linux, mas não garante, por si só, que todas estejam habilitadas para autenticação pelo SMB.

## 4. Teste de autenticação FTP com Medusa

O Nmap identificou o FTP na porta 21. Primeiro, conferi os módulos disponíveis na Medusa:

```bash
medusa -d
```
<img width="879" height="539" alt="{09A91A7A-FDE8-49F7-B4E2-851D48FBC553}" src="https://github.com/user-attachments/assets/24f6d1cc-0db8-4d3e-9544-a64380375ea8" />


O módulo `ftp` estava disponível. Em seguida, criei uma lista pequena de senhas para o laboratório:

```bash
printf '%s\n' '123456' 'password' 'msfadmin' > senhas-ftp.txt
```

Executei o teste:

```bash
medusa -h 192.168.56.102 -u msfadmin -P senhas-ftp.txt -M ftp -t 1 -f -v 4
```

A Medusa retornou:

```text
ACCOUNT FOUND: [ftp] Host: 192.168.56.102
User: msfadmin Password: msfadmin [SUCCESS]
```
<img width="879" height="102" alt="{FD410B16-C594-4536-981D-5B807B918160}" src="https://github.com/user-attachments/assets/9849d0d6-41ba-43f0-9f09-a0062463f342" />

A ferramenta encontrou a combinação `msfadmin` / `msfadmin`, que é uma credencial padrão do ambiente de laboratório. O teste utilizou uma conta e três senhas de exemplo. O arquivo com a lista foi criado localmente no Kali e não foi publicado no GitHub.

Esse exercício mostrou como uma senha padrão pode permitir acesso a um serviço.

## 5. Teste de password spraying no SMB

Para este teste, criei uma lista com as duas contas locais identificadas anteriormente:

```bash
printf '%s\n' 'msfadmin' 'user' > usuarios-smb.txt
```

Usei uma única senha para testar as duas contas:

```bash
medusa -h 192.168.56.102 -U usuarios-smb.txt -p msfadmin -M smbnt -t 1 -v 4
```

A Medusa informou sucesso para a conta `msfadmin`:

```text
ACCOUNT FOUND: [smbnt] Host: 192.168.56.102
User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

O resultado confirmou a autenticação de `msfadmin` e o acesso ao compartilhamento administrativo `ADMIN$`. Não apareceu uma mensagem de sucesso para a conta `user`, portanto não considero essa conta autenticada.

Esse tipo de teste é chamado de password spraying: usar uma mesma senha para testar mais de uma conta, em vez de testar várias senhas para um único usuário.

## 6. Teste manual do formulário de autenticação no DVWA

A aplicação DVWA estava disponível no Metasploitable, no endereço:

```text
http://192.168.56.102/dvwa/
```

Após acessar a aplicação, entrei na opção **Brute Force**. O formulário apresentava os campos `username` e `password`, além do botão `Login`.

Fiz os seguintes testes manuais pelo navegador:

- Com a credencial de laboratório `admin` / `password`, a aplicação exibiu a mensagem de sucesso: `Welcome to the password protected area admin`.
- Com o usuário `admin` e a senha `teste`, a aplicação exibiu a mensagem: `Username and/or password incorrect.`.

Também verifiquei que o formulário utilizava o método GET.

### Sobre a tentativa de automatizar o formulário com Medusa

Tentei utilizar o módulo `web-form` da Medusa, mas o DVWA depende de uma sessão autenticada e o teste automatizado exigia o envio correto do cookie da sessão. A primeira execução apresentou uma mensagem de sucesso que não pôde ser validada, pois a variável de sessão não estava carregada.

Por esse motivo, não considero aquela saída uma autenticação confirmada e não apresento o teste web automatizado como concluído. Para manter o registro fiel ao que foi observado, o DVWA está documentado aqui como um teste manual.

## 7. O que aprendi

- O Nmap ajuda a identificar portas e serviços disponíveis em uma máquina.
- O SMB pode revelar informações do servidor e compartilhamentos disponíveis.
- Uma pasta pode permitir listagem sem autenticação, dependendo de sua configuração.
- A Medusa permite testar credenciais em serviços como FTP e SMB.
- Senhas padrão representam um risco quando não são alteradas.
- Formulários web podem depender de sessões, o que precisa ser considerado em testes automatizados.
- É importante registrar somente resultados que foram realmente confirmados.

## 8. Recomendações básicas

- Trocar senhas padrão e utilizar senhas fortes e exclusivas.
- Desabilitar serviços que não são necessários.
- Restringir o acesso às pastas compartilhadas e evitar acesso anônimo sem necessidade.
- Desabilitar SMBv1 quando não for necessário.
- Manter sistemas, servidores e aplicações atualizados.
- Monitorar tentativas de autenticação e adotar medidas contra tentativas repetidas.
- Manter ambientes de teste vulneráveis isolados da rede de produção.

## 9. Situação das atividades

| Atividade | Situação |
|---|---|
| Preparar Kali e Metasploitable no VirtualBox | Concluída |
| Configurar rede Host-Only | Concluída |
| Identificar portas e serviços com Nmap | Concluída |
| Realizar verificações básicas de SMB | Concluída |
| Testar autenticação FTP com Medusa | Concluída |
| Realizar password spraying no SMB | Concluída |
| Testar manualmente o formulário do DVWA | Concluída |
| Automatizar o formulário web com Medusa | Não concluída; resultado não validado |
