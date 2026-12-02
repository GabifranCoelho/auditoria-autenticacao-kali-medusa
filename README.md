# Auditoria de autenticação em ambiente controlado

Projeto prático desenvolvido como atividade de aprendizagem da DIO. O objetivo é documentar a preparação de um laboratório isolado com Kali Linux e Metasploitable 2, a identificação de serviços e a avaliação controlada de mecanismos de autenticação com ferramentas como Medusa.

> **Uso exclusivamente educacional:** execute os testes somente em máquinas próprias ou em ambientes para os quais exista autorização explícita. O Metasploitable 2 é intencionalmente vulnerável. Mantenha-o em uma rede virtual isolada, sem modo Bridge e sem encaminhamento de portas para redes externas.

## Objetivos

- Preparar um laboratório com máquinas virtuais no Oracle VirtualBox.
- Identificar hosts, portas e serviços com Nmap.
- Compreender ataques de força bruta e password spraying em ambiente de teste.
- Utilizar o Medusa para auditoria controlada de autenticação.
- Registrar procedimentos, evidências, resultados e limitações.
- Relacionar os achados a medidas de prevenção.

## Ambiente utilizado

| Componente | Configuração observada |
|---|---|
| Hipervisor | Oracle VirtualBox 7.2.22 |
| Máquina de auditoria | Kali Linux 2026.3, imagem pronta para VirtualBox (AMD64) |
| Máquina-alvo | Metasploitable 2 |
| Rede | Host-Only do VirtualBox |
| IP do Kali | `192.168.56.101/24` |
| IP do Metasploitable 2 | `192.168.56.102/24` |
| Ferramenta de varredura | Nmap 7.991 (versão exibida no teste) |

Os IPs acima pertencem à rede virtual Host-Only observada durante a prática. Eles podem mudar conforme o DHCP e a configuração do VirtualBox. Confirme-os antes de repetir qualquer comando com `ip addr`.

### Arquitetura do laboratório

- **Kali Linux:** máquina de auditoria, utilizada para executar Nmap e Medusa.
- **Metasploitable 2:** máquina-alvo intencionalmente vulnerável.
- **Host-Only:** rede virtual que permite comunicação entre as VMs e o hospedeiro, sem conectar diretamente o alvo à rede física.

Não conecte o Metasploitable 2 em modo Bridge, não exponha suas portas à rede doméstica/institucional e não utilize contas ou senhas reais.

## Etapas realizadas

### 1. Preparação das máquinas virtuais

- Kali Linux 2026.3 inicializado no VirtualBox.
- Metasploitable 2 inicializado no VirtualBox.
- Adaptadores configurados em Host-Only na mesma rede virtual.
- Endereços observados: Kali `192.168.56.101/24`; Metasploitable 2 `192.168.56.102/24`.

### 2. Identificação de serviços com Nmap

Comando executado no Kali:

```bash
nmap -n -sV -p 21,22,80,445,139 192.168.56.102
```

Parâmetros:

- `-n`: desabilita a resolução DNS durante a varredura.
- `-sV`: tenta identificar serviços e versões.
- `-p`: limita a varredura às portas informadas.

Resultado observado:

| Porta | Serviço | Identificação reportada pelo Nmap |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 80/tcp | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/tcp | NetBIOS/SMB | Samba smbd 3.X–4.X (WORKGROUP) |
| 445/tcp | SMB | Samba smbd 3.X–4.X (WORKGROUP) |

O Nmap também identificou o host como ativo e informou um endereço MAC associado a uma placa de rede virtual Oracle VirtualBox.

**Interpretação:** a identificação de uma porta aberta e de um banner/versão é um indício para investigação. Isso, isoladamente, não comprova que o serviço esteja vulnerável nem que uma exploração seja possível. A versão apresentada pelo serviço também pode não refletir todos os patches aplicados.

### 3. Observação sobre a resolução DNS do Nmap

A primeira execução do scan terminou com uma asserção interna do Nmap (`massdns.cc`). A repetição com a opção `-n` foi concluída.

A opção `-n` evita consultas de resolução de nomes. O resultado indica que desabilitar a resolução DNS contornou o erro observado naquele teste, mas não comprova a causa raiz da falha.


### 4. Primeiro teste com SMB

Depois de encontrar as portas 139 e 445 abertas, fiz um teste para descobrir qual versão do SMB o Metasploitable utiliza.

Comando executado:

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```

O resultado mostrou:

```text
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

