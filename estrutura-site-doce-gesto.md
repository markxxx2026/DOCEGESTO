# Estrutura Completa do Site — Doce Gesto

> Marca: **Doce Gesto** · Cestas, presentes, balões e bubbles
> Região: Balneário Camboriú e cidades vizinhas
> Foco: Aniversários · Namorados · Corporativo

---

## 1. Menu e Categorias

### Top Bar (acima do menu principal)

- WhatsApp (ícone + "Fale conosco")
- Telefone
- Instagram
- Localização / Região de entrega

### Menu Principal

```
HOME
OCASIÕES
├── Aniversário
│   ├── Cestas de Aniversário
│   ├── Presentes de Aniversário
│   ├── Balões de Aniversário
│   └── Kits Completos (Cesta + Balão)
├── Dia dos Namorados
│   ├── Cestas Românticas
│   ├── Presentes para Ele / Para Ela
│   ├── Balões Coração
│   └── Combos Especiais
├── Corporativo
│   ├── Cestas Executivas
│   ├── Presentes Corporativos
│   ├── Kits de Boas-Vindas
│   └── Brindes Personalizados
├── Dia das Mães / Dia dos Pais
│   └── (subcategorias semelhantes)
├── Formatura
│   └── Cestas e Balões de Formatura
└── Sem Ocasião (presentear por amor)
    ├── Para Ela
    ├── Para Ele
    └── Para Crianças
PRODUTOS
├── Cestas Personalizadas
├── Cestas Prontas
├── Balões (Mylar / Fole / Bubbles)
├── Bombons e Doces
├── Flores + Presentes
└── Acessórios (cartões, embalagens)
COMO FUNCIONA
POLÍTICA DE ENTREGA
CONTATO
```

### Menu Mobile (hamburger)

- Ícone de busca
- Ícone de WhatsApp
- Ícone de conta/login
- Ícone de carrinho

---

## 2. Estrutura da Home

### Hero (Banner Principal)

- **Headline:** "Presentes que chegam com carinho direto na porta de Balneário Camboriú"
- **Sub-headline:** "Cestas, balões e mimos personalizados para tornar cada ocasião inesquecível."
- **CTA principal:** "Escolha sua ocasião"
- **CTA secundário:** "Fale conosco no WhatsApp"
- Fundo: foto lifestyle de cesta sendo entregue em AP de BC (vista mar)

### Barra de Confiança (abaixo do hero)

- ✅ Entrega no mesmo dia em BC e região
- ✅ Personalização gratuita
- ✅ Pagamento seguro
- ✅ +X clientes felizes

### Seção: "Para Qual Ocasão?"

Cards clicáveis com imagem:
1. Aniversário → icone bolo
2. Dia dos Namorados → icone coração
3. Corporativo → icone prédio
4. Dia das Mães → icone flor
5. Formatura → icone barrete
6. Sem Ocasião → icone estrela

### Seção: "Mais Vendidos"

Grid 4 produtos com:
- Foto
- Nome
- Preço (com "ou 3x de R$")
- Badge: "Mais vendido" / "Novidade"
- CTA: "Ver detalhes"

### Seção: "Monte Sua Cesta" (Diferencial)

- Passo 1: Escolha a ocasião
- Passo 2: Selecione os itens
- Passe 3: Adicione balões personalizados
- Passo 4: Agende a entrega
- CTA: "Montar minha cesta"

### Seção: "O Que Nossos Clientes Dizem" (Depoimentos)

- Fotos reais dos clientes (com autorização)
- Nota 5 estrelas
- Cidade (ex: "Joana — Balneário Camboriú")

### Seção: "Entregamos na Sua Região"

Mapa simples com círculo de raio mostrando:
- Balneário Camboriú
- Itajaí
- Navegantes
- Porto Belo
- Tijucas
- Criciúma (se aplicável)

### Seção: "Siga no Instagram"

Feed embed ou grid de 4 fotos recentes do Instagram.

### Footer

- Logo
- Links úteis (Sobre, FAQ, Política de Privacidade, Termos)
- WhatsApp
- Instagram
- Endereço (se tiver loja física)
- Newsletter: "Receba ofertas e novidades"
- Formas de pagamento (bandeiras)
- Selo de site seguro

---

## 3. Funcionalidades Críticas de Entrega — Calendário no Checkout

### Fluxo do Checkout (Etapa por Etapa)

