Medusa 

Objetivo principal: ferramenta de brute-force paralela para testar autenticações remotas em massa (vários hosts/contas), focada em velocidade e escala.

Uso típico: auditoria/pen-test (com autorização) para identificar credenciais fracas em serviços como SSH, FTP, etc.

Hydra (THC-Hydra)

Objetivo principal: realizar ataques de força bruta e dicionário contra serviços de autenticação remota, com amplo suporte a protocolos e opções de configuração.

Uso típico: avaliação de segurança para descobrir contas com senhas fracas ou políticas inadequadas; muito usado por pentesters.

Diferença rápida: Medusa privilegia desempenho e execução em larga escala; Hydra tem suporte mais amplo de protocolos e maior adoção/comunidade.

é: ferramenta de cracking de autenticação em rede desenvolvida pelo time do Nmap.

Objetivo principal: testar logins/serviços em rede (SSH, RDP, FTP, etc.) de forma paralela e eficiente para avaliar pontos fracos em autenticação remota.

John the Ripper (John)

O que é: um cracker de senhas para hashes (arquivo local) com múltiplos modos (dicionário, regra, força bruta, híbrido).

Objetivo principal: recuperar senhas a partir de hashes (auditoria de senhas, testes offline de força/qualidade de senhas).

WPScan

O que é: scanner de vulnerabilidades específico para WordPress.

Objetivo principal: identificar plugins/themes vulneráveis, versões desatualizadas, usuários expostos e possíveis pontos de entrada em sites WordPress.

Patator

O que é: ferramenta modular de brute-force e fuzzing (substituiu/é alternativa a várias ferramentas), altamente configurável para múltiplos protocolos.

Objetivo principal: realizar ataques automatizados (login bruteforce, fuzzing de parâmetros) com controle fino sobre retries, backoff, payloads e parsing de respostas.