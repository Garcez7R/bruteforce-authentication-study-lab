## 🎯 Objetivo do Projeto

*   Demonstrar compreensão de técnicas de autenticação exploradas por adversários
*   Mapear ataques ao MITRE ATT&CK
*   Identificar indicadores de comprometimento
*   Propor controles de mitigação

⚠️ Aviso Legal
Este projeto é exclusivamente educacional. Todos os cenários descritos referem-se a ambientes controlados e intencionalmente vulneráveis. A execução dessas técnicas contra sistemas sem autorização é ilegal.

# 🛡️ Simulação Conceitual de Ataques de Brute Force com Medusa e Kali Linux

## 1. Introdução

Este projeto visa explorar, de forma conceitual, a dinâmica dos ataques de força bruta (Brute Force) e pulverização de senhas (Password Spraying) em ambientes controlados. Utilizando as ferramentas Medusa e Kali Linux, em conjunto com máquinas virtuais vulneráveis como Metasploitable 2 e Damn Vulnerable Web Application (DVWA), o objetivo é compreender as metodologias de ataque, as vulnerabilidades exploradas e, crucialmente, as estratégias de prevenção e mitigação. Este documento serve como um guia teórico para a implementação e documentação de tais simulações, focando na compreensão dos princípios subjacentes sem a necessidade de execução prática direta para fins de demonstração.

## 2. Contexto do Desafio

Este trabalho foi desenvolvido como parte do Bootcamp Riachuelo Cibersegurança, uma iniciativa da DIO em parceria com a Riachuelo. O desafio proposto incentiva a aplicação de conhecimentos em segurança ofensiva e defensiva, promovendo a criação de um perfil técnico robusto através da documentação de experiências e aprendizados.

## 3. Conceitos Fundamentais

### 3.1 Ataques de Força Bruta (Brute Force)

Um ataque de força bruta consiste em tentar sistematicamente todas as combinações possíveis de caracteres para adivinhar uma senha, chave de criptografia ou credencial de login. Embora possa ser demorado, é eficaz contra senhas curtas ou fracas. Ferramentas como o Medusa automatizam esse processo, testando milhares de combinações por segundo.

### 3.2 Pulverização de Senhas (Password Spraying)

Ao contrário do brute force tradicional, que tenta múltiplas senhas para um único usuário, o password spraying tenta uma única senha comum contra múltiplos nomes de usuário. Essa técnica é frequentemente utilizada para evitar bloqueios de conta que são acionados após várias tentativas falhas de login para um mesmo usuário, tornando-a mais discreta.

### 3.3 Wordlists

Wordlists são arquivos de texto que contêm listas de palavras, senhas comuns ou nomes de usuário. Elas são essenciais para ataques de dicionário, uma variação do brute force que testa senhas baseadas em listas pré-definidas, que podem ser mais eficientes do que tentar todas as combinações possíveis.

## 4. Mapeamento ao MITRE ATT&CK

Os cenários simulados podem ser mapeados às seguintes técnicas do framework MITRE ATT&CK, demonstrando como ataques de autenticação se enquadram em técnicas amplamente reconhecidas na indústria de cibersegurança:

*   **T1110 – Brute Force**: Técnica utilizada para obter acesso inicial por meio da tentativa sistemática de credenciais. Abrange a tentativa de adivinhar senhas, chaves ou frases-passe, explorando a fraqueza de credenciais ou a ausência de mecanismos de bloqueio de conta.
    *   **T1110.001 – Password Guessing**: Foca na tentativa de adivinhar senhas, muitas vezes usando listas de senhas comuns ou padrões previsíveis.
    *   **T1110.003 – Password Spraying**: Caracteriza-se pela tentativa de uma única senha contra múltiplos nomes de usuário, visando evitar bloqueios de conta e aumentar as chances de sucesso em ambientes com políticas de senhas fracas.
*   **T1078 – Valid Accounts**: Caso o ataque seja bem-sucedido, o adversário passa a utilizar credenciais legítimas, dificultando a detecção. Esta técnica envolve o uso de contas válidas (obtidas por força bruta, phishing, etc.) para manter o acesso, escalar privilégios ou realizar outras ações maliciosas dentro do ambiente comprometido.

## 5. Ferramentas e Ambientes (Conceitual)