```
ETAPA 1: Carrinho
  ├── Resumo do pedido
  ├── Botão "Finalizar compra"
  └── Frete calculado por CEP (via API ou fixo por região)

ETAPA 2: Dados Pessoais
  ├── Nome completo
  ├── CPF/CNPJ
  ├── E-mail
  ├── Telefone (WhatsApp)
  └── CEP (preenche endereço automaticamente)

ETAPA 3: Endereço de Entrega
  ├── Rua, número, complemento
  ├── Bairro
  ├── Cidade
  ├── Estado
  ├── Ponto de referência (campo opcional)
  └── Checkbox: "Este é o mesmo endereço da cobrança"

ETAPA 4: Agendamento da Entrega  ← CRÍTICO
  ├── Calendário interativo (não permitir datas no passado)
  ├── Dias indisponíveis aparecem em cinza/clique bloqueado
  ├── Ao clicar num dia disponível:
  │   ├── Período da manhã: 08h–12h
  │   ├── Período da tarde: 12h–18h
  │   └── Período da noite: 18h–21h (com aviso de disponibilidade)
  ├── Horários limites:
  │   ├── Pedido até 10h → entrega no mesmo dia (se disponível)
  │   ├── Pedido após 10h → entrega a partir do próximo dia
  │   └── Exceção: Domingos e feriados — somente mediante consulta
  ├── Campo de observação:
  │   "Tem alguma restrição de horário? Informe aqui."
  └── Indicador visual: ✅ Disponível | ⚠️ Poucas vagas | ❌ Lotado

ETAPA 5: Pagamento
  ├── PIX (desconto de 5%)
  ├── Cartão de crédito (parcelamento)
  ├── Cartão de débito
  └── Boleto (com prazo de liberação)

ETAPA 6: Confirmação
  ├── Resumo completo do pedido
  ├── Data e período escolhido
  ├── Botão: "Confirmar e pagar"
  └── Mensagem: "Você receberá a confirmação via WhatsApp"
```

### Especificações Técnicas do Calendário

**O que precisa ter:**

1. **Calendário visual tipo Date Picker** (similar ao Google Calendar)
   - Mês atual + próximo mês visível
   - Dias passados: cinza, não clicáveis
   - Dias disponíveis: branco/verde, clicáveis
   - Dias com poucas vagas: amarelo
   - Dias lotados: vermelho, não clicáveis

2. **Períodos de entrega** (3 slots por dia):
   - Manhã (08h–12h)
   - Tarde (12h–18h)
   - Noite (18h–21h) — opcional, com aviso

3. **Lógica de disponibilidade:**
   - Máximo X pedidos por período (ex: 8 por manhã, 10 por tarde)
   - Quando atingir o limite, período fica indisponível
   - Dados podem vir do backend ou de uma planilha simples no admin

4. **Horário de corte:**
   - Pedido feito até às 10h → pode agendar para o mesmo dia
   - Pedido após 10h → primeiro dia disponível é o próximo
   - Permitir exceção: campo "Precisa de entrega urgente? Fale no WhatsApp"

5. **Zonas de entrega com preço diferenciado:**
   - Zona 1 (Balneário Camboriú centro): taxa R$ 0 ou baixa
   - Zona 2 (Bairros distantes / Itajaí, Navegantes): taxa média
   - Zona 3 (Cidades mais longe): taxa maior
   - Cálculo automático por CEP

### Implementação Sugerida

**Se for site em WordPress/WooCommerce:**
- Plugin: **Delivery & Pickup Date Time for WooCommerce** ou **WooCommerce Delivery Slots**
- Customizar para 3 períodos ao invés de horários exatos

**Se for site customizado (Next.js, Shopify, etc.):**
- Componente React de Date Picker (ex: `react-datepicker`)
- Backend: endpoint que retorna capacidade por data/período
- Banco: tabela `delivery_slots` com data, período, capacidade, ocupados

**Estrutura de dados (sugestão):**

```json
{
  "date": "2026-07-25",
  "slots": [
    { "period": "manha", "capacity": 8, "booked": 5 },
    { "period": "tarde", "capacity": 10, "booked": 10 },
    { "period": "noite", "capacity": 5, "booked": 2 }
  ],
  "available": true,
  "holiday": false,
  "note": ""
}
```

---

## 4. Estratégia de Up-selling — Balões Personalizados como Adicionais

### Onde Oferecer os Adicionais

**1. Página do Produto (Cesta)**

```
┌─────────────────────────────────────────────────┐
│  CESTA ANIVERSÁRIO "FELIZ DIA"                   │
│  R$ 189,90                                       │
│                                                  │
│  ► Itens incluídos:                              │
│    • Cesta de vime (30cm)                        │
│    • Bombons belga (200g)                        │
│    • Cartão personalizado                        │
│    • Fitas decorativas                           │
│                                                  │
│  ──────────────────────────────────────────────  │
│  ✨ COMPLETE SEU PRESENTE                        │
│                                                  │
│  ☐ Balão Mylar "Feliz Aniversário"    +R$ 29,90│
│  ☐ 3 Balões de hélio coloridos        +R$ 39,90│
│  ☐ Balão Personalizado (foto/texto)   +R$ 49,90│
│  ☐ Bombons extras (caixa 100g)        +R$ 19,90│
│  ☐ Cartão de mensagem premium         +R$  9,90│
│                                                  │
│  ──────────────────────────────────────────────  │
│  [ ADICIONAR AO CARRINHO ]                      │
└─────────────────────────────────────────────────┘
```

**2. Carrinho (Antes de Finalizar)**

```
┌─────────────────────────────────────────────────┐
│  🛒 SEU CARRINHO                                │
│                                                  │
│  Cesta "Feliz Dia"              R$ 189,90       │
│                                                  │
│  ──────────────────────────────────────────────  │
│  🎈 ADICIONE BALÕES AO SEU PEDIDO!              │
│  Aumente a surpresa com balões personalizados    │
│                                                  │
│  [ Balão Mylar "Parabéns" +R$29,90 ]            │
│  [ 3 Balões Hélios    +R$39,90 ]               │
│  [ Balão Foto/Texto   +R$49,90 ]               │
│                                                  │
│  💡 78% dos nossos clientes adicionam balões!   │
│                                                  │
│  ──────────────────────────────────────────────  │
│  Subtotal:                     R$ 189,90        │
│  Frete (BC Centro):            R$  15,00        │
│  ──────────────────────────────────────────────  │
│  TOTAL:                        R$ 204,90        │
│                                                  │
│  [ CONTINUAR COMPRANDO ]  [ FINALIZAR ]         │
└─────────────────────────────────────────────────┘
```

**3. Popup de Saída (Exit Intent)**

Quando o cliente vai sair sem comprar:

```
┌─────────────────────────────────────────────────┐
│  ⏳ ESPERE! Ainda dá pra deixar tudo perfeito   │
│                                                  │
│  Adicione um balão personalizado à sua cesta     │
│  por apenas R$ 29,90 e surpreenda ainda mais!   │
│                                                  │
│  [ QUERO ADICIONAR BALÃO ]  [ OBRIGADO, NÃO ]  │
└─────────────────────────────────────────────────┘
```

**4. Página de Confirmação (Pós-Compra)**

```
┌─────────────────────────────────────────────────┐
│  ✅ Pedido confirmado!                           │
│                                                  │
│  Seu pedido #1234 foi realizado com sucesso.     │
│                                                  │
│  🎁 Última chance de surpreender:               │
│  Adicione um balão de hélio ao seu pedido        │
│  por R$ 39,90 (envie no WhatsApp em até 2h)     │
│                                                  │
│  [ ADICIONAR VIA WHATSAPP ]                     │
└─────────────────────────────────────────────────┘
```

### Regras de Up-selling

| Regra | Detalhe |
|-------|---------|
| **Timing** | Oferecer o adicional DEPOIS que o cliente já viu o valor da cesta (não antes) |
| **Preço visível** | Sempre mostrar o valor do adicional com clareza |
| **Prova social** | "78% dos clientes adicionam balões" ou "Mais de 500 balões vendidos este mês" |
| **Urgência** | "Últimas unidades" ou "Oferta válida apenas hoje" |
| **Desconto progressivo** | "Leve 2 balões e ganhe 10% off" |
| **Bundle** | Criar pacotes: "Cesta + Balão = R$ 219,90 (economize R$ 10)" |

### Produtos de Up-sell por Ocasião

| Ocasião | Up-sell Principal | Preço Sugerido |
|---------|-------------------|----------------|
| Aniversário | Balão Mylar "Feliz Aniversário" | R$ 29,90 |
| Aniversário | Kit 3 balões de hélio | R$ 39,90 |
| Namorados | Balão coração mylar | R$ 34,90 |
| Namorados | Buquê de balões corações | R$ 59,90 |
| Corporativo | Balão personalizado com logo | R$ 49,90 |
| Infantil | Balão bubble (LED) | R$ 44,90 |
| Qualquer | Cartão premium | R$ 9,90 |
| Qualquer | Embalagem especial | R$ 14,90 |

---

## 5. Copywriting da Home

### Hero Section

**Headline Principal (H1):**
> "Presentes com carinho que chegam até Balneário Camboriú"

**Sub-headline:**
> "Cestas personalizadas, balões e mimos para aniversários, namorados e corporativo. Entrega agendada no mesmo dia."

**CTA Principal:**
> "Monte sua cesta"

**CTA Secundário:**
> "Fale com a gente no WhatsApp"

**Variações para testes A/B:**

