# iFoome — Delivery (MVP Web)

Plataforma web responsiva para digitalização de cardápios, recebimento de pedidos e gestão operacional de pequenos restaurantes, reduzindo a dependência de conversas dispersas pelo WhatsApp. Desenvolvido no **Desafio 4 (Grupo 5)** com foco na rotina da **Marmitaria do Seu Raimundo** (~60 marmitas/dia).

---

## 🎯 Problema e Persona

Pequenos restaurantes que operam via WhatsApp enfrentam dificuldades para centralizar o cardápio, controlar pedidos sem retrabalho e acompanhar o fechamento diário. A persona principal é **Seu Raimundo**, proprietário de uma marmitaria que vende cerca de 60 marmitas por dia e precisa organizar cardápio, pedidos e acompanhamento de forma simples, rápida e acessível, inclusive pelo celular.

---

## ✅ Escopo do MVP (Must-Have)

* **Cardápio digital editável:** cadastro, edição, exclusão e controle de disponibilidade diária de pratos, preços e link de compartilhamento manual.
* **Fluxo de pedido do cliente:** cardápio público sem login, seleção de itens e quantidades, carrinho com cálculo de total, dados de entrega, pagamento na entrega e tela de confirmação.
* **Painel administrativo:** listagem, filtros por status e avanço de pedidos (`recebido` → `em preparo` → `saiu para entrega`).
* **Resumo diário:** consulta por data selecionada com quantidade de pedidos e total vendido no período.
* **Geração assistida de descrição (IA):** ação para gerar descrições de pratos a partir do nome e ingredientes informados (chama `POST /api/description`, com fallback local editável quando o endpoint server-side não está configurado).

### Fora do Escopo Atual
* Aplicativo mobile nativo.
* Integração automática com WhatsApp.
* Pagamentos online por cartão ou Pix.
* Rastreamento de entregadores em tempo real.
* Programa de fidelidade.

---

## 🛠️ Stack e Arquitetura

* **Frontend:** React 18, Vite 6, JavaScript, CSS e Lucide React.
* **Dados e Persistência:** integração opcional via Supabase JS; sem credenciais configuradas, opera em **modo demonstração** usando `localStorage` do navegador (sem sincronização entre dispositivos nem autenticação real).
* **Qualidade e CI:** Vitest, Testing Library, ESLint, build de produção e pipeline de CI na branch `Developer` executando lint, testes automatizados e build em pull requests para `Developer` e `main`.

---

## 👥 Squad — Desafio 4 (Grupo 5)

* **Product Owner:** Marcos Rodrigues
* **UX/UI Designer:** Alessandra Santana
* **AI Builder:** Felipe Ferreira
* **Tech Lead:** Carlos Eduardo Sant...
* **QA e Privacidade:** Thiago Simas

---

## ⚠️ Pontos de Atenção e Próximos Passos (Visão de Produto)

* **Bug #104 (Divergência de dados no pedido):** foi registrada divergência entre o pedido confirmado pelo cliente (3 Feijoadas por R$ 74,70 + 1 Parmegiana por R$ 26,90 = R$ 101,60) e o painel administrativo (2 Feijoadas por R$ 49,80, sem Parmegiana). Exige investigação imediata na transmissão, armazenamento e exibição dos itens e totais.
* **Detalhes completos no painel:** o painel exibe cartões resumidos; priorizar um botão **"Ver detalhes"** com todos os produtos e quantidades, valores individuais e total, dados do cliente, endereço de entrega, forma de pagamento e observações.
* **Evolução técnica e privacidade:** configurar e validar Supabase + política RLS (incluindo leitura pública do restaurante), revisar dados pessoais no `localStorage`, alinhar validações do checkout, definir retenção/limpeza de dados e implementar o endpoint real de IA.
