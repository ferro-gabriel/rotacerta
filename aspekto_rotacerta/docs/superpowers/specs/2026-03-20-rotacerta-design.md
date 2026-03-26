# RotaCerta — Design Spec
**Data:** 2026-03-20
**Status:** Aprovado
**Autor:** Gabriel Ferro + Claude

---

## 1. Visão do Produto

RotaCerta é um app de planejamento de roteiro de viagem com assistência de IA, integração com Google Maps e controle completo da viagem (voos, gastos, documentos). Monetizado por anúncios de estabelecimentos parceiros (restaurantes, hotéis, passeios) que pagam para aparecer em destaque nos resultados de busca.

**Tagline:** Planeje, viaje, lembre.

---

## 2. Decisões de Produto

| Decisão | Escolha |
|---|---|
| Plataforma | Web (Next.js) + Mobile (React Native/Expo) |
| Quem constrói | Gabriel Ferro + Claude |
| Autenticação | Google OAuth + e-mail/senha |
| Escopo v1 | Todas as 9 telas (funcional como esqueleto) |
| Painel de anunciantes | v2 |
| Landing page para anunciantes | v2 |

---

## 3. Stack Técnica

### Estrutura do Repositório (Monorepo)

```
rotacerta/
├── apps/
│   ├── web/          # Next.js 14 (App Router)
│   └── mobile/       # React Native + Expo
├── packages/
│   └── core/         # Tipos TypeScript, hooks, lógica compartilhada
├── supabase/
│   ├── migrations/   # Migrações do banco PostgreSQL
│   └── functions/    # Edge Functions (IA, voos, notificações)
└── package.json      # Turborepo
```

### Tecnologias

| Camada | Tecnologia |
|---|---|
| Web frontend | Next.js 14 (App Router), Tailwind CSS |
| Mobile | React Native + Expo SDK, Expo Router, NativeWind |
| Lógica compartilhada | packages/core (TypeScript) |
| Backend/BaaS | Supabase (PostgreSQL, Auth, Storage, Realtime, Edge Functions) |
| Deploy web | Vercel |
| Deploy mobile | Expo EAS (iOS + Android) |
| Gerenciador de monorepo | Turborepo + pnpm |
| Geração de PDF | @react-pdf/renderer (server-side via Next.js Route Handler) |

### APIs Externas

| API | Uso | Plano inicial |
|---|---|---|
| Google Maps JS API | Mapa interativo, pins, rotas visuais | Free ($200 crédito/mês) |
| Google Places API | Busca de lugares, fotos, avaliações | Free ($200 crédito/mês) |
| Google Directions API | Cálculo de rota e tempo entre paradas | Free ($200 crédito/mês) |
| OpenAI GPT-4o | Geração de roteiro e chat de ajustes | Pay-per-use (~R$0,10/roteiro) |
| AeroDataBox | Status de voos em tempo real | Free (2.000 calls/mês) |

---

## 4. Modelo de Dados (PostgreSQL / Supabase)

> **Nota de RLS:** todas as tabelas têm Row Level Security ativado. FKs diretas para `trips` ou `users` garantem que as policies sejam simples e performáticas — sem subqueries aninhadas.

### Tabelas Principais

#### `users`
| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | Supabase Auth UID |
| email | text | E-mail do usuário |
| name | text | Nome de exibição |
| avatar_url | text | URL da foto (Google OAuth) |
| is_premium | boolean | Assinatura premium ativa |
| ai_generations_count | integer | Gerações de IA usadas no mês atual |
| ai_generations_reset_at | timestamptz | Data do próximo reset da contagem |
| created_at | timestamptz | Data de criação |

#### `trips`
| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| user_id | uuid (FK → users) | Dono da viagem |
| title | text | Nome da viagem |
| start_date | date | Data de início |
| end_date | date | Data de término |
| transport_prefs | text[] | Modais preferidos (metro, bus, walk, uber, bike) |
| budget_total | numeric | Orçamento total |
| currency | text | Moeda base da viagem (BRL, EUR, USD…) |
| created_at | timestamptz | |