- Variação A: "A felicidade que cabe em uma cesta — e chega na sua porta em BC"
- Variação B: "Doce Gesto — presentes que fazem qualquer dia ficar especial"
- Variação C: "Surpreenda quem você ama com uma cesta feita sob medida"

---

### Barra de Confiança

```
🚀 Entrega agendada no mesmo dia em BC e região
🎨 Personalização 100% gratuita
💳 Pague em até 3x sem juros
⭐ +2.000 clientes felizes
```

---

### Seção: "Para Qual Ocasião?"

**Título (H2):** "Escolha a ocasião e surpreenda"

**Subtítulo:** "Cada momento merece uma cesta especial. Selecione abaixo e encontre o presentinho perfeito."

---

### Seção: "Mais Vendidos"

**Título (H2):** "Os presentes favoritos de Balneário"

**Subtítulo:** "As cestas e combos mais pedidos pelos moradores de BC e região. Não erre na escolha!"

---

### Seção: "Monte Sua Cesta"

**Título (H2):** "Monte sua cesta do jeito que a pessoa merece"

**Subtítulo:** "Escolha cada item, personalize tudo e agende a entrega. Simples assim."

**Passo 1:** "Escolha a ocasião"
**Passo 2:** "Selecione os itens que ela ama"
**Passo 3:** "Adicione balões e mimos extras"
**Passo 4:** "Agende a entrega e relaxe"

**CTA:** "Começar agora"

---

### Seção: "Por Que a Doce Gesto?"

**Título (H2):** "Por que a BC já nos ama?"

1. **Feito com amor, entregue com carinho**
   Cada cesta é montada à mão com atenção a cada detalhe.

2. **Entrega agendada — no horário que você escolher**
   Sem surpresas: você escolhe o dia e o período. Nós cuidamos do resto.

3. **Personalização que não sai do bolso**
   Troque itens, adicione nomes, escolha cores — tudo sem custo extra.

4. **Bônus: entregamos na porta e tiramos foto da surpresa**
   Sua cesta chega, e você recebe a foto do momento da entrega.

---

### Seção: Depoimentos

**Título (H2):** "O que dizem sobre a gente"

**Depoimentos modelo:**

> "Pedi uma cesta pro aniversário da minha mãe e ela AMOU. Chegou certinho no horário que agendei!"
> — **Carla S.** · Balneário Camboriú ⭐⭐⭐⭐⭐

> "Fiz um pedido corporativo de 20 cestas e a Doce Gesto entregou tudo impecável. Recomendo demais!"
> — **Ricardo M.** · Itajaí ⭐⭐⭐⭐⭐

> "O balão personalizado com a foto do meu namorado foi o hit do dia. Todo mundo perguntou onde comprei!"
> — **Ana P.** · Navegantes ⭐⭐⭐⭐⭐

---

### Seção: "Entregamos na Sua Região"

**Título (H2):** "Presenteamos BC e toda a região"

**Subtítulo:** "Balneário Camboriú, Itajaí, Navegantes, Porto Belo, Tijucas e cidades próximas. Se o CEP é da região, a gente leva!"

**CTA:** "Verifique se entregamos no seu endereço"

---

### FAQ Rápido (abaixo ou no menu)

**P: Vocês entregam no mesmo dia?**
R: Sim! Pedidos feitos até as 10h podem ser entregues no mesmo dia (consulte disponibilidade).

**P: Como funciona o agendamento?**
R: No checkout, você escolhe a data e o período (manhã, tarde ou noite). Entregamos no horário combinado.

**P: Posso personalizar a cesta?**
R: Pode sim! Escolha os itens, adicione nomes, troque cores — tudo pelo site ou no WhatsApp.

**P: Vocês fazem entrega de balões de hélio?**
R: Sim! Balões de hélio são entregues junto com a cesta ou separadamente. Consulte disponibilidade.

**P: Qual a forma de pagamento?**
R: PIX (5% de desconto), cartão de crédito (até 3x), débito e boleto.

**P: Atendem eventos corporativos?**
R: Sim! Fazemos pedidos grandes com personalização de marca. Fale conosco no WhatsApp para orçamento.

---

## 6. Resumo Executivo

| Item | Status |
|------|--------|
| Menu e Categorias | ✅ Estrutura completa com ocasiões e produtos |
| Calendário de Entrega | ✅ Fluxo do checkout com 3 períodos e lógica de disponibilidade |
| Up-selling | ✅ 4 pontos de contato + regras e produtos sugeridos |
| Copywriting | ✅ Home completa com headlines, CTAs, depoimentos e FAQ |

---

*Documento gerado para a marca Doce Gesto — Balneário Camboriú e região.*