Host script results:
| smb-protocols:
|   dialects:
|_    NT LM 0.12 (SMBv1) [dangerous, but default]
```

O teste identificou o SMBv1, uma versão antiga do protocolo de compartilhamento de arquivos. Essa versão já não é recomendada para uso em ambientes atuais, pois possui problemas de segurança conhecidos.

Isso não quer dizer que encontramos uma falha específica no servidor. Por enquanto, apenas descobrimos que ele aceita SMBv1.

Depois também verifiquei quais pastas estavam compartilhadas e se alguma delas podia ser acessada sem informar usuário e senha.

### 5. Ver informações do servidor SMB

Depois de identificar que o servidor aceita SMBv1, executei outro comando para descobrir algumas informações da máquina:

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

O resultado informou:

- Sistema: Unix, com Samba 3.0.20-Debian.
- Nome da máquina: `metasploitable`.
- Domínio: `localdomain`.
- Nome completo: `metasploitable.localdomain`.

O teste também mostrou o horário configurado no servidor: 29/11/2026. Como a varredura foi feita em 02/12/2026, o relógio da máquina parece estar atrasado.

Com isso, conseguimos conhecer melhor a máquina que estamos testando. Ainda falta verificar quais pastas ela compartilha. Esse será o próximo teste.

### 6. Verificar as pastas compartilhadas

Executei mais um teste para listar as pastas que o Metasploitable disponibiliza pela rede:

```bash
nmap -n -p 139,445 --script smb-enum-shares 192.168.56.102
```

O Nmap encontrou cinco compartilhamentos: `ADMIN# Auditoria de autenticação em ambiente controlado

Projeto prático desenvolvido como atividade de aprendizagem da DIO. O objetivo é documentar a preparação de um laboratório isolado com Kali Linux e Metasploitable 2, a identificação de serviços e a avaliação controlada de mecanismos de autenticação com ferramentas como Medusa.

> **Uso exclusivamente educacional:** execute os testes somente em máquinas próprias ou em ambientes para os quais exista autorização explícita. O Metasploitable 2 é intencionalmente vulnerável. Mantenha-o em uma rede virtual isolada, sem modo Bridge e sem encaminhamento de portas para redes externas.

## Objetivos

- Preparar um laboratório com máquinas virtuais no Oracle VirtualBox.
- Identificar hosts, portas e serviços com Nmap.
- Compreender ataques de força bruta e password spraying em ambiente de teste.
- Utilizar o Medusa para auditoria controlada de autenticação.
- Registrar procedimentos, evidências, resultados e limitações.
- Relacionar os achados a medidas de prevenção.

## Ambiente utilizado

| Componente | Configuração observada |
|---|---|
| Hipervisor | Oracle VirtualBox 7.2.22 |
| Máquina de auditoria | Kali Linux 2026.3, imagem pronta para VirtualBox (AMD64) |
| Máquina-alvo | Metasploitable 2 |
| Rede | Host-Only do VirtualBox |
| IP do Kali | `192.168.56.101/24` |
| IP do Metasploitable 2 | `192.168.56.102/24` |
| Ferramenta de varredura | Nmap 7.991 (versão exibida no teste) |

Os IPs acima pertencem à rede virtual Host-Only observada durante a prática. Eles podem mudar conforme o DHCP e a configuração do VirtualBox. Confirme-os antes de repetir qualquer comando com `ip addr`.

### Arquitetura do laboratório

- **Kali Linux:** máquina de auditoria, utilizada para executar Nmap e Medusa.
- **Metasploitable 2:** máquina-alvo intencionalmente vulnerável.
- **Host-Only:** rede virtual que permite comunicação entre as VMs e o hospedeiro, sem conectar diretamente o alvo à rede física.

Não conecte o Metasploitable 2 em modo Bridge, não exponha suas portas à rede doméstica/institucional e não utilize contas ou senhas reais.

## Etapas realizadas

### 1. Preparação das máquinas virtuais

- Kali Linux 2026.3 inicializado no VirtualBox.
- Metasploitable 2 inicializado no VirtualBox.
- Adaptadores configurados em Host-Only na mesma rede virtual.
- Endereços observados: Kali `192.168.56.101/24`; Metasploitable 2 `192.168.56.102/24`.

### 2. Identificação de serviços com Nmap

Comando executado no Kali:

```bash
nmap -n -sV -p 21,22,80,445,139 192.168.56.102
```

Parâmetros:

- `-n`: desabilita a resolução DNS durante a varredura.
- `-sV`: tenta identificar serviços e versões.
- `-p`: limita a varredura às portas informadas.

Resultado observado:

| Porta | Serviço | Identificação reportada pelo Nmap |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 80/tcp | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/tcp | NetBIOS/SMB | Samba smbd 3.X–4.X (WORKGROUP) |
| 445/tcp | SMB | Samba smbd 3.X–4.X (WORKGROUP) |

O Nmap também identificou o host como ativo e informou um endereço MAC associado a uma placa de rede virtual Oracle VirtualBox.

**Interpretação:** a identificação de uma porta aberta e de um banner/versão é um indício para investigação. Isso, isoladamente, não comprova que o serviço esteja vulnerável nem que uma exploração seja possível. A versão apresentada pelo serviço também pode não refletir todos os patches aplicados.

### 3. Observação sobre a resolução DNS do Nmap

A primeira execução do scan terminou com uma asserção interna do Nmap (`massdns.cc`). A repetição com a opção `-n` foi concluída.

A opção `-n` evita consultas de resolução de nomes. O resultado indica que desabilitar a resolução DNS contornou o erro observado naquele teste, mas não comprova a causa raiz da falha.


### 4. Primeiro teste com SMB

Depois de encontrar as portas 139 e 445 abertas, fiz um teste para descobrir qual versão do SMB o Metasploitable utiliza.

Comando executado:

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```

O resultado mostrou:

```text
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

Host script results:
| smb-protocols:
|   dialects:
|_    NT LM 0.12 (SMBv1) [dangerous, but default]
```

O teste identificou o SMBv1, uma versão antiga do protocolo de compartilhamento de arquivos. Essa versão já não é recomendada para uso em ambientes atuais, pois possui problemas de segurança conhecidos.

Isso não quer dizer que encontramos uma falha específica no servidor. Por enquanto, apenas descobrimos que ele aceita SMBv1.

Ainda falta descobrir quais pastas estão compartilhadas e quais informações o servidor permite consultar. Esse será o próximo passo.

### 5. Ver informações do servidor SMB

Depois de identificar que o servidor aceita SMBv1, executei outro comando para descobrir algumas informações da máquina:

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

O resultado informou:

- Sistema: Unix, com Samba 3.0.20-Debian.
- Nome da máquina: `metasploitable`.
- Domínio: `localdomain`.
- Nome completo: `metasploitable.localdomain`.

O teste também mostrou o horário configurado no servidor: 29/11/2026. Como a varredura foi feita em 02/12/2026, o relógio da máquina parece estar atrasado.

Com isso, conseguimos conhecer melhor a máquina que estamos testando. Ainda falta verificar quais pastas ela compartilha. Esse será o próximo teste.

, `IPC# Auditoria de autenticação em ambiente controlado

Projeto prático desenvolvido como atividade de aprendizagem da DIO. O objetivo é documentar a preparação de um laboratório isolado com Kali Linux e Metasploitable 2, a identificação de serviços e a avaliação controlada de mecanismos de autenticação com ferramentas como Medusa.

> **Uso exclusivamente educacional:** execute os testes somente em máquinas próprias ou em ambientes para os quais exista autorização explícita. O Metasploitable 2 é intencionalmente vulnerável. Mantenha-o em uma rede virtual isolada, sem modo Bridge e sem encaminhamento de portas para redes externas.

## Objetivos

- Preparar um laboratório com máquinas virtuais no Oracle VirtualBox.
- Identificar hosts, portas e serviços com Nmap.
- Compreender ataques de força bruta e password spraying em ambiente de teste.
- Utilizar o Medusa para auditoria controlada de autenticação.
- Registrar procedimentos, evidências, resultados e limitações.
- Relacionar os achados a medidas de prevenção.

## Ambiente utilizado

| Componente | Configuração observada |
|---|---|
| Hipervisor | Oracle VirtualBox 7.2.22 |
| Máquina de auditoria | Kali Linux 2026.3, imagem pronta para VirtualBox (AMD64) |
| Máquina-alvo | Metasploitable 2 |
| Rede | Host-Only do VirtualBox |
| IP do Kali | `192.168.56.101/24` |
| IP do Metasploitable 2 | `192.168.56.102/24` |
| Ferramenta de varredura | Nmap 7.991 (versão exibida no teste) |

Os IPs acima pertencem à rede virtual Host-Only observada durante a prática. Eles podem mudar conforme o DHCP e a configuração do VirtualBox. Confirme-os antes de repetir qualquer comando com `ip addr`.

### Arquitetura do laboratório

- **Kali Linux:** máquina de auditoria, utilizada para executar Nmap e Medusa.
- **Metasploitable 2:** máquina-alvo intencionalmente vulnerável.
- **Host-Only:** rede virtual que permite comunicação entre as VMs e o hospedeiro, sem conectar diretamente o alvo à rede física.

Não conecte o Metasploitable 2 em modo Bridge, não exponha suas portas à rede doméstica/institucional e não utilize contas ou senhas reais.

## Etapas realizadas

### 1. Preparação das máquinas virtuais

- Kali Linux 2026.3 inicializado no VirtualBox.
- Metasploitable 2 inicializado no VirtualBox.
- Adaptadores configurados em Host-Only na mesma rede virtual.
- Endereços observados: Kali `192.168.56.101/24`; Metasploitable 2 `192.168.56.102/24`.

### 2. Identificação de serviços com Nmap

Comando executado no Kali:

```bash
nmap -n -sV -p 21,22,80,445,139 192.168.56.102
```

Parâmetros:

- `-n`: desabilita a resolução DNS durante a varredura.
- `-sV`: tenta identificar serviços e versões.
- `-p`: limita a varredura às portas informadas.

Resultado observado:

| Porta | Serviço | Identificação reportada pelo Nmap |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 80/tcp | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/tcp | NetBIOS/SMB | Samba smbd 3.X–4.X (WORKGROUP) |
| 445/tcp | SMB | Samba smbd 3.X–4.X (WORKGROUP) |

O Nmap também identificou o host como ativo e informou um endereço MAC associado a uma placa de rede virtual Oracle VirtualBox.

**Interpretação:** a identificação de uma porta aberta e de um banner/versão é um indício para investigação. Isso, isoladamente, não comprova que o serviço esteja vulnerável nem que uma exploração seja possível. A versão apresentada pelo serviço também pode não refletir todos os patches aplicados.

### 3. Observação sobre a resolução DNS do Nmap

A primeira execução do scan terminou com uma asserção interna do Nmap (`massdns.cc`). A repetição com a opção `-n` foi concluída.

A opção `-n` evita consultas de resolução de nomes. O resultado indica que desabilitar a resolução DNS contornou o erro observado naquele teste, mas não comprova a causa raiz da falha.


### 4. Primeiro teste com SMB

Depois de encontrar as portas 139 e 445 abertas, fiz um teste para descobrir qual versão do SMB o Metasploitable utiliza.

Comando executado:

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```

O resultado mostrou:

```text
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

Host script results:
| smb-protocols:
|   dialects:
|_    NT LM 0.12 (SMBv1) [dangerous, but default]
```

O teste identificou o SMBv1, uma versão antiga do protocolo de compartilhamento de arquivos. Essa versão já não é recomendada para uso em ambientes atuais, pois possui problemas de segurança conhecidos.

Isso não quer dizer que encontramos uma falha específica no servidor. Por enquanto, apenas descobrimos que ele aceita SMBv1.

Ainda falta descobrir quais pastas estão compartilhadas e quais informações o servidor permite consultar. Esse será o próximo passo.

### 5. Ver informações do servidor SMB

Depois de identificar que o servidor aceita SMBv1, executei outro comando para descobrir algumas informações da máquina:

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

O resultado informou:

- Sistema: Unix, com Samba 3.0.20-Debian.
- Nome da máquina: `metasploitable`.
- Domínio: `localdomain`.
- Nome completo: `metasploitable.localdomain`.

O teste também mostrou o horário configurado no servidor: 29/11/2026. Como a varredura foi feita em 02/12/2026, o relógio da máquina parece estar atrasado.

Com isso, conseguimos conhecer melhor a máquina que estamos testando. Ainda falta verificar quais pastas ela compartilha. Esse será o próximo teste.

, `opt`, `print# Auditoria de autenticação em ambiente controlado

Projeto prático desenvolvido como atividade de aprendizagem da DIO. O objetivo é documentar a preparação de um laboratório isolado com Kali Linux e Metasploitable 2, a identificação de serviços e a avaliação controlada de mecanismos de autenticação com ferramentas como Medusa.

> **Uso exclusivamente educacional:** execute os testes somente em máquinas próprias ou em ambientes para os quais exista autorização explícita. O Metasploitable 2 é intencionalmente vulnerável. Mantenha-o em uma rede virtual isolada, sem modo Bridge e sem encaminhamento de portas para redes externas.

## Objetivos

- Preparar um laboratório com máquinas virtuais no Oracle VirtualBox.
- Identificar hosts, portas e serviços com Nmap.
- Compreender ataques de força bruta e password spraying em ambiente de teste.
- Utilizar o Medusa para auditoria controlada de autenticação.
- Registrar procedimentos, evidências, resultados e limitações.
- Relacionar os achados a medidas de prevenção.

## Ambiente utilizado

| Componente | Configuração observada |
|---|---|
| Hipervisor | Oracle VirtualBox 7.2.22 |
| Máquina de auditoria | Kali Linux 2026.3, imagem pronta para VirtualBox (AMD64) |
| Máquina-alvo | Metasploitable 2 |
| Rede | Host-Only do VirtualBox |
| IP do Kali | `192.168.56.101/24` |
| IP do Metasploitable 2 | `192.168.56.102/24` |
| Ferramenta de varredura | Nmap 7.991 (versão exibida no teste) |

Os IPs acima pertencem à rede virtual Host-Only observada durante a prática. Eles podem mudar conforme o DHCP e a configuração do VirtualBox. Confirme-os antes de repetir qualquer comando com `ip addr`.

### Arquitetura do laboratório

- **Kali Linux:** máquina de auditoria, utilizada para executar Nmap e Medusa.
- **Metasploitable 2:** máquina-alvo intencionalmente vulnerável.
- **Host-Only:** rede virtual que permite comunicação entre as VMs e o hospedeiro, sem conectar diretamente o alvo à rede física.