#### `trip_shares`
| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| token | text (unique) | Token único do link compartilhável |
| permission | text | `view` ou `edit` |
| expires_at | timestamptz | Expiração (null = sem expiração) |
| created_at | timestamptz | |

> `trips` não tem `share_token` — compartilhamento é inteiramente gerenciado por `trip_shares`, permitindo múltiplos links por viagem com permissões e expirações diferentes.

#### `trip_days`
| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | Redundante mas necessário para RLS e queries diretas |
| date | date | Data do dia |
| label | text | Rótulo opcional (ex: "Montmartre") |
| color | text | Cor hex para pins do mapa |
| sort_order | integer | Ordem dos dias |

#### `stops`
| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | FK direta para queries de visão geral e RLS simples |
| day_id | uuid (FK → trip_days) | Para agrupar por dia |
| place_id | text | Google Place ID |
| name | text | Nome do local |
| lat | numeric | Latitude |
| lng | numeric | Longitude |
| arrival_time | time | Hora de chegada |
| duration_min | integer | Tempo de permanência em minutos |
| category | text | CHECK IN ('attraction','restaurant','hotel','airport','transport','other') |
| notes | text | Notas do usuário |
| sort_order | integer | Ordem dentro do dia |

#### `segments`
Transporte entre duas paradas consecutivas.

| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | FK direta para RLS simples |
| day_id | uuid (FK → trip_days) | Para queries por dia |
| from_stop_id | uuid (FK → stops) | Parada de origem |
| to_stop_id | uuid (FK → stops) | Parada de destino |
| mode | text | metro, bus, walk, uber, rer, bike |
| duration_min | integer | Tempo de deslocamento |
| distance_km | numeric | Distância |
| cost | numeric | Custo estimado na moeda da viagem |
| line_ref | text | Referência da linha (ex: "Linha 1", "RER B") |

#### `flights`
| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| flight_number | text | Ex: LA8084 |
| airline | text | Nome da companhia |
| origin_iata | text | Aeroporto de origem |
| destination_iata | text | Aeroporto de destino |
| departure_time | timestamptz | Partida programada |
| arrival_time | timestamptz | Chegada programada |
| status | text | scheduled, delayed, landed, cancelled |
| delay_min | integer | Atraso em minutos |
| gate | text | Portão de embarque |
| terminal | text | Terminal |
| departure_stop_id | uuid (FK → stops, nullable) | Parada do aeroporto de saída no roteiro |
| arrival_stop_id | uuid (FK → stops, nullable) | Parada do aeroporto de chegada no roteiro |

> `departure_stop_id` e `arrival_stop_id` permitem que a Edge Function de monitoramento saiba qual parada do roteiro ajustar quando o voo atrasa.

#### `expenses`
| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| stop_id | uuid (FK → stops, nullable) | Vinculado a uma parada |
| category | text | transport, food, attraction, shopping, accommodation, other |
| description | text | Descrição do gasto |
| amount | numeric | Valor na moeda do gasto |
| currency | text | Moeda do gasto (pode diferir da moeda da viagem) |
| exchange_rate | numeric | Taxa de câmbio usada (1.0 se mesma moeda) |
| amount_converted | numeric | Valor convertido para a moeda base da viagem |
| date | date | Data do gasto |
| type | text | `expense` ou `income` |

> Dashboard de gastos usa sempre `amount_converted` para somar valores multi-moeda corretamente.

#### `documents`
| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| stop_id | uuid (FK → stops, nullable) | Vinculado a parada |
| flight_id | uuid (FK → flights, nullable) | Vinculado a voo |
| type | text | ticket, boarding_pass, reservation, other |
| name | text | Nome do documento |
| storage_path | text | Path no Supabase Storage |
| valid_date | date | Data de validade/uso |
| amount | numeric | Valor pago (opcional) |

