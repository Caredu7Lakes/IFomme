# iFoome – Delivery

MVP web mobile-first para pequenos restaurantes.

## Rodar localmente
1. Instale Node.js 18 ou superior.
2. Na pasta do projeto, execute `npm install`.
3. Copie `.env.example` para `.env` (sem Supabase, o projeto usa modo demonstração).
4. Execute `npm run dev` e abra o endereço indicado pelo Vite.

## Acesso de demonstração
- E-mail: `raimundo@ifoome.com`
- Senha: `123456`
- Cardápio público: `/r/marmitaria-do-raimundo`

No modo demonstração, os dados ficam salvos no `localStorage` do navegador. É ideal para apresentar e testar o fluxo, mas não sincroniza entre dispositivos nem oferece autenticação real.

## Ativar Supabase
1. Crie um projeto Supabase.
2. Execute `supabase/schema.sql` no SQL Editor.
3. Crie um usuário em Authentication > Users.
4. Insira um restaurante com o `owner_id` igual ao ID do usuário e slug `marmitaria-do-raimundo`.
5. Cadastre pratos em `dishes` (o projeto já traz exemplos apenas no modo demonstração).
6. Configure `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` em `.env`.
7. Em Database > Replication/Realtime, habilite Realtime para `orders`.
8. Configure as mesmas variáveis no serviço de hospedagem e faça o deploy do projeto.

**Atenção:** revise as políticas RLS e faça testes de segurança antes de usar com clientes reais. A chave `anon` pode ficar no frontend; nunca coloque a `service_role` no navegador.

## IA de descrição
O botão tenta chamar `POST /api/description`. Se o endpoint não estiver configurado ou falhar, o formulário gera uma sugestão local editável para não bloquear o cadastro. Para IA generativa real, implemente esse endpoint em uma função server-side e guarde a chave do provedor como segredo no servidor. Nunca exponha uma chave de IA no React.

## Publicação
O projeto está pronto para build estático:
- `npm run build`
- publique a pasta `dist` em Vercel, Netlify ou serviço equivalente.
- configure as variáveis de ambiente do Supabase na hospedagem.
- configure fallback de SPA para `index.html`, para que `/r/:slug` abra corretamente.

O modo demonstração não deve ser usado como ambiente de produção. Para operação real, configure Supabase e revise políticas, backups, termos de privacidade e retenção dos dados pessoais.

# Actions CI

O CI vai rodar npm ci + npm run build a cada PR, travando qualquer código que não compile. Começamos só com o build (o projeto ainda não tem ESLint configurado — lint fica como incremento depois, pra não quebrar o CI de cara).

# Registro Individual

- Carlos Eduardo dos Santos Filho
- Tech Lead
- Como adicionar um link público vercel ao meu repositório do github ?
- Meu objetivo foi esclarecer dúvidas acerca do deploy, IA utilizada Gemini 4 Hydrogen/Auto
- Não me deparei com erros da IA nesse projeto, mesmo após checar as informações e as fontes citadas por ela.
- Acredito que todos os módulos tiveram sua contribuição, os módulos são como os blocos de uma parede.
- Defniria um PO diretamente, deixaria essa escolha para o grupo que assim desejasse, caso contrário definiria uma pessoa para a função.

- # Registro Individual 
-  Alessandra Santana
-  UX/UI

- Papel e entregas
 Atuei como UX/UI Designer, realizando análise da interface, testes manuais de navegação e funcionalidades e documentação dos pontos positivos da aplicação iFoome.

 - Prompt utilizado
"Analise a interface de um aplicativo de delivery considerando usabilidade, organização visual, navegação e experiência do usuário."

 - Objetivo do prompt
Apoiar a avaliação da experiência do usuário e organizar os aspectos observados durante os testes.

# Registro Individual

- Thiago Simas
- QA / Privacy
- Pergunta:** Como testar as funcionalidades do MVP, identificar falhas e riscos de privacidade e registrar os resultados sem modificar o projeto?
- Objetivo e uso da IA:** Usei IA como apoio para estruturar os testes e documentar os resultados. Verifiquei as evidências no modo de demonstração e no código. O build passou; testei login, pedidos, cardápio, carrinho e checkout.
- Erros ou divergências:** Não identifiquei divergências nas evidências registradas. Os testes apontaram possíveis problemas no acesso público com RLS, diferença de validação entre demonstração e banco e permanência de dados pessoais no `localStorage`. A integração Supabase não foi testada por falta de configuração.
- Contribuição dos módulos:** Acredito que todos os módulos contribuem para a qualidade do produto. QA e Privacy ajudam a verificar como essas partes funcionam em conjunto e a identificar riscos antes da entrega.
- Definição de Product Owner:** Definiria o PO em conjunto com o grupo, considerando interesse e disponibilidade. Se não houver voluntário, o grupo pode indicar uma pessoa para assumir essa responsabilidade.
# Registro Individual

- Felipe Ferreira de Andrade

1. Qual foi o seu papel e o que você entregou?** Atuei como AI Builder, contribuindo com a criação e o refinamento de prompts para apoiar o desenvolvimento do iFoome e melhorar suas funcionalidades.

2. Cole um prompt que você escreveu e explique o objetivo.** Atualize o código do projeto iFoome para que a lista de pedidos no painel administrativo seja atualizada automaticamente. Quando um cliente realizar um novo pedido pela página pública do restaurante, ele deverá aparecer automaticamente na aba de pedidos do painel administrativo, sem que seja necessário recarregar a página. Implemente essa melhoria preservando as funcionalidades existentes e a organização atual do projeto.

3. Descreva um erro da IA que você encontrou e como resolveu.** Identifiquei que os novos pedidos não apareciam automaticamente no painel. Resolvi o problema criando um prompt específico para solicitar essa melhoria.

4. Qual módulo do curso mais ajudou ou fez falta neste projeto?** Módulo 4 — IA Aplicada ao Desenvolvimento e Vibe Coding foi importante para orientar a IA e obter melhorias mais específicas no projeto.

5. O que você faria diferente no Projeto Final?** Gostei do projeto desenvolvido e da experiência em equipe.



## 📊 Apresentação do Projeto

Confira os slides de apresentação do **iFoome Delivery – Squad 5**, com a visão geral da solução, sua proposta e as funcionalidades desenvolvidas durante o desafio.

🔗 [Acessar os slides de apresentação do iFoome](https://docs.google.com/presentation/d/1b_7jGkGy1A159ygpD0_gu0hfvyIvHc_riKGTyJ13eRU/edit?slide=id.p1#slide=id.p1)


## Pendências e melhorias futuras

- Implementar a política RLS de `INSERT` na tabela `restaurants`, permitindo o cadastro seguro de novos restaurantes.
- Criar o fluxo de cadastro inicial do proprietário e a associação automática ao restaurante.
- Implementar a integração com uma IA generativa real para criar descrições dos pratos.