Não conecte o Metasploitable 2 em modo Bridge, não exponha suas portas à rede doméstica/institucional e não utilize contas ou senhas reais.

## Etapas realizadas

### 1. Preparação das máquinas virtuais

- Kali Linux 2026.3 inicializado no VirtualBox.
- Metasploitable 2 inicializado no VirtualBox.
- Adaptadores configurados em Host-Only na mesma rede virtual.
- Endereços observados: Kali `192.168.56.101/24`; Metasploitable 2 `192.168.56.102/24`.

### 2. Identificação de serviços com Nmap

Comando executado no Kali:

```bash
nmap -n -sV -p 21,22,80,445,139 192.168.56.102
```

Parâmetros:

- `-n`: desabilita a resolução DNS durante a varredura.
- `-sV`: tenta identificar serviços e versões.
- `-p`: limita a varredura às portas informadas.

Resultado observado:

| Porta | Serviço | Identificação reportada pelo Nmap |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 80/tcp | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/tcp | NetBIOS/SMB | Samba smbd 3.X–4.X (WORKGROUP) |
| 445/tcp | SMB | Samba smbd 3.X–4.X (WORKGROUP) |

O Nmap também identificou o host como ativo e informou um endereço MAC associado a uma placa de rede virtual Oracle VirtualBox.

**Interpretação:** a identificação de uma porta aberta e de um banner/versão é um indício para investigação. Isso, isoladamente, não comprova que o serviço esteja vulnerável nem que uma exploração seja possível. A versão apresentada pelo serviço também pode não refletir todos os patches aplicados.

### 3. Observação sobre a resolução DNS do Nmap

A primeira execução do scan terminou com uma asserção interna do Nmap (`massdns.cc`). A repetição com a opção `-n` foi concluída.

A opção `-n` evita consultas de resolução de nomes. O resultado indica que desabilitar a resolução DNS contornou o erro observado naquele teste, mas não comprova a causa raiz da falha.


### 4. Primeiro teste com SMB

Depois de encontrar as portas 139 e 445 abertas, fiz um teste para descobrir qual versão do SMB o Metasploitable utiliza.

Comando executado:

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```

O resultado mostrou:

```text
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

Host script results:
| smb-protocols:
|   dialects:
|_    NT LM 0.12 (SMBv1) [dangerous, but default]
```

O teste identificou o SMBv1, uma versão antiga do protocolo de compartilhamento de arquivos. Essa versão já não é recomendada para uso em ambientes atuais, pois possui problemas de segurança conhecidos.

Isso não quer dizer que encontramos uma falha específica no servidor. Por enquanto, apenas descobrimos que ele aceita SMBv1.

Ainda falta descobrir quais pastas estão compartilhadas e quais informações o servidor permite consultar. Esse será o próximo passo.

### 5. Ver informações do servidor SMB

Depois de identificar que o servidor aceita SMBv1, executei outro comando para descobrir algumas informações da máquina:

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

O resultado informou:

- Sistema: Unix, com Samba 3.0.20-Debian.
- Nome da máquina: `metasploitable`.
- Domínio: `localdomain`.
- Nome completo: `metasploitable.localdomain`.

O teste também mostrou o horário configurado no servidor: 29/11/2026. Como a varredura foi feita em 02/12/2026, o relógio da máquina parece estar atrasado.

Com isso, conseguimos conhecer melhor a máquina que estamos testando. Ainda falta verificar quais pastas ela compartilha. Esse será o próximo teste.

 e `tmp`. O resultado indicou acesso anônimo de leitura e escrita para `IPC# Auditoria de autenticação em ambiente controlado

Projeto prático desenvolvido como atividade de aprendizagem da DIO. O objetivo é documentar a preparação de um laboratório isolado com Kali Linux e Metasploitable 2, a identificação de serviços e a avaliação controlada de mecanismos de autenticação com ferramentas como Medusa.

> **Uso exclusivamente educacional:** execute os testes somente em máquinas próprias ou em ambientes para os quais exista autorização explícita. O Metasploitable 2 é intencionalmente vulnerável. Mantenha-o em uma rede virtual isolada, sem modo Bridge e sem encaminhamento de portas para redes externas.

## Objetivos

- Preparar um laboratório com máquinas virtuais no Oracle VirtualBox.
- Identificar hosts, portas e serviços com Nmap.
- Compreender ataques de força bruta e password spraying em ambiente de teste.
- Utilizar o Medusa para auditoria controlada de autenticação.
- Registrar procedimentos, evidências, resultados e limitações.
- Relacionar os achados a medidas de prevenção.

## Ambiente utilizado

| Componente | Configuração observada |
|---|---|
| Hipervisor | Oracle VirtualBox 7.2.22 |
| Máquina de auditoria | Kali Linux 2026.3, imagem pronta para VirtualBox (AMD64) |
| Máquina-alvo | Metasploitable 2 |
| Rede | Host-Only do VirtualBox |
| IP do Kali | `192.168.56.101/24` |
| IP do Metasploitable 2 | `192.168.56.102/24` |
| Ferramenta de varredura | Nmap 7.991 (versão exibida no teste) |

Os IPs acima pertencem à rede virtual Host-Only observada durante a prática. Eles podem mudar conforme o DHCP e a configuração do VirtualBox. Confirme-os antes de repetir qualquer comando com `ip addr`.

### Arquitetura do laboratório

- **Kali Linux:** máquina de auditoria, utilizada para executar Nmap e Medusa.
- **Metasploitable 2:** máquina-alvo intencionalmente vulnerável.
- **Host-Only:** rede virtual que permite comunicação entre as VMs e o hospedeiro, sem conectar diretamente o alvo à rede física.

Não conecte o Metasploitable 2 em modo Bridge, não exponha suas portas à rede doméstica/institucional e não utilize contas ou senhas reais.

## Etapas realizadas

### 1. Preparação das máquinas virtuais

- Kali Linux 2026.3 inicializado no VirtualBox.
- Metasploitable 2 inicializado no VirtualBox.
- Adaptadores configurados em Host-Only na mesma rede virtual.
- Endereços observados: Kali `192.168.56.101/24`; Metasploitable 2 `192.168.56.102/24`.

### 2. Identificação de serviços com Nmap

Comando executado no Kali:

```bash
nmap -n -sV -p 21,22,80,445,139 192.168.56.102
```

Parâmetros:

- `-n`: desabilita a resolução DNS durante a varredura.
- `-sV`: tenta identificar serviços e versões.
- `-p`: limita a varredura às portas informadas.

Resultado observado:

| Porta | Serviço | Identificação reportada pelo Nmap |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 80/tcp | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/tcp | NetBIOS/SMB | Samba smbd 3.X–4.X (WORKGROUP) |
| 445/tcp | SMB | Samba smbd 3.X–4.X (WORKGROUP) |

O Nmap também identificou o host como ativo e informou um endereço MAC associado a uma placa de rede virtual Oracle VirtualBox.

**Interpretação:** a identificação de uma porta aberta e de um banner/versão é um indício para investigação. Isso, isoladamente, não comprova que o serviço esteja vulnerável nem que uma exploração seja possível. A versão apresentada pelo serviço também pode não refletir todos os patches aplicados.

### 3. Observação sobre a resolução DNS do Nmap

A primeira execução do scan terminou com uma asserção interna do Nmap (`massdns.cc`). A repetição com a opção `-n` foi concluída.

A opção `-n` evita consultas de resolução de nomes. O resultado indica que desabilitar a resolução DNS contornou o erro observado naquele teste, mas não comprova a causa raiz da falha.


### 4. Primeiro teste com SMB

Depois de encontrar as portas 139 e 445 abertas, fiz um teste para descobrir qual versão do SMB o Metasploitable utiliza.

Comando executado:

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```

O resultado mostrou:

```text
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

Host script results:
| smb-protocols:
|   dialects:
|_    NT LM 0.12 (SMBv1) [dangerous, but default]
```

O teste identificou o SMBv1, uma versão antiga do protocolo de compartilhamento de arquivos. Essa versão já não é recomendada para uso em ambientes atuais, pois possui problemas de segurança conhecidos.

Isso não quer dizer que encontramos uma falha específica no servidor. Por enquanto, apenas descobrimos que ele aceita SMBv1.

Ainda falta descobrir quais pastas estão compartilhadas e quais informações o servidor permite consultar. Esse será o próximo passo.

### 5. Ver informações do servidor SMB

Depois de identificar que o servidor aceita SMBv1, executei outro comando para descobrir algumas informações da máquina:

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

O resultado informou:

- Sistema: Unix, com Samba 3.0.20-Debian.
- Nome da máquina: `metasploitable`.
- Domínio: `localdomain`.
- Nome completo: `metasploitable.localdomain`.

O teste também mostrou o horário configurado no servidor: 29/11/2026. Como a varredura foi feita em 02/12/2026, o relógio da máquina parece estar atrasado.

Com isso, conseguimos conhecer melhor a máquina que estamos testando. Ainda falta verificar quais pastas ela compartilha. Esse será o próximo teste.

 e `tmp`, ou seja, o teste não precisou informar um usuário e uma senha para obter essa indicação.

O compartilhamento `tmp` merece atenção, pois aparece com acesso anônimo de leitura e escrita. Ainda precisamos confirmar esse acesso com um teste separado. No caso do `IPC# Auditoria de autenticação em ambiente controlado

Projeto prático desenvolvido como atividade de aprendizagem da DIO. O objetivo é documentar a preparação de um laboratório isolado com Kali Linux e Metasploitable 2, a identificação de serviços e a avaliação controlada de mecanismos de autenticação com ferramentas como Medusa.

> **Uso exclusivamente educacional:** execute os testes somente em máquinas próprias ou em ambientes para os quais exista autorização explícita. O Metasploitable 2 é intencionalmente vulnerável. Mantenha-o em uma rede virtual isolada, sem modo Bridge e sem encaminhamento de portas para redes externas.

## Objetivos

- Preparar um laboratório com máquinas virtuais no Oracle VirtualBox.
- Identificar hosts, portas e serviços com Nmap.
- Compreender ataques de força bruta e password spraying em ambiente de teste.
- Utilizar o Medusa para auditoria controlada de autenticação.
- Registrar procedimentos, evidências, resultados e limitações.
- Relacionar os achados a medidas de prevenção.

## Ambiente utilizado

| Componente | Configuração observada |
|---|---|
| Hipervisor | Oracle VirtualBox 7.2.22 |
| Máquina de auditoria | Kali Linux 2026.3, imagem pronta para VirtualBox (AMD64) |
| Máquina-alvo | Metasploitable 2 |
| Rede | Host-Only do VirtualBox |
| IP do Kali | `192.168.56.101/24` |
| IP do Metasploitable 2 | `192.168.56.102/24` |
| Ferramenta de varredura | Nmap 7.991 (versão exibida no teste) |

Os IPs acima pertencem à rede virtual Host-Only observada durante a prática. Eles podem mudar conforme o DHCP e a configuração do VirtualBox. Confirme-os antes de repetir qualquer comando com `ip addr`.

### Arquitetura do laboratório

- **Kali Linux:** máquina de auditoria, utilizada para executar Nmap e Medusa.
- **Metasploitable 2:** máquina-alvo intencionalmente vulnerável.
- **Host-Only:** rede virtual que permite comunicação entre as VMs e o hospedeiro, sem conectar diretamente o alvo à rede física.

Não conecte o Metasploitable 2 em modo Bridge, não exponha suas portas à rede doméstica/institucional e não utilize contas ou senhas reais.

## Etapas realizadas

### 1. Preparação das máquinas virtuais

- Kali Linux 2026.3 inicializado no VirtualBox.
- Metasploitable 2 inicializado no VirtualBox.
- Adaptadores configurados em Host-Only na mesma rede virtual.
- Endereços observados: Kali `192.168.56.101/24`; Metasploitable 2 `192.168.56.102/24`.

### 2. Identificação de serviços com Nmap

Comando executado no Kali:

```bash
nmap -n -sV -p 21,22,80,445,139 192.168.56.102
```

Parâmetros:

- `-n`: desabilita a resolução DNS durante a varredura.
- `-sV`: tenta identificar serviços e versões.
- `-p`: limita a varredura às portas informadas.

Resultado observado:

| Porta | Serviço | Identificação reportada pelo Nmap |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0) |
| 80/tcp | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 139/tcp | NetBIOS/SMB | Samba smbd 3.X–4.X (WORKGROUP) |
| 445/tcp | SMB | Samba smbd 3.X–4.X (WORKGROUP) |

O Nmap também identificou o host como ativo e informou um endereço MAC associado a uma placa de rede virtual Oracle VirtualBox.

**Interpretação:** a identificação de uma porta aberta e de um banner/versão é um indício para investigação. Isso, isoladamente, não comprova que o serviço esteja vulnerável nem que uma exploração seja possível. A versão apresentada pelo serviço também pode não refletir todos os patches aplicados.

### 3. Observação sobre a resolução DNS do Nmap

A primeira execução do scan terminou com uma asserção interna do Nmap (`massdns.cc`). A repetição com a opção `-n` foi concluída.

A opção `-n` evita consultas de resolução de nomes. O resultado indica que desabilitar a resolução DNS contornou o erro observado naquele teste, mas não comprova a causa raiz da falha.


### 4. Primeiro teste com SMB

Depois de encontrar as portas 139 e 445 abertas, fiz um teste para descobrir qual versão do SMB o Metasploitable utiliza.

Comando executado:

```bash
nmap -n -p 139,445 --script smb-protocols 192.168.56.102
```

O resultado mostrou:

```text
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds

Host script results:
| smb-protocols:
|   dialects:
|_    NT LM 0.12 (SMBv1) [dangerous, but default]
```

O teste identificou o SMBv1, uma versão antiga do protocolo de compartilhamento de arquivos. Essa versão já não é recomendada para uso em ambientes atuais, pois possui problemas de segurança conhecidos.

Isso não quer dizer que encontramos uma falha específica no servidor. Por enquanto, apenas descobrimos que ele aceita SMBv1.

Ainda falta descobrir quais pastas estão compartilhadas e quais informações o servidor permite consultar. Esse será o próximo passo.

### 5. Ver informações do servidor SMB

Depois de identificar que o servidor aceita SMBv1, executei outro comando para descobrir algumas informações da máquina:

```bash
nmap -n -p 139,445 --script smb-os-discovery 192.168.56.102
```

O resultado informou:

- Sistema: Unix, com Samba 3.0.20-Debian.
- Nome da máquina: `metasploitable`.
- Domínio: `localdomain`.
- Nome completo: `metasploitable.localdomain`.

O teste também mostrou o horário configurado no servidor: 29/11/2026. Como a varredura foi feita em 02/12/2026, o relógio da máquina parece estar atrasado.

Com isso, conseguimos conhecer melhor a máquina que estamos testando. Ainda falta verificar quais pastas ela compartilha. Esse será o próximo teste.

, por ser um compartilhamento especial usado para comunicação entre serviços, a indicação do Nmap não deve ser interpretada automaticamente como permissão para gravar arquivos comuns.

### 7. Conferir o acesso à pasta compartilhada

Depois, usei o `smbclient` para tentar abrir a pasta `tmp` sem informar usuário e senha:

```bash
smbclient -N //192.168.56.102/tmp -c 'ls'
```

O acesso anônimo foi aceito e consegui listar o conteúdo da pasta. Apareceram alguns arquivos e diretórios, como `4531.jsvc_up`, `.ICE-unix`, `.X11-unix` e `.X0-lock`.

Com isso, confirmei que é possível entrar no compartilhamento e visualizar sua listagem sem informar credenciais. Não testei a criação ou alteração de arquivos, então não vou afirmar que a gravação também funciona.

## Plano de testes e status

Os cenários abaixo só devem ser marcados como concluídos depois da execução e do registro de evidências reais.

| Cenário | Status | Evidência a registrar |
|---|---|---|
| Preparar Kali e Metasploitable 2 | Concluído | Configuração das VMs |
| Confirmar os IPs e a comunicação | Concluído | Endereços das duas máquinas |
| Identificar portas e serviços com Nmap | Concluído | Resultado do primeiro scan |
| Identificar a versão e informações do SMB | Concluído | Resultados dos scripts do Nmap |
| Listar compartilhamentos SMB | Concluído | Resultado do script smb-enum-shares |
| Verificar acesso anônimo ao compartilhamento tmp | Concluído | Listagem feita com smbclient |
| Testar autenticação FTP com Medusa | Pendente | Comando e resultado do teste |
| Registrar medidas de proteção | Em andamento | Recomendações básicas |


## Ferramentas abordadas

- **Nmap:** descoberta de hosts, portas e identificação de serviços/versões.
- **Medusa:** ferramenta modular para auditoria controlada de autenticação em serviços de rede.
- **Hydra e Ncrack:** ferramentas de teste de autenticação online, com módulos e características próprias.
- **John the Ripper:** auditoria de senhas a partir de hashes obtidos de forma autorizada; não é equivalente a uma ferramenta de login online.
- **DVWA:** aplicação web deliberadamente vulnerável para treinamento.

## Recomendações de mitigação

- Adotar senhas longas, únicas e armazenadas em gerenciador.
- Implementar MFA, especialmente em acessos administrativos e remotos.
- Aplicar limitação de tentativas, atrasos progressivos e detecção de padrões distribuídos, avaliando o risco de bloqueio indevido de contas.
- Monitorar falhas de autenticação e tentativas distribuídas entre várias contas.
- Desabilitar serviços desnecessários e restringir acesso por firewall e segmentação.
- Substituir FTP simples por SFTP/FTPS quando aplicável e desabilitar acesso anônimo não necessário.
- Manter sistemas, serviços e aplicações atualizados.
- Restringir SMB às redes e aos usuários que realmente precisam dele; desabilitar SMBv1 quando não necessário.
- Aplicar privilégio mínimo, revisar contas e centralizar logs.

## Estrutura do repositório

```text
.
├── README.md
├── docs/
│   ├── ambiente.md
│   ├── nmap.md
│   └── smb.md
├── evidencias/
│   └── README.md
├── wordlists/
│   └── README.md
└── mitigacoes/
    └── README.md
```

## Cuidados antes de publicar

- Não publicar senhas reais, tokens, cookies, chaves privadas ou arquivos de configuração pessoais.
- Utilizar somente contas fictícias criadas para o laboratório.
- Revisar as capturas de tela para ocultar dados pessoais e informações de redes que não façam parte do laboratório.
- Não incluir dumps de hashes, listas de credenciais reais ou dados de terceiros.
- As wordlists do projeto devem ser pequenas, sintéticas e destinadas exclusivamente ao laboratório.

## Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa – documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap Reference Guide](https://nmap.org/book/)
- [DVWA](https://github.com/digininja/DVWA)
- [GitHub – sintaxe básica de Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

**Status da documentação:** versão inicial. Os testes específicos com Medusa, SMB/password spraying e DVWA ainda não foram executados ou documentados neste repositório.