### 5.1 Kali Linux

Uma distribuição Linux baseada em Debian, amplamente utilizada por profissionais de segurança e pentesters. O Kali Linux vem pré-instalado com centenas de ferramentas de segurança, incluindo o Medusa, Nmap, Metasploit Framework, entre outras.

### 5.2 Medusa

Uma ferramenta de força bruta rápida, paralela e modular, projetada para testar a segurança de serviços de autenticação em diversos protocolos, como FTP, SSH, HTTP, SMB, entre outros. Sua capacidade de operar em múltiplos threads permite ataques eficientes contra múltiplos alvos ou credenciais simultaneamente.

### 5.3 Metasploitable 2

Uma máquina virtual Ubuntu Linux intencionalmente vulnerável, desenvolvida pela Rapid7. É um ambiente ideal para praticar testes de penetração e aprender sobre vulnerabilidades comuns em sistemas e serviços de rede, como FTP e SMB.

### 5.4 Damn Vulnerable Web Application (DVWA)

Uma aplicação web PHP/MySQL que é propositalmente vulnerável. O DVWA oferece um ambiente seguro para que desenvolvedores e profissionais de segurança possam testar e aprender sobre vulnerabilidades web comuns, como injeção SQL, XSS e, neste contexto, ataques de força bruta em formulários de login.

## 6. Cenários de Ataque Simulados (Conceitual)

### 6.1 Ataque de Força Bruta em FTP (Metasploitable 2)

Conceito: O serviço FTP no Metasploitable 2 frequentemente possui credenciais padrão ou fracas. Um atacante pode usar o Medusa para tentar adivinhar essas credenciais, explorando a falta de políticas de senhas robustas.

Comando (Exemplo Conceitual):

```bash
medusa -h [IP_DO_METASPLOITABLE2] -u msfadmin -P [CAMINHO_PARA_WORDLIST] -M ftp
```

*   `-h`: Define o endereço IP do alvo.
*   `-u`: Especifica um nome de usuário (ou `-U` para um arquivo de usuários).
*   `-P`: Indica o caminho para a wordlist de senhas.
*   `-M ftp`: Ativa o módulo FTP do Medusa.

### 6.2 Ataque de Força Bruta em Formulário Web (DVWA)

Conceito: Formulários de login web são alvos comuns para ataques de força bruta. No DVWA, o módulo web-form do Medusa pode ser configurado para interagir com o formulário de login, enviando combinações de usuário e senha até encontrar uma credencial válida. A complexidade aumenta com a necessidade de gerenciar cookies de sessão e tokens CSRF em níveis de segurança mais altos.

Comando (Exemplo Conceitual para DVWA - Nível Baixo):

```bash
medusa -h [IP_DO_DVWA] -u admin -P [CAMINHO_PARA_WORDLIST] -M web-form -m FORM: "/vulnerabilities/brute/index.php" -m DENY-SIGNAL: "Login failed" -m FORM-DATA: "GET?username=^USER^&password=^PASS^&Login=Login" -H "Cookie: security=low; PHPSESSID=[SEU_PHPSESSID]"
```

Nota Técnica: Dependendo da versão do Medusa, o módulo correto para formulários HTTP pode ser `-M http` ou `-M http-form` em vez de `-M web-form`. Recomenda-se verificar a documentação da versão específica do Medusa utilizada para garantir a sintaxe correta.

*   `-m FORM`: Especifica o caminho do formulário no servidor web.
*   `-m DENY-SIGNAL`: Define o texto que indica uma tentativa de login falha.
*   `-m FORM-DATA`: Mapeia os campos do formulário para os placeholders `^USER^` e `^PASS^` do Medusa.
*   `-H`: Permite a inclusão de cabeçalhos HTTP, como cookies de sessão, que são cruciais para manter o estado da sessão no DVWA.

### 6.3 Pulverização de Senhas (Password Spraying) em SMB

Conceito: O protocolo SMB (Server Message Block) é comum em redes Windows e pode ser vulnerável a ataques de pulverização de senhas. Antes de realizar o ataque, é fundamental enumerar os usuários válidos do sistema. Ferramentas como nmap com scripts específicos ou enum4linux podem ser usadas para essa finalidade. Uma vez que a lista de usuários é obtida, o Medusa pode tentar uma senha comum contra cada um deles.

