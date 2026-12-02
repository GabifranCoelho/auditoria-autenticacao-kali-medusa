# Ambiente de laboratório

## Componentes

- Hospedeiro: Windows.
- Hipervisor: Oracle VirtualBox 7.2.22.
- Atacante: Kali Linux 2026.3 (AMD64, imagem pronta para VirtualBox).
- Alvo: Metasploitable 2.
- Rede: Host-Only do VirtualBox.

## Endereçamento observado

| Máquina | Interface | IPv4 observado |
|---|---|---|
| Kali Linux | `eth0` | `192.168.56.101/24` |
| Metasploitable 2 | `eth0` | `192.168.56.102/24` |

Esses endereços foram observados durante a configuração e podem mudar com o DHCP. Confirme com `ip addr` antes de cada exercício.

## Por que Host-Only?

O modo Host-Only cria uma rede virtual entre o hospedeiro e as VMs conectadas a esse adaptador. Ele permite que Kali e Metasploitable se comuniquem sem colocar o alvo vulnerável diretamente na rede física. O modo Host-Only não fornece acesso à internet por padrão.

## Verificações

No Kali e no Metasploitable:

```bash
ip addr
```

Para confirmar a comunicação a partir do Kali (substituir pelo IP atual do alvo):

```bash
ping -c 4 192.168.56.102
```

## Segurança do laboratório

- Manter o Metasploitable em Host-Only.
- Não usar modo Bridge no Metasploitable.
- Não criar redirecionamentos de portas para o alvo.
- Utilizar somente contas fictícias e dados sintéticos.
- Desligar as VMs quando não estiverem em uso.
