# Prompt Codex — LotteryLab

Este arquivo contém o prompt principal usado para orientar a implementação do projeto no Codex.

## Produto

LotteryLab é um SaaS experimental focado em estudo estatístico, histórico de resultados e geração experimental de jogos para loterias, sem promessa de ganho.

## Stack obrigatória

- Laravel 13
- Vue.js 3
- TypeScript
- MySQL
- Tailwind CSS
- Vite
- Inertia.js

## Regras principais

- Seguir SOLID e Clean Code.
- Usar Controllers finos.
- Usar Services para regras de negócio.
- Usar Form Requests para validação.
- Usar Policies para autorização.
- Usar Enums quando fizer sentido.
- Criar painel admin.
- Criar CRUD de planos.
- Criar pelo menos um Plano Gratuito.
- Criar SEO básico.
- Criar `public/robots.txt`.
- Criar `public/sitemap.xml`.
- Criar manual em Markdown.
- Preparar deploy para VPS Hostinger KVM 1 com CloudPanel, Nginx, PHP-FPM, MySQL e Cloudflare.

## Aviso legal e comunicação responsável

O sistema não pode prometer aumento garantido de chances.

O sistema não pode usar linguagem como:

- ganho garantido
- previsão certeira
- renda com loteria
- estratégia infalível
- lucro garantido
- método vencedor

Incluir disclaimer visível:

"Ferramenta de estudo estatístico e entretenimento. Não garante premiações, não prevê resultados e não aumenta de forma garantida as chances de ganho."

## Prompt completo

Você é um arquiteto de software sênior especialista em Laravel 13, Vue.js 3, TypeScript, MySQL, sistemas estatísticos, SOLID, Clean Code e produtos SaaS com comunicação responsável.

Crie um SaaS chamado "Minha Loteria Lab", focado em estudo estatístico, histórico de resultados e geração experimental de jogos para loterias, sem promessa de ganho.

Stack:
- Laravel 13
- Vue.js 3
- TypeScript
- MySQL
- Tailwind CSS
- Vite
- Inertia.js com Vue 3
- Autenticação compatível com Laravel 13

Objetivo:
Permitir que usuários estudem resultados históricos, visualizem estatísticas e gerem jogos experimentais com filtros configuráveis.

Atenção legal e comunicação:
- O sistema não pode prometer aumento garantido de chances.
- O sistema não pode usar linguagem de aposta garantida, lucro, renda ou previsão.
- Incluir disclaimer visível:
  "Ferramenta de estudo estatístico e entretenimento. Não garante premiações, não prevê resultados e não aumenta de forma garantida as chances de ganho."
- Incluir Termos de Uso com esse aviso.

Personas:
1. Usuário que gosta de estudar padrões estatísticos.
2. Jogador recreativo que quer organizar jogos.
3. Pessoa curiosa sobre frequência, atrasos e combinações.
4. Usuário técnico que valoriza estatísticas.

Funcionalidades do usuário:
- Cadastro/login.
- Dashboard:
  - modalidades disponíveis;
  - últimos resultados;
  - jogos gerados no mês;
  - limite do plano.
- Módulo de resultados:
  - cadastrar resultados manualmente;
  - listar concursos;
  - filtrar por modalidade;
  - visualizar dezenas sorteadas.
- Módulo de estudos:
  - frequência;
  - atrasos;
  - pares/ímpares;
  - primos;
  - soma;
  - faixas de soma;
  - repetição com concurso anterior;
  - sequências.
- Módulo gerador:
  - modalidade;
  - quantidade de jogos;
  - dezenas por jogo;
  - filtros:
    - pares/ímpares;
    - primos;
    - soma mínima/máxima;
    - sequência máxima;
    - evitar jogos já sorteados;
    - diversidade entre jogos.
- Histórico de jogos gerados pelo usuário.
- Exportação simples.
- Cores configuráveis por variáveis.

Painel admin:
- Role admin.
- CRUD de planos.
- CRUD de usuários.
- Admin altera plano manualmente.
- Configurações globais:
  - nome;
  - domínio;
  - e-mail;
  - cores;
  - SEO;
  - limites.
- CRUD de modalidades:
  - nome;
  - quantidade total de números;
  - quantidade sorteada;
  - mínimo/máximo para geração;
  - ativo/inativo.
- CRUD/admin de resultados.
- Relatórios:
  - usuários por plano;
  - jogos gerados;
  - modalidades mais usadas.

Planos:
- Gratuito:
  - limite de jogos gerados por mês;
  - acesso básico aos estudos.
- Pro:
  - mais jogos;
  - filtros avançados;
  - histórico maior.