#### `advertisers`
| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| place_id | text (unique) | Google Place ID do estabelecimento |
| name | text | Nome do negócio |
| category | text | restaurant, hotel, attraction, tour |
| budget_tier | text | bronze, silver, gold |
| active | boolean | Anúncio ativo |
| contact_email | text | E-mail do anunciante |
| created_at | timestamptz | |

#### `ad_events`
Registra impressões e cliques para relatórios futuros (painel v2).

| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid (PK) | |
| advertiser_id | uuid (FK → advertisers) | |
| trip_id | uuid (FK → trips, nullable) | Viagem em que o evento ocorreu |
| event_type | text | `impression` ou `click` |
| created_at | timestamptz | |

---

## 5. Arquitetura de Features

### 5.1 Autenticação
- Supabase Auth com providers: Google OAuth e e-mail/senha
- Row Level Security (RLS) em todas as tabelas — usuário só acessa os próprios dados
- Sessão compartilhada entre web (cookie) e mobile (Expo SecureStore)

### 5.2 Roteiro
- **Criação manual:** usuário cria dias, adiciona paradas via busca Google Places, reordena via drag-and-drop
- **Visão por dia:** abas coloridas, lista de paradas com horários editáveis inline, segmentos de transporte entre paradas
- **Visão geral:** todos os pins no mapa com cores por dia usando `stops.trip_id` — sem JOIN extra
- **Seletor de modal:** usuário ativa/desativa metrô, ônibus, a pé, Uber, bike — Directions API recalcula segmentos automaticamente
- **Suporte multi-cidade:** uma trip pode ter dias em cidades/países diferentes

### 5.3 Assistente de IA
- **Geração inicial:** usuário informa destino(s), datas, nº de pessoas, interesses, modais aceitos, orçamento — GPT-4o retorna JSON com `days → stops → segments` completos
- **Chat de ajustes:** roteiro atual é enviado como contexto — IA devolve apenas o patch (stop alterada, segmento novo)
- **Limite free:** 3 gerações completas por mês; rastreado via `users.ai_generations_count` + `users.ai_generations_reset_at`; premium = ilimitado
- **Custo:** ~R$0,05–0,15 por geração completa (GPT-4o com structured outputs)

### 5.4 Voos
- **Importar:** usuário digita número do voo → AeroDataBox retorna dados completos → salva em `flights` com `departure_stop_id` / `arrival_stop_id` vinculados às paradas de aeroporto do roteiro
- **Monitoramento:** Edge Function roda a cada 5 min apenas para voos com `departure_time` nas próximas **4 horas** (não 24h) — limita consumo dentro da cota gratuita (2.000 calls/mês)
- **Throttling adicional:** se houver mais de 10 voos ativos simultaneamente, monitorar em batches de 10 por rodada
- **Alerta:** Supabase Realtime detecta mudança em `flights.status` ou `flights.delay_min` → push notification mobile + ajuste automático em `stops.arrival_time` via `arrival_stop_id`
- **Busca (para quem não comprou):** link direto para Google Flights com origem/destino/datas preenchidos (v1); integração Amadeus em v2

### 5.5 Controle de Gastos
- Orçamento por categoria: transport, food, attraction, shopping, accommodation
- Dashboard usa `expenses.amount_converted` para somar corretamente gastos em múltiplas moedas
- Usuário informa `amount`, `currency` e `exchange_rate` no momento do lançamento; app calcula `amount_converted = amount × exchange_rate`
- Dashboard: donut chart, barra de progresso por categoria, média diária, saldo restante

### 5.6 Documentos
- Upload de PDFs e imagens → Supabase Storage (path em `documents.storage_path`)
- Documento vinculado a `stop_id` ou `flight_id`
- Mobile: câmera nativa para fotografar documento físico
- Visualização inline no app

### 5.7 Calendário
- Visualização mensal das datas da viagem
- Cada dia aparece com a cor de `trip_days.color` e label
- Clique no dia abre o roteiro daquele dia

### 5.8 Exportar e Compartilhar
- **PDF:** gerado server-side via Next.js Route Handler com `@react-pdf/renderer`; inclui mapa estático (Google Static Maps API), lista de paradas, horários e resumo de gastos
- **Link compartilhável:** cria registro em `trip_shares` com token único; receptor acessa `/share/[token]` em modo somente leitura
- **QR Code:** gerado client-side a partir da URL do link compartilhável
- **Google Calendar:** exporta paradas como eventos `.ics`

### 5.9 Sistema de Anúncios (v1)
- Anunciantes cadastrados manualmente na tabela `advertisers` via Supabase Studio
- Na busca de lugares: Places API retorna resultados → app consulta `advertisers` por `place_id` → matches sobem para o topo com badge "⭐ Parceiro"
- Tiers: bronze (aparecer nos resultados), silver (+foto destaque), gold (+primeiro resultado garantido)
- Impressões e cliques registrados em `ad_events` desde v1 para alimentar painel em v2

---

## 6. Fluxo de Navegação

### Web
```
/ (landing)
/auth → login / cadastro
/dashboard → lista de viagens do usuário
/trips/[id]/roteiro
/trips/[id]/ia
/trips/[id]/voos
/trips/[id]/gastos
/trips/[id]/documentos
/trips/[id]/calendario
/trips/[id]/exportar
/share/[token] → roteiro compartilhado (público, somente leitura)
```

### Mobile (Expo Router)
```
(auth)/login
(auth)/cadastro
(tabs)/dashboard
(tabs)/viagem/[id]/roteiro
(tabs)/viagem/[id]/ia
(tabs)/viagem/[id]/voos
(tabs)/viagem/[id]/gastos
(tabs)/viagem/[id]/docs
(tabs)/viagem/[id]/calendario
(tabs)/viagem/[id]/exportar
```

---

## 7. Monetização

### v1
| Fonte | Modelo | Faixa de preço |
|---|---|---|
| Anúncios Bronze | Aparecer nos resultados de busca | R$ 300–500/mês |
| Anúncios Silver | + foto em destaque | R$ 600–900/mês |
| Anúncios Gold | Primeiro resultado garantido | R$ 1.000–1.500/mês |
| Premium (usuário) | Sem anúncios, IA ilimitada, PDF premium | R$ 19–29/mês |

### v2 (futuro)
- Painel de auto-serviço para anunciantes (usa dados de `ad_events` já coletados desde v1)
- Landing page de captação de anunciantes
- Afiliados: Booking.com, GetYourGuide
- Amadeus API para busca de voos

---

## 8. Custos Estimados

| Fase | Custo mensal |
|---|---|
| Desenvolvimento | R$ 0 extra (Claude + plano já existente) |
| Lançamento (único) | ~R$ 730 (Apple $99/ano + Google Play $25 + domínio) |
| Operação 0–500 usuários | R$ 10–50/mês (dentro das cotas free) |
| Operação 500–5.000 usuários | R$ 500–800/mês |

**Break-even:** 1–3 meses com 5 anunciantes Bronze (R$ 300/mês cada = R$ 1.500).

---

## 9. Roadmap

### v1 — MVP (construção atual)
- Monorepo configurado (Next.js + Expo + Supabase)
- Auth (Google + e-mail)
- CRUD completo de viagens e roteiros
- Google Maps + Places + Directions
- Assistente de IA (geração + chat) com limite mensal
- Voos (importar + status real-time com throttling)
- Gastos (multi-moeda + dashboard)
- Documentos (upload + visualização)
- Calendário
- Exportar (PDF via @react-pdf/renderer + link + QR Code)
- Sistema de anúncios simples com registro de `ad_events`

### v2
- Painel admin para anunciantes (com histórico de `ad_events`)
- Landing page de captação de anunciantes
- Busca de voos com Amadeus
- Afiliados (Booking, GetYourGuide)
- Modo offline (mobile)
- Notificações de "próxima parada" por GPS
- Viagens colaborativas (edição compartilhada via `trip_shares` com permission=edit)
- Internacionalização (EN/ES)
