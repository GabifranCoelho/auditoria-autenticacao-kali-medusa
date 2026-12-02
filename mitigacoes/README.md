# Recomendações de mitigação

## FTP
- Desabilitar FTP simples quando não for necessário.
- Preferir SFTP ou FTPS.
- Restringir acesso por firewall e segmentação.
- Desabilitar autenticação anônima e monitorar falhas.

## SSH
- Manter OpenSSH atualizado.
- Preferir chaves e MFA quando aplicável.
- Restringir usuários e origem das conexões.
- Desabilitar autenticação por senha quando a operação permitir.

## HTTP / aplicações web
- Manter servidor e aplicações atualizados.
- Aplicar HTTPS.
- Implementar rate limiting e proteção contra automação abusiva.
- Evitar mensagens de autenticação que revelem se usuário existe.
- Monitorar falhas e padrões anormais.

## SMB
- Desabilitar SMBv1.
- Restringir portas 139/445 por firewall e segmentação.
- Desabilitar guest/anonymous quando não necessário.
- Aplicar privilégio mínimo e auditoria de compartilhamentos.

## Autenticação em geral
- Senhas longas e únicas.
- MFA.
- Detecção de brute force, credential stuffing e password spraying.
- Limitação de tentativas e alertas.
- Resposta a incidentes e revisão periódica de contas.