- Plus:
  - geração ampliada;
  - exportações;
  - recursos experimentais.

SEO:
- Home pública.
- Recursos.
- Preços.
- Termos.
- Privacidade.
- Página pública explicando limitações e aviso de responsabilidade.
- Implementar metatags, canonical, Open Graph, Twitter Card.
- Schema.org SoftwareApplication.
- Criar public/robots.txt.
- Criar public/sitemap.xml.
- Não indexar dashboard, gerador autenticado, histórico do usuário ou admin.

Arquitetura:
- Services:
  - DrawResultService;
  - StatisticsService;
  - GameGeneratorService;
  - GameScoringService;
  - PlanLimitService.
- Form Requests.
- Policies.
- Enums:
  - LotteryType;
  - UserRole.
- Seeders:
  - admin;
  - planos;
  - modalidades básicas;
  - configurações.
- Factories.
- Testes:
  - cadastro de resultado;
  - geração respeitando filtros;
  - limite do plano gratuito;
  - usuário só acessa seu histórico;
  - admin altera plano.

Entidades:
- User
- Plan
- UserPlan
- LotteryModality
- Contest
- DrawResult
- GeneratedGame
- GeneratedGameNumber
- AppSetting

Manual:
- Criar docs/MANUAL.md.
- Explicar:
  - resultados;
  - estudos;
  - gerador;
  - limitações;
  - planos;
  - painel admin.
- Criar README.md.
- Criar docs/DEPLOY.md para VPS Hostinger KVM 1.

Não implementar pagamento online no MVP. Não implementar promessas de resultado. Manter comunicação responsável.

### Regras globais do projeto:

1. Stack obrigatória:
   - Laravel 13
   - Vue.js 3
   - TypeScript
   - MySQL
   - Tailwind CSS
   - Vite

2. Arquitetura:
   - Seguir SOLID, Clean Code e separação de responsabilidades.
   - Controllers devem ser finos.
   - Usar Form Requests para validação.
   - Usar Policies para autorização.
   - Usar Services/Actions para regras de negócio.
   - Usar Enums para status, roles e tipos fixos.
   - Usar migrations com foreign keys, índices e constraints.
   - Usar seeders para dados iniciais.
   - Usar factories e testes mínimos.

3. SaaS:
   - Todo projeto deve ter planos.
   - Deve existir no mínimo Plano Gratuito.
   - Planos devem ser configuráveis pelo painel admin.
   - Admin deve poder alterar plano do usuário manualmente.
   - Não implementar pagamento online no MVP.
   - Preparar estrutura para futura integração com cobrança.

4. Admin:
   - Criar role admin.
   - Criar painel admin protegido.
   - Admin deve gerenciar usuários, planos e configurações globais.
   - Admin deve visualizar relatórios básicos.

5. SEO:
   - Criar páginas públicas:
     - Home
     - Recursos
     - Preços
     - Termos de Uso
     - Política de Privacidade
   - Implementar title, meta description, canonical, Open Graph e Twitter Card.
   - Criar Schema.org SoftwareApplication quando aplicável.
   - Criar public/robots.txt.
   - Criar public/sitemap.xml.
   - Não indexar rotas autenticadas, admin, dashboard ou dados privados.

6. Front-end:
   - Usar Vue 3 com TypeScript.
   - Componentizar telas e elementos reutilizáveis.
   - Usar Tailwind CSS.
   - Cores principais devem ser configuráveis via variáveis CSS.
   - Evitar cores hardcoded espalhadas no projeto.
   - Criar layout público, layout autenticado e layout admin.

7. Deploy:
   - Preparar para VPS KVM 1 da Hostinger com Nginx, PHP-FPM, MySQL e Node.
   - Criar docs/DEPLOY.md.
   - Documentar:
     - composer install
     - npm install
     - npm run build
     - php artisan migrate --seed
     - php artisan storage:link
     - permissões
     - configuração .env
     - cache de config, routes e views

8. Documentação:
   - Criar / Atualizart README.md técnico.
   - Criar / Atualizart docs/MANUAL.md para uso do sistema.
   - Criar / Atualizart docs/ROADMAP.md com melhorias futuras.
   - Criar / Atualizart docs/DEPLOY.md.

9. Segurança:
   - Isolar dados por usuário.
   - Nunca permitir que um usuário acesse dados de outro.
   - Validar permissões via Policies.
   - Proteger rotas admin.
   - Não expor dados privados no sitemap.
   - Não indexar páginas privadas.

10. Qualidade:
   - Criar testes mínimos para regras principais.
   - Evitar overengineering.
   - Priorizar MVP funcional, limpo, simples e evolutivo.