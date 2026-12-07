Markdown
# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto desenvolvido para o desafio da **DIO** com o objetivo de compreender como funcionam ataques automatizados de quebra de credenciais em diferentes protocolos e quais medidas de defesa evitam esse tipo de exploração.


---

## 1. Arquitetura do Ambiente

* **Máquina Atacante:** Kali Linux (com ferramentas `nmap` e `medusa`).
* **Máquina Alvo:** Metasploitable 2 + DVWA.
* **Rede:** Isolada.

### Reconhecimento Inicial
Antes de iniciar qualquer teste de autenticação, utilizei o `nmap` para identificar o IP do alvo na rede interna e verificar quais portas e serviços estavam expostos:

```bash
# Descobrir hosts ativos na rede Host-Only
nmap -sn 192.168.56.0/24

# Verificar portas e versões dos serviços no alvo (ex: 192.168.56.101)
nmap -sV -p 21,80,139,445 192.168.56.101
2. Cenários de Teste com Medusa
O Medusa foi escolhido por permitir testes paralelos e modulares em diversos serviços de rede.

Cenário 1: Força Bruta no Serviço FTP (Porta 21)
O serviço FTP no Metasploitable 2 não possui bloqueio após tentativas falhas, permitindo testar combinações de senhas para um usuário conhecido (msfadmin).

Bash
medusa -h 192.168.56.101 -u msfadmin -P wordlists/senhas.txt -M ftp -t 2 -f
O que cada parâmetro faz:

-h: IP do host alvo.

-u: Usuário único a ser testado.

-P: Caminho da wordlist de senhas.

-M ftp: Define o módulo do protocolo FTP.

-t 2: Limita a 2 threads simultâneas para não travar o serviço.

-f: Encerra o ataque assim que encontrar a primeira senha válida.

Cenário 2: Automação em Formulário Web (DVWA)
No DVWA (configurado no nível de segurança Low), o objetivo foi automatizar o envio de requisições HTTP POST na página de login (login.php), identificando o sucesso pela ausência da mensagem de erro padrão.

Bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M web-form \
  -m DIR:/dvwa/login.php \
  -m FORM-DATA:"username=_USER_&password=_PASS_&Login=Login" \
  -m DENY-STRING:"Username and/or password incorrect" -t 2
Observação: Ao elevar a segurança do DVWA para Medium ou High, a aplicação passa a exigir tokens anti-CSRF dinâmicos e adiciona atrasos na resposta, bloqueando ataques diretos simples desse tipo.

Cenário 3: Enumeração e Password Spraying em SMB (Portas 139/445)
Diferente da força bruta tradicional (muitas senhas para um usuário), o Password Spraying testa uma única senha comum contra vários usuários para evitar bloqueios de conta por excesso de tentativas.

Enumeração de usuários disponíveis:

Bash
enum4linux -U 192.168.56.101
Execução do Password Spraying com Medusa:

Bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -p msfadmin -M smbnt -t 2
Destaque: O uso de -U (lista de usuários) combinado com -p minúsculo (senha única fixa) caracteriza a técnica de spraying.

3. Medidas de Mitigação e Defesa
Com base nas falhas exploradas no laboratório, as principais contramedidas para proteger ambientes reais são:

Bloqueio de Conta e Rate Limiting: Limitar a quantidade de tentativas falhas por minuto/IP (usando ferramentas como Fail2Ban no Linux ou políticas de bloqueio no Active Directory/SMB).

Autenticação Multifator (MFA): Mesmo que uma senha fraca seja descoberta via password spraying, o segundo fator impede o acesso não autorizado.

Políticas de Senhas Fortes: Proibir senhas padrão (admin, msfadmin, 123456) e exigir comprimento mínimo maior, tornando wordlists comuns ineficazes.

Tokens Anti-CSRF e CAPTCHA em Formulários Web: Impedem que scripts automatizados enviem milhares de requisições de login em sequência.

Desativação de Protocolos Legados: Substituir FTP por SFTP/FTPS e desabilitar versões antigas do SMB (como SMBv1).

4. Conclusão e Aprendizados
A prática mostrou que serviços mal configurados ou com senhas padrão são comprometidos em poucos segundos com ferramentas automatizadas. Além da parte ofensiva, o principal aprendizado foi entender a diferença entre força bruta tradicional e password spraying, e como controles simples de defesa (como bloqueio por tentativas e tokens de sessão) aumentam drasticamente o custo e a dificuldade de um ataque.