Passos (Conceitual):

1.  **Enumeração de Usuários**: Utilizar ferramentas como nmap com o script `smb-enum-users.nse` ou `enum4linux` para identificar nomes de usuário válidos no alvo SMB.

    ```bash
    nmap -p 445 --script smb-enum-users.nse [IP_DO_ALVO]
    ```

2.  **Ataque com Medusa**: Com a lista de usuários em mãos, o Medusa tenta uma senha única (e comum) contra cada usuário.

    ```bash
    medusa -h [IP_DO_ALVO] -U [CAMINHO_PARA_LISTA_DE_USUARIOS] -p [SENHA_UNICA] -M smbnt
    ```

*   `-U`: Caminho para o arquivo contendo a lista de usuários enumerados.
*   `-p`: A senha única a ser testada contra todos os usuários.
*   `-M smbnt`: Ativa o módulo SMB do Medusa.

## 7. Medidas de Prevenção e Mitigação

Para proteger sistemas contra ataques de força bruta e pulverização de senhas, é essencial implementar uma defesa em profundidade:

*   **Políticas de Senhas Fortes**: Exigir senhas complexas, longas e únicas, com combinações de letras maiúsculas e minúsculas, números e caracteres especiais. A educação dos usuários sobre a importância de senhas seguras é fundamental.
*   **Bloqueio de Conta (Account Lockout)**: Configurar sistemas para bloquear contas após um número limitado de tentativas de login falhas. Isso impede ataques de força bruta, mas pode ser explorado em ataques de negação de serviço se não for bem configurado.
*   **Autenticação Multifator (MFA/2FA)**: Adicionar uma camada extra de segurança, exigindo um segundo fator de autenticação (como um código enviado para o celular) além da senha.
*   **Monitoramento de Logs e SIEM**: Implementar sistemas de gerenciamento de eventos e informações de segurança (SIEM) para monitorar logs de autenticação e detectar padrões de ataques. Ferramentas como Fail2Ban podem automatizar o bloqueio de IPs maliciosos.
*   **Renomear Usuários Padrão**: Alterar nomes de usuário padrão (ex: admin, guest, msfadmin) para dificultar a enumeração de contas válidas.
*   **Limitação de Taxa (Rate Limiting)**: Restringir o número de tentativas de login permitidas em um determinado período de tempo por endereço IP ou por usuário.

### 7.1 Riscos Operacionais

*   Bloqueios indevidos de contas legítimas
*   Possibilidade de DoS via Account Lockout
*   Falsos positivos em monitoramento
*   Exposição de credenciais reutilizadas

A implementação de controles deve equilibrar segurança e usabilidade.

### 7.2 Indicadores de Comprometimento (IoCs)

Os Indicadores de Comprometimento (IoCs) são artefatos forenses que indicam uma possível intrusão ou atividade maliciosa em um sistema ou rede. A detecção e análise de IoCs são cruciais para equipes de segurança (SOCs) identificarem e responderem a ataques. Para ataques de força bruta e pulverização de senhas, os seguintes IoCs são relevantes:

*   **Alto volume de tentativas de login falhas** em curto intervalo de tempo para um único usuário.
*   **Tentativas distribuídas contra múltiplas contas (password spraying)**, onde uma mesma senha é testada em diversos usuários.
*   **Logs com padrão sequencial de usernames** sendo testados, indicando uma enumeração de usuários.
*   **Múltiplos eventos 4625 (Windows)**, que correspondem a falhas de auditoria de logon em sistemas Windows.
*   **Tráfego repetitivo em portas comuns de serviços** como 21 (FTP), 22 (SSH) ou 445 (SMB), especialmente se o tráfego for incomum ou de IPs suspeitos.
*   **Múltiplas tentativas originadas de IPs geograficamente inconsistentes** com o perfil do usuário.
*   **Tentativas de login fora do horário padrão de expediente**.
*   **Uso de protocolos legados (ex: NTLMv1)** para autenticação, que são mais vulneráveis.

### 7.3 Estratégias de Detecção em Ambiente Corporativo

Em um ambiente corporativo, a detecção eficaz de ataques de força bruta e pulverização de senhas exige uma abordagem multifacetada, integrando diversas ferramentas e processos de segurança. As principais estratégias incluem:

*   **Correlação de eventos no SIEM (Security Information and Event Management)**: Sistemas SIEM coletam e analisam logs de segurança de múltiplas fontes, permitindo a correlação de eventos para identificar padrões de ataque que seriam difíceis de detectar isoladamente. Regras de correlação podem alertar sobre um número excessivo de falhas de login em um curto período ou tentativas de login de IPs incomuns.
*   **Análise de comportamento (UEBA - User and Entity Behavior Analytics)**: Soluções UEBA utilizam algoritmos de aprendizado de máquina para estabelecer uma linha de base do comportamento normal de usuários e entidades. Desvios significativos dessa linha de base, como tentativas de login em horários incomuns ou de locais geográficos atípicos, podem indicar um ataque.
*   **Monitoramento de brute force via firewall e IPS/IDS**: Firewalls de próxima geração e sistemas de prevenção/detecção de intrusões (IPS/IDS) podem ser configurados para identificar e bloquear automaticamente tentativas de força bruta, analisando o volume e a frequência de tentativas de conexão a serviços de autenticação.
*   **Bloqueio automático por IDS/IPS**: Além do monitoramento, sistemas IDS/IPS podem ser configurados para bloquear automaticamente endereços IP que demonstrem comportamento de força bruta, protegendo os sistemas antes que o ataque seja bem-sucedido.
*   **Integração com Active Directory e outros diretórios de identidade**: A integração de sistemas de segurança com o Active Directory (AD) ou outros serviços de diretório permite a aplicação de políticas de bloqueio de conta e o monitoramento centralizado de eventos de autenticação, facilitando a detecção e resposta a ataques contra credenciais.

### 7.4 Matriz de Risco Simplificada

Para uma avaliação mais estratégica, a seguir é apresentada uma matriz de risco simplificada, que categoriza a probabilidade e o impacto de vetores de ataque comuns relacionados a credenciais:

| Vetor de Ataque      | Impacto | Probabilidade | Risco  |
| :------------------- | :------ | :------------ | :----- |
| FTP fraco            | Alto    | Médio         | Alto   |
| Password spraying AD | Crítico | Alto          | Crítico|

Esta matriz auxilia na priorização de defesas, focando nos riscos que representam a maior ameaça para a organização.

## 8. Diferença entre Abordagem Ofensiva e Defensiva

Este estudo demonstra como técnicas ofensivas podem ser utilizadas de forma ética para:

*   Identificar falhas de autenticação
*   Testar políticas de senha
*   Avaliar exposição de credenciais reutilizadas
*   Melhorar controles de segurança

O conhecimento dessas técnicas é essencial para equipes Blue Team e SOC.

## 9. Conclusão

A segurança ofensiva não deve ser vista como ataque, mas como ferramenta de validação de controles. A maturidade em cibersegurança depende da capacidade de antecipar técnicas adversárias e transformar conhecimento ofensivo em resiliência defensiva. Este estudo conceitual sobre ataques de força bruta e pulverização de senhas, utilizando ferramentas como Medusa e Kali Linux contra ambientes vulneráveis, ressalta a importância de uma postura de segurança proativa. A compreensão das técnicas de ataque é o primeiro passo para desenvolver defesas eficazes e proteger sistemas contra acessos não autorizados. A documentação detalhada desses processos, mesmo que teórica, contribui significativamente para o desenvolvimento de um perfil técnico sólido em cibersegurança.

## 10. Referências

[1] Medium - Medusa Brute Force Attack on Metasploitable 2
[2] Infosec Writeups - Internal Password Spraying from Linux: Attacking Active Directory
[3] FreeCodeCamp - How to Use Medusa for Fast, Multi-Protocol Brute-Force Attacks
[4] Kali Linux – Site Oficial
[5] Rapid7 Documentation - Metasploitable 2 Exploitability Guide
[6] GeekInstitute Blog - How to Set Up Damn Vulnerable Web Application (DVWA) on Kali Linux

Desenvolvido por: Rafael Garcez
Este projeto foi desenvolvido como parte do Bootcamp Riachuelo Cibersegurança, uma parceria da DIO com a Riachuelo, disponível em: https://web.dio.me/track/riachuelo-ciberseguranca
