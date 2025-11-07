Conceitos apresentados: 

🔐 Autenticação sem estado (stateless)

O servidor não guarda sessão do usuário.

As informações de autenticação (como tokens JWT) são auto-contidas e validadas a cada requisição.

Vantagem: escalabilidade e menor carga de sessão.

Desvantagem: revogar tokens é mais difícil.

🔒 Autenticação com estado (stateful)

O servidor mantém o estado da sessão do usuário (ex.: ID de sessão salvo em memória ou banco).

Cada requisição é validada consultando esse estado.

Vantagem: fácil invalidar sessões.

Desvantagem: menos escalável — exige controle centralizado de sessões.

🌐 Autenticação federada

O processo de autenticação é delegado a um provedor externo (ex.: Google, Microsoft, Facebook).

O usuário faz login em um serviço confiável e usa esse mesmo login em outros sistemas.

Padrões comuns: OAuth 2.0, OpenID Connect, SAML.

Exemplo: “Entrar com Google”.

🧩 Ataque de permutação (Permutation attack)

O atacante permuta (troca a ordem ou combinações) de partes conhecidas das credenciais (nomes, números, palavras comuns) para gerar variações de senhas.

Exemplo: de “Joao2024!” gerar “2024Joao!”, “Joao!2024”, etc.

É uma forma de ataque de dicionário inteligente.

⚔️ Ataque híbrido

Combina ataque de dicionário + ataque de força bruta.

O atacante começa com uma lista de palavras conhecidas (dicionário) e aplica mutações automáticas (ex.: adiciona números, símbolos, letras maiúsculas/minúsculas).

Exemplo: de “senha” → “Senha1”, “S3nha!”, “senha2024”, etc.

Muito usado por ferramentas como Hashcat.

Password Spraying 👉 o atacante tenta poucas senhas comuns (ex.: 123456, Password123) em muitos usuários diferentes para evitar bloqueios.

Foco: descobrir contas com senhas fracas.

Credential Stuffing 👉 o atacante usa pares de login e senha vazados de outros sites e testa em vários serviços, aproveitando quem reutiliza senhas.

Foco: explorar credenciais reais obtidas em vazamentos.








