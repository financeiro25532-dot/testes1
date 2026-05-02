# AUDITORIA COMPLETA DO FRONTEND - Mercado Cotação MVP

**Data da Auditoria:** 7 de Março de 2026  
**Versão do Documento:** 1.0  
**Status:** Auditoria Finalizada - Pronto para Replicação

---

## ÍNDICE

1. [Estrutura de Diretórios Detalhada](#seção-1-estrutura-de-diretórios-detalhada)
2. [Padrões Identificados](#seção-2-padrões-identificados)
3. [Mapeamento de Cada Página](#seção-3-mapeamento-de-cada-página)
4. [Mapeamento de Componentes Reutilizáveis](#seção-4-mapeamento-de-componentes-reutilizáveis)
5. [Hooks Customizados](#seção-5-hooks-customizados)
6. [Padrão de Estilo](#seção-6-padrão-de-estilo)
7. [Padrão de API Calls](#seção-7-padrão-de-api-calls)
8. [Padrão de Estado e Context](#seção-8-padrão-de-estado-e-context)
9. [Padrão de Error Handling](#seção-9-padrão-de-error-handling)
10. [Padrão de Loading/Skeleton States](#seção-10-padrão-de-loadingskeleton-states)
11. [Endpoints do Backend Chamados](#seção-11-endpoints-do-backend-chamados)

---

## SEÇÃO 1: Estrutura de Diretórios Detalhada

### 1.1 Árvore de Diretórios Completa

```
frontend/src/
├── App.tsx                 (Componente principal + Layout)
├── main.tsx               (Entry point da aplicação)
├── index.css              (Estilos globais com Tailwind)
│
├── pages/                 (5 páginas principais)
│   ├── Dashboard.tsx      (Painel de controle com estatísticas)
│   ├── Cotacoes.tsx       (Gerenciamento de RFQs)
│   ├── RankingIA.tsx      (Comparação de fornecedores)
│   ├── Acompanhamento.tsx (Rastreamento de responses)
│   └── Perfil.tsx         (Perfil do usuário)
│
├── hooks/                 (Hooks customizados)
│   └── useRFQ.ts          (Hook para gerenciar estado de RFQs)
│
├── services/              (Serviços de API)
│   └── rfqService.ts      (Serviço centralizado de RFQs)
│
└── router/                (Configuração de roteamento)
    └── router.tsx         (Definição de rotas)
```

### 1.2 Estrutura de Dependências

**Dependências Principais (package.json do frontend):**
- `react` - Biblioteca React
- `react-dom` - DOM rendering do React
- `react-router-dom` - Roteamento de páginas
- `axios` - Cliente HTTP para API calls
- `tailwindcss` - Framework CSS utilitário
- `typescript` - Type safety

### 1.3 Arquivos de Configuração

**Não encontrados arquivos de configuração adicionais:**
- Não há `tailwind.config.ts/js`
- Não há `vite.config.ts`
- Nenhum arquivo de context API
- Nenhum arquivo de tipos TypeScript separado

**⚠️ Observação:** A aplicação necessita de `tailwind.config.js`, `postcss.config.js`, e `vite.config.ts` para funcionar corretamente.

---

## SEÇÃO 2: Padrões Identificados

### 2.1 Padrão de Componentes

#### Tipo 1: Componente de Página (Page Component)
**Estrutura Básica:**
```typescript
// pages/PaginaExemplo.tsx
import { useState, useEffect } from 'react';
import { useRFQ } from '../hooks/useRFQ';
import { rfqService } from '../services/rfqService';

export default function PaginaExemplo() {
  const { quotes, loading, error } = useRFQ();
  const [localState, setLocalState] = useState<Type>(initialValue);
  
  // Fetch adicional se necessário
  useEffect(() => {
    // operação assíncrona
  }, []);
  
  // Tratamento de estados
  if (loading) return <LoadingState />;
  if (error) return <ErrorState />;
  
  return <div>{/* conteúdo */}</div>;
}
```

**Características Principais:**
- Componentes funcionais com hooks
- Gerenciam seu próprio estado local com `useState`
- Usam hook customizado `useRFQ` para dados globais
- Tratam 3 estados: loading, error, success
- Chamam serviços para dados adicionais

#### Tipo 2: Componente Layout (App.tsx)
**Estrutura:**
- Componente `Layout` que envolve todo conteúdo
- Sidebar responsivo com navegação
- Menu mobile que collapsa em mobile
- Seção de user com logout

---

### 2.2 Padrão de Estilo

#### Tailwind CSS Classes
**Padrão Base Utilizado:**
- `bg-gray-50`, `bg-gray-100`, `bg-gray-900` - cores de background
- `text-gray-600`, `text-gray-900`, `text-white` - cores de texto
- `p-6`, `px-4`, `py-2` - padding
- `rounded-lg`, `rounded-full` - border-radius
- `shadow`, `shadow-lg` - sombras
- `hover:bg-*`, `hover:shadow-lg` - hover states
- `transition` - transições suaves

**Cores Utilizadas:**
```
Primária: Blue-600 (botões, links, primary actions)
Secundária: Purple-600 (status respondido)
Sucesso: Green-600 (status finalizado, checkmarks)
Aviso: Yellow-600 (status em montagem)
Info: Blue-600 (status enviado)
Erro: Red-600 (error states, logout)
```

**Layouts Responsivos:**
```
Mobile-First Approach
md: (768px) - Desktop
lg: (1024px) - Large screens

Exemplo:
grid-cols-1 md:grid-cols-2 lg:grid-cols-5
width-full md:w-64
```

#### CSS Customizado (index.css)
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

* { margin: 0; padding: 0; box-sizing: border-box; }

@layer utilities {
  .scrollbar-hide { /* Remove scrollbars visualmente */ }
}
```

---

### 2.3 Padrão de Fetch/API

**Padrão Geral:**
```typescript
// 1. Hook customizado busca dados
const { quotes, loading, error } = useRFQ();

// 2. Hook chama service
const data = await rfqService.listRFQs();

// 3. Service usa axios com interceptor de auth
const response = await apiClient.get('/rfq');

// 4. Response é normalizado
const normalized = normalizeResponse(response);
```

---

### 2.4 Padrão de Estado

**Local State:** `useState` para dados locais da página
**Global State:** `useRFQ` hook para dados compartilhados
**Auth State:** `localStorage` para token e userEmail
**Sem Context API:** Não há uso de Context API ou Redux

---

### 2.5 Padrão de Forms

**Estrutura:**
1. State para dados do formulário: `formData`
2. State para submissão: `isSubmitting`
3. State para erros: `submitError`
4. Handler `onChange` para atualizar state
5. Handler `onSubmit` para enviar dados
6. Validação básica (ex: campo obrigatório)
7. Disable durante submissão

**Exemplo (Cotacoes.tsx):**
```typescript
const [formData, setFormData] = useState({
  title: '',
  description: '',
  sector: '',
});
const [isSubmitting, setIsSubmitting] = useState(false);
const [submitError, setSubmitError] = useState<string | null>(null);

const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault();
  if (!formData.title.trim()) {
    setSubmitError('Título é obrigatório');
    return;
  }
  setIsSubmitting(true);
  try {
    await createRFQ(formData);
  } catch (err) {
    setSubmitError(err.message);
  }
};
```

---

## SEÇÃO 3: Mapeamento de Cada Página

### 3.1 Dashboard (`pages/Dashboard.tsx`)

#### Objetivo Principal
Apresentar visão geral (overview) das RFQs do usuário com estatísticas principais.

#### Estrutura
```
┌─────────────────────────────────────────┐
│ Header: "Painel de Controle"            │
│ Subtítulo: "Bem-vindo, [Usuario]"       │
├─────────────────────────────────────────┤
│ Stats Grid (5 cards)                    │
│ ├─ Total de Cotações                    │
│ ├─ Em Montagem (draft)                  │
│ ├─ Enviadas (sent)                      │
│ ├─ Respondidas (responded)              │
│ └─ Finalizadas (completed)              │
├─────────────────────────────────────────┤
│ Quick Actions Box                       │
│ ├─ Ver Todas as Cotações                │
│ └─ Criar Nova Cotação                   │
└─────────────────────────────────────────┘
```

#### Componentes Utilizados
- Spinner de loading
- Error box
- Stats cards (5 unidades)
- Quick action links

#### Hooks Utilizados
```typescript
const { quotes, loading, error } = useRFQ();  // Main data
```

#### Dados Adicionais Carregados
```typescript
const userData = await rfqService.getCurrentUser(); // User info
```

#### Funções Principais
```typescript
// Cálculo de estatísticas
const stats = {
  total: quotes.length,
  draft: quotes.filter((q) => q.status === 'EM_MONTAGEM').length,
  sent: quotes.filter((q) => q.status === 'ENVIADO').length,
  responded: quotes.filter((q) => q.status === 'RESPONDIDO').length,
  completed: quotes.filter((q) => q.status === 'FINALIZADO').length,
};
const totalItems = quotes.reduce((sum, q) => sum + (q._count?.items || 0), 0);
const totalResponses = quotes.reduce((sum, q) => sum + (q._count?.responses || 0), 0);
```

#### APIs Chamadas
- `GET /api/rfq?limit=100` - Lista de RFQs (via useRFQ)
- `GET /api/auth/me` - Dados do usuário logado

---

### 3.2 Cotações (`pages/Cotacoes.tsx`)

#### Objetivo Principal
Gerenciar RFQs: criar, listar e visualizar cotações com seus detalhes.

#### Estrutura
```
┌─────────────────────────────────────────┐
│ Header + "Nova Cotação" Button          │
├─────────────────────────────────────────┤
│ CREATE FORM (quando showForm = true)    │
│ ├─ Título (obrigatório)                 │
│ ├─ Descrição                            │
│ ├─ Setor (select)                       │
│ └─ Buttons: Criar / Cancelar            │
├─────────────────────────────────────────┤
│ QUOTES LIST                             │
│ ├─ Como grid de cards                   │
│ ├─ Card contém:                         │
│ │  ├─ Título + Status Badge             │
│ │  ├─ Número + Setor                    │
│ │  ├─ Data de criação                   │
│ │  ├─ Contagem de itens                 │
│ │  └─ Contagem de respostas             │
│ └─ Hover effect com shadow              │
│ Empty State: Nenhuma cotação criada     │
└─────────────────────────────────────────┘
```

#### Componentes Utilizados
- Form com inputs
- Select dropdown
- Quote cards com badges de status
- Empty state message

#### Hooks Utilizados
```typescript
const { quotes, loading, error, createRFQ } = useRFQ();
const [showForm, setShowForm] = useState(false);
const [formData, setFormData] = useState({ title: '', description: '', sector: '' });
const [isSubmitting, setIsSubmitting] = useState(false);
const [submitError, setSubmitError] = useState<string | null>(null);
```

#### Funções Principais
```typescript
const handleSubmit = async (e: React.FormEvent) => {
  // Validação
  // Submissão via createRFQ
  // Reset form
};

const getStatusColor = (status: string): string => {
  // Retorna classes Tailwind baseado em status
};

const getStatusLabel = (status: string): string => {
  // Traduz status para português
};
```

#### APIs Chamadas
- `GET /api/rfq?limit=100` - Lista de RFQs
- `POST /api/rfq` - Criar nova RFQ (com title, description, sector)

#### Estados de Status
```
EM_MONTAGEM (Draft) → bg-yellow-100 text-yellow-800
ENVIADO (Sent) → bg-blue-100 text-blue-800
RESPONDIDO (Responded) → bg-purple-100 text-purple-800
FINALIZADO (Completed) → bg-green-100 text-green-800
```

---

### 3.3 RankingIA (`pages/RankingIA.tsx`)

#### Objetivo Principal
Mostrar comparação de fornecedores e suas respostas para cada RFQ com ranking por score.

#### Estrutura
```
┌─────────────────────────────────────────┐
│ Header: "Ranking de Fornecedores"       │
│ Subtítulo: "Análise comparativa..."     │
├─────────────────────────────────────────┤
│ RFQ Card (repetido para cada RFQ)       │
│ ├─ Título da cotação                    │
│ ├─ Número de fornecedores               │
│ └─ Table de comparação:                 │
│    ├─ Posição (1º, 2º, 3º, etc)        │
│    ├─ Nome Fornecedor + Email           │
│    ├─ Itens (count)                     │
│    ├─ Preço Total (R$)                  │
│    ├─ Prazo de Entrega                  │
│    └─ Score (0-100)                     │
│                                          │
│ Empty State se sem responses             │
└─────────────────────────────────────────┘
```

#### Componentes Utilizados
- Table com thead e tbody
- Score badges com cores diferentes
- Position badges (1º, 2º, 3º)
- Empty state

#### Hooks Utilizados
```typescript
const { quotes, loading, error } = useRFQ();
```

#### Dados Exibidos
- Dados mockados para demonstração
- 3 fornecedores exemplo por RFQ
- Scores: 95, 87, 72
- Preços: R$ 15.000, 18.000, 21.500
- Prazos: 15, 10, 20 dias

#### Lógica
```typescript
// Filtra apenas RFQs que têm respostas
const rfqsWithResponses = quotes.filter((q) => (q._count?.responses || 0) > 0);
```

#### APIs Chamadas
- `GET /api/rfq?limit=100` - Lista de RFQs (para buscar responses)

**⚠️ Nota Importante:** Dados na tabela são mockados. Em produção, precisaria buscar dados de responses reais da API.

---

### 3.4 Acompanhamento (`pages/Acompanhamento.tsx`)

#### Objetivo Principal
Rastrear o status de RFQs enviadas e monitorar respostas dos fornecedores.

#### Estrutura
```
┌─────────────────────────────────────────┐
│ Header: "Acompanhamento de Cotações"    │
├─────────────────────────────────────────┤
│ RFQ Card (para cada enviada)            │
│ ├─ Título + Status Badge                │
│ ├─ Número                               │
│ ├─ Stats Grid:                          │
│ │  ├─ Itens                             │
│ │  ├─ Respostas Recebidas               │
│ │  ├─ % de Resposta                     │
│ │  └─ Data de Envio                     │
│ ├─ Fornecedores que Responderam         │
│ │  └─ Lista com checkmarks              │
│ ├─ Contagem de pendências               │
│ └─ "Ver Detalhes" link                  │
│                                          │
│ Empty State se sem envios                │
└─────────────────────────────────────────┘
```

#### Componentes Utilizados
- Status badges (Aguardando, Com Respostas, Finalizada)
- Stats grid (4 items)
- Response list com checkmarks
- Empty state

#### Hooks Utilizados
```typescript
const { quotes, loading, error } = useRFQ();
```

#### Lógica Filtragem
```typescript
// Filtra apenas RFQs que foram enviadas
const sentRFQs = quotes.filter(
  (q) => q.status === 'ENVIADO' || q.status === 'RESPONDIDO' || q.status === 'FINALIZADO'
);
```

#### Cálculos
```typescript
// Percentual de resposta
Math.round(((quote._count?.responses || 0) / 5) * 100)%

// Fornecedores pendentes
5 - (quote._count?.responses || 0)
```

#### APIs Chamadas
- `GET /api/rfq?limit=100` - Lista de RFQs

---

### 3.5 Perfil (`pages/Perfil.tsx`)

#### Objetivo Principal
Exibir e permitir edição de dados do perfil do usuário logado.

#### Estrutura
```
┌─────────────────────────────────────────┐
│ Header: "Meu Perfil"                    │
├─────────────────────────────────────────┤
│ Profile Card                            │
│ ├─ Avatar (Initial letter)              │
│ ├─ Nome do usuário                      │
│ ├─ Email                                │
│ │                                        │
│ ├─ View Mode (padrão):                  │
│ │  ├─ Email (read-only)                 │
│ │  ├─ Nome                              │
│ │  ├─ Empresa                           │
│ │  └─ "Editar Perfil" button            │
│ │                                        │
│ └─ Edit Mode (quando isEditing):        │
│    ├─ Email disabled                    │
│    ├─ Nome input                        │
│    ├─ Empresa input                     │
│    └─ Buttons: Salvar / Cancelar        │
├─────────────────────────────────────────┤
│ Account Info Card                       │
│ ├─ Status da Conta: Ativa               │
│ ├─ Tipo de Usuário: Cliente             │
│ └─ Membro desde: [data]                 │
└─────────────────────────────────────────┘
```

#### Componentes Utilizados
- Avatar com gradiente
- Form inputs (text, email, disabled)
- Toggle entre view/edit mode
- Info grid com borders

#### Hooks Utilizados
```typescript
const [user, setUser] = useState<User | null>(null);
const [loading, setLoading] = useState(true);
const [error, setError] = useState<string | null>(null);
const [isEditing, setIsEditing] = useState(false);
const [formData, setFormData] = useState({ name: '', company: '' });
```

#### Funções Principais
```typescript
useEffect(() => {
  // Fetch user data
  const userData = await rfqService.getCurrentUser();
  setUser(userData);
  setFormData({ name: userData.name || '', company: userData.company || '' });
}, []);

const handleSave = (e: React.FormEvent) => {
  // TODO: Implementar atualização de perfil
  setIsEditing(false);
};
```

#### APIs Chamadas
- `GET /api/auth/me` - Dados do usuário atual

---

## SEÇÃO 4: Mapeamento de Componentes Reutilizáveis

### 4.1 Layout Component (App.tsx)

**Arquivo:** `App.tsx` (não é separado, está embarcado)

**Responsabilidades:**
- Sidebar navigation com 5 links
- Mobile menu toggle
- User info display (email e logout)
- Main content area com routes

**Props:** `{ children: React.ReactNode }`

**Estado Interno:**
```typescript
const [isMenuOpen, setIsMenuOpen] = useState(false);
const [user, setUser] = useState<string | null>(null);
```

**Funcionalidades:**
- Toggle sidebar em mobile
- Display user email from localStorage
- Logout: limpa token e userEmail do localStorage
- Navigation à 5 páginas principais

**Estilos:**
- Sidebar: `fixed md:relative w-64 h-screen bg-gray-900`
- Mobile: `-translate-x-full md:translate-x-0` (esconde em mobile)
- Responsive: `z-50` para overlay em mobile

---

### 4.2 Loading Spinner (Reutilizável)

**Implementação:**
```tsx
<div className="flex items-center justify-center h-screen bg-gray-50">
  <div className="text-center">
    <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
    <p className="text-gray-600">Carregando [contexto]...</p>
  </div>
</div>
```

**Usado em:** Todas as 5 páginas durante `loading === true`

**Variações:**
- Desktop: `h-screen` (full screen)
- Mensagem varia por contexto (dashboard, cotações, ranking, etc)

---

### 4.3 Error Box (Reutilizável)

**Implementação (Full Screen):**
```tsx
<div className="flex items-center justify-center h-screen bg-gray-50">
  <div className="bg-red-50 border border-red-200 rounded-lg p-6 max-w-md">
    <h3 className="text-red-800 font-semibold mb-2">Erro ao Carregar [Contexto]</h3>
    <p className="text-red-600">{error}</p>
  </div>
</div>
```

**Implementação (Inline):**
```tsx
{error && (
  <div className="bg-red-50 border border-red-200 rounded-lg p-6 mb-8">
    <h3 className="text-red-800 font-semibold mb-2">Erro ao Carregar Cotações</h3>
    <p className="text-red-600">{error}</p>
  </div>
)}
```

**Usado em:**
- Dashboard (full screen)
- Cotações (inline)
- RankingIA (full screen)
- Acompanhamento (full screen)
- Perfil (full screen)

---

### 4.4 Empty State (Reutilizável)

**Padrão:**
```tsx
<div className="bg-white rounded-lg shadow p-12 text-center">
  <div className="text-gray-400 text-6xl mb-4">[EMOJI]</div>
  <h3 className="text-lg font-semibold text-gray-700 mb-2">[Título]</h3>
  <p className="text-gray-500">[Descrição]</p>
  {/* opcional: botão CTA */}
  <button onClick={...} className="...">
    [Ação]
  </button>
</div>
```

**Instâncias:**
- Cotações: "📋 Nenhuma cotação criada" + botão "Criar"
- RankingIA: "🏆 Nenhuma cotação com respostas"
- Acompanhamento: "📍 Nenhuma cotação enviada"

---

### 4.5 Status Badge (Reutilizável)

**Implementação:**
```tsx
<span className={`px-3 py-1 text-sm font-medium rounded-full ${getStatusColor(status)}`}>
  {getStatusLabel(status)}
</span>
```

**Função `getStatusColor`:**
```typescript
const getStatusColor = (status: string) => {
  switch (status) {
    case 'EM_MONTAGEM': return 'bg-yellow-100 text-yellow-800';
    case 'ENVIADO': return 'bg-blue-100 text-blue-800';
    case 'RESPONDIDO': return 'bg-purple-100 text-purple-800';
    case 'FINALIZADO': return 'bg-green-100 text-green-800';
    default: return 'bg-gray-100 text-gray-800';
  }
};
```

**Cores Mapeadas:**
```
EM_MONTAGEM → Yellow (preparação, incompleto)
ENVIADO → Blue (aguardando, em processo)
RESPONDIDO → Purple (ação necessária, resposta recebida)
FINALIZADO → Green (completo, sucesso)
```

---

### 4.6 Stats Card (Reutilizável, usado no Dashboard)

**Implementação:**
```tsx
<div className="bg-white rounded-lg shadow p-6">
  <div className="text-gray-500 text-sm font-medium">[Título]</div>
  <div className="text-3xl font-bold text-[color] mt-2">[Número]</div>
  <p className="text-xs text-gray-400 mt-1">[Subtítulo]</p>
</div>
```

**Variações de Cores:**
- Total: `text-gray-900`
- Em Montagem: `text-yellow-600`
- Enviadas: `text-blue-600`
- Respondidas: `text-purple-600`
- Finalizadas: `text-green-600`

---

### 4.7 Quote Card (Cotações.tsx)

**Implementação:**
```tsx
<div className="bg-white rounded-lg shadow p-6 hover:shadow-lg transition">
  <div className="flex justify-between items-start">
    <div className="flex-1">
      <h3 className="text-lg font-semibold text-gray-900">{quote.title}</h3>
      <span className={`px-3 py-1 text-sm font-medium rounded-full ${getStatusColor(quote.status)}`}>
        {getStatusLabel(quote.status)}
      </span>
      <p className="text-gray-600">#{quote.number} • {quote.sector}</p>
      <p className="text-xs text-gray-400 mt-2">
        Criada em {new Date(quote.createdAt).toLocaleDateString('pt-BR')}
      </p>
    </div>
    <div className="text-right">
      <div className="text-2xl font-bold text-blue-600">{quote._count?.items || 0}</div>
      <p className="text-xs text-gray-500">itens</p>
      <div className="text-2xl font-bold text-purple-600 mt-3">{quote._count?.responses || 0}</div>
      <p className="text-xs text-gray-500">respostas</p>
    </div>
  </div>
</div>
```

**Interatividade:** Hover com `shadow-lg`

---

## SEÇÃO 5: Hooks Customizados

### 5.1 useRFQ Hook (`hooks/useRFQ.ts`)

#### Propósito
Gerenciar estado global de RFQs e fornecer interface padrão para operações com RFQs.

#### Tipos Exportados
```typescript
interface UseRFQState {
  quotes: Quote[];           // Lista de quotes atuais
  loading: boolean;          // Status de carregamento
  error: string | null;      // Mensagem de erro, se houver
}

interface UseRFQActions {
  refresh: () => Promise<void>;        // Atualizar lista
  createRFQ: (data: any) => Promise<RFQ>;  // Criar nova RFQ
  getRFQ: (id: string) => Promise<RFQ>;    // Buscar RFQ específico
  clearError: () => void;               // Limpar erro
}

type UseRFQReturn = UseRFQState & UseRFQActions;
```

#### Estado Interno
```typescript
const [quotes, setQuotes] = useState<Quote[]>([]);
const [loading, setLoading] = useState(true);
const [error, setError] = useState<string | null>(null);
```

#### Funções Principais

##### `fetchRFQs()` (Interna)
```typescript
const fetchRFQs = useCallback(async () => {
  try {
    setLoading(true);
    setError(null);
    console.log('[useRFQ] 🔄 Fetching RFQs...');
    
    const data = await rfqService.listRFQs();
    setQuotes(data);
    
    console.log(`[useRFQ] ✅ Loaded ${data.length} quotes`);
  } catch (err: any) {
    const errorMsg = err.message || 'Failed to fetch RFQs';
    setError(errorMsg);
    console.error('[useRFQ] ❌ Error:', errorMsg);
    setQuotes([]);
  } finally {
    setLoading(false);
  }
}, []);
```

**Comportamento:**
- Executa ao montar o componente (useEffect)
- Atualiza `loading`, `error`, `quotes`
- Log detalhado para debug
- Trata erros gracefully

##### `refresh()`
```typescript
const refresh = useCallback(async () => {
  await fetchRFQs();
}, [fetchRFQs]);
```

**Uso:** Atualizar manualmente a lista de RFQs

##### `createRFQ(data)`
```typescript
const createRFQ = useCallback(async (data: any) => {
  try {
    setError(null);
    console.log('[useRFQ] 📝 Creating RFQ...', data);
    
    const newRFQ = await rfqService.createRFQ(data);
    await fetchRFQs();  // Auto-refresh
    
    console.log('[useRFQ] ✅ RFQ created:', newRFQ.id);
    return newRFQ;
  } catch (err: any) {
    const errorMsg = err.message || 'Failed to create RFQ';
    setError(errorMsg);
    console.error('[useRFQ] ❌ Error:', errorMsg);
    throw err;
  }
}, [fetchRFQs]);
```

**Comportamento:**
- Trata erro interno
- Auto-refetch da lista após criar
- Propaga erro para componente
- Log de sucesso/erro

##### `getRFQ(id)`
```typescript
const getRFQ = useCallback(async (id: string) => {
  try {
    setError(null);
    console.log('[useRFQ] 👁️ Getting RFQ:', id);
    
    const rfq = await rfqService.getRFQ(id);
    console.log('[useRFQ] ✅ RFQ retrieved:', rfq.id);
    
    return rfq;
  } catch (err: any) {
    const errorMsg = err.message || `Failed to get RFQ`;
    setError(errorMsg);
    console.error('[useRFQ] ❌ Error:', errorMsg);
    throw err;
  }
}, []);
```

**Uso:** Fetch de RFQ específico sem alterar lista global

##### `clearError()`
```typescript
const clearError = useCallback(() => {
  setError(null);
}, []);
```

#### Padrão de Uso em Componentes
```typescript
export default function MyComponent() {
  const { quotes, loading, error, createRFQ, refresh } = useRFQ();
  
  if (loading) return <Loading />;
  if (error) return <Error message={error} />;
  
  return (
    <div>
      {quotes.map(q => <QuoteCard key={q.id} quote={q} />)}
      <button onClick={() => createRFQ({...})}>Criar</button>
    </div>
  );
}
```

---

## SEÇÃO 6: Padrão de Estilo

### 6.1 Sistema de Design Global

#### Cores Definidas
```
Layout/Background:
  - bg-gray-50: Background de página principal
  - bg-gray-100: Background secundário
  - bg-white: Cards, containers
  - bg-gray-900: Sidebar/dark backgrounds

Texto:
  - text-gray-900: Títulos, texto principal
  - text-gray-700: Texto secundário
  - text-gray-600: Texto terciário
  - text-gray-500: Hints, texto leve
  - text-gray-400: Minimal, ícones desabilitados
  - text-white: Texto sobre fundo escuro

Estados:
  - Blue: Primária (blue-600)
  - Yellow: Aviso, pendência (yellow-600)
  - Purple: Info, respondido (purple-600)
  - Green: Sucesso, finalizado (green-600)
  - Red: Erro, delete (red-600)
```

#### Spacing System
```
Padding: p-3, p-4, p-6, p-8, p-12
  - p-3: Small components
  - p-4: Form inputs
  - p-6: Card standard
  - p-8: Large sections
  - p-12: Empty states

Margin: Não usado em tailwind, usa gap entre flex items
Gap: gap-2, gap-3, gap-4, gap-6
  - gap-2: Items próximos
  - gap-3: Navigation items
  - gap-4: Section spacing
  - gap-6: Major sections

Borders: 
  - rounded-lg: Cards, buttons, inputs (padrão)
  - rounded-full: Badges, avatars
  - border: 1px default
```

#### Typography
```
Headers:
  - text-3xl font-bold: h1 (page title)
  - text-2xl font-bold: h2 (section title)
  - text-xl font-semibold: h3 (subsection)
  - text-lg font-semibold: card title
  
Body:
  - (no class): Regular body text
  - text-sm: Secondary text
  - text-xs: Hints, badges, small text

Font Weights:
  - font-bold: 700
  - font-semibold: 600
  - font-medium: 500
```

---

### 6.2 Componentes Styled (Tailwind Classes)

#### Buttons
```tsx
// Primary Button
<button className="bg-blue-600 text-white px-6 py-2 rounded-lg hover:bg-blue-700 transition">
  Action
</button>

// Secondary Button
<button className="bg-gray-200 text-gray-700 px-6 py-2 rounded-lg hover:bg-gray-300 transition">
  Cancel
</button>

// Danger Button
<button className="bg-red-600 text-white hover:bg-red-700">
  Delete
</button>

// Disabled Button
<button disabled className="... disabled:opacity-50">
  Action
</button>
```

#### Form Inputs
```tsx
<input
  type="text"
  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
/>

<textarea
  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
/>

<select className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent">
  <option>Option</option>
</select>
```

**Estados:**
- Padrão: `border-gray-300`
- Focus: `ring-2 ring-blue-500 border-transparent`
- Disabled: `bg-gray-50 cursor-not-allowed`

#### Cards
```tsx
<div className="bg-white rounded-lg shadow p-6 hover:shadow-lg transition">
  {/* content */}
</div>
```

---

### 6.3 Tailwind Configuration Necessário

**tailwind.config.js** (necessário criar):
```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

**postcss.config.js** (necessário criar):
```javascript
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
```

---

## SEÇÃO 7: Padrão de API Calls

### 7.1 Arquitetura de API

```
┌─────────────────────────────────────────┐
│ React Component (pages/*.tsx)           │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│ Custom Hook (useRFQ.ts)                 │
│ - Gerencia estado global                │
│ - Orquestra chamadas de service         │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│ Service Class (rfqService.ts)           │
│ - Métodos para cada endpoint            │
│ - Normalização de respostas             │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│ Axios Instance (apiClient)              │
│ - Interceptors de autenticação          │
│ - Headers padrão                        │
└─────────────┬───────────────────────────┘
              │
┌─────────────▼───────────────────────────┐
│ Backend API (/api/*)                    │
└─────────────────────────────────────────┘
```

### 7.2 Configuração do Axios

**Base URL Resolution (rfqService.ts):**
```typescript
const getAPIBaseURL = () => {
  // 1. Primeiro: env VITE_API_URL
  if (import.meta.env.VITE_API_URL) {
    return import.meta.env.VITE_API_URL;
  }
  
  // 2. Segundo: em dev, usa /api (proxy Vite)
  if (import.meta.env.DEV) {
    return '/api';
  }
  
  // 3. Terceiro: em prod, same-origin /api
  return '/api';
};
```

**Instância Axios:**
```typescript
const apiClient = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Interceptor de Autenticação
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

**Log de Configuração:**
```typescript
console.log('[RFQService] API URL configurada:', API_BASE_URL);
```

### 7.3 Métodos do Service

#### `listRFQs()`
```typescript
async listRFQs(): Promise<Quote[]> {
  try {
    console.log('[RFQService] 📥 Fetching RFQs from /api/rfq...');
    
    const response = await apiClient.get('/rfq?limit=100');
    const rfqs: RFQ[] = normalizeResponse(response);
    
    // Map RFQ format → Quote format
    const quotes: Quote[] = rfqs.map((rfq: RFQ) => ({
      id: rfq.id,
      number: rfq.id.substring(0, 8).toUpperCase(),
      userId: rfq.clientId,
      status: (statusMapping[rfq.status] || 'EM_MONTAGEM') as Quote['status'],
      sector: rfq.sector || 'Geral',
      title: rfq.title,
      sentAt: rfq.sentAt || rfq.createdAt,
      createdAt: rfq.createdAt,
      updatedAt: rfq.updatedAt,
      _count: {
        items: rfq.items?.length || 0,
        responses: rfq.quotes?.length || 0,
      },
    }));
    
    return quotes;
  } catch (error: any) {
    throw new Error(error.response?.data?.error || error.message);
  }
}
```

**Endpoint:** `GET /api/rfq?limit=100`  
**Response Format:** Array de RFQs  
**Transformação:** RFQ → Quote (com status mapping)

#### `getRFQ(id)`
```typescript
async getRFQ(id: string): Promise<RFQ> {
  try {
    const response = await apiClient.get(`/api/rfq/${id}`);
    const rfqs = normalizeResponse(response);
    
    if (rfqs.length === 0) {
      throw new Error(`RFQ ${id} not found`);
    }
    return rfqs[0];
  } catch (error: any) {
    throw new Error(error.response?.data?.error || error.message);
  }
}
```

**Endpoint:** `GET /api/rfq/{id}`  
**Response:** RFQ object ou array com 1 item

#### `createRFQ(data)`
```typescript
async createRFQ(data: {
  title: string;
  description?: string;
  sector?: string;
  items?: Array<{ name: string; quantity: number; unit: string }>;
}): Promise<RFQ> {
  try {
    const response = await apiClient.post('/rfq', {
      title: data.title,
      description: data.description,
      sector: data.sector,
      items: data.items,
    });
    
    const rfqs = normalizeResponse(response);
    if (rfqs.length === 0) {
      throw new Error('Failed to create RFQ');
    }
    return rfqs[0];
  } catch (error: any) {
    throw new Error(error.response?.data?.error || error.message);
  }
}
```

**Endpoint:** `POST /api/rfq`  
**Payload:** { title, description, sector, items }  
**Response:** RFQ criado

#### `getCurrentUser()`
```typescript
async getCurrentUser(): Promise<User> {
  try {
    const response = await apiClient.get('/auth/me');
    
    // Handle both response formats
    const userData = response.data?.data || response.data;
    
    return {
      id: userData.id,
      email: userData.email,
      name: userData.name,
      company: userData.company,
    };
  } catch (error: any) {
    throw new Error(error.response?.data?.error || error.message);
  }
}
```

**Endpoint:** `GET /api/auth/me`  
**Response:** User object  
**Flexibilidade:** Trata ambos os formatos de resposta

### 7.4 Normalização de Respostas

**Problema:** Backend pode retornar formatos diferentes:
```typescript
// Formato A
{ data: [...] }

// Formato B
{ data: { data: [...] } }
```

**Solução:**
```typescript
function normalizeResponse(response: any): any[] {
  if (!response || !response.data) {
    return [];
  }

  if (Array.isArray(response.data)) {
    return response.data;
  }

  if (response.data.data && Array.isArray(response.data.data)) {
    return response.data.data;
  }

  return [];
}
```

### 7.5 Error Handling

**Pattern em Service:**
```typescript
try {
  // Operação
} catch (error: any) {
  const errorMsg = error.response?.data?.error || error.message || 'Default error';
  console.error('[RFQService] ❌ Error:', errorMsg);
  throw new Error(errorMsg);
}
```

**Pattern em Hook:**
```typescript
try {
  // Operação
  setError(null);
  // ...
} catch (err: any) {
  const errorMsg = err.message || 'Default error';
  setError(errorMsg);
  console.error('[useRFQ] ❌ Error:', errorMsg);
}
```

**Static Helper em Service:**
```typescript
static handleError(error: any): string {
  if (error.response?.status === 401) {
    return 'Session expired. Please login again.';
  }
  if (error.response?.status === 403) {
    return 'Access denied.';
  }
  if (error.response?.status === 404) {
    return 'Resource not found.';
  }
  return error.message || 'Something went wrong';
}
```

---

## SEÇÃO 8: Padrão de Estado e Context

### 8.1 Estratégia de Estado Atual

**Não há:**
- ❌ Context API
- ❌ Redux
- ❌ Zustand
- ❌ Recoil

**Está em uso:**
- ✅ `useState` local em componentes
- ✅ Custom hook `useRFQ` para estado compartilhado
- ✅ `localStorage` para autenticação (token, userEmail)

---

### 8.2 Estado Local (componentes)

**Dashboard.tsx:**
```typescript
const [user, setUser] = useState<User | null>(null);
const [userLoading, setUserLoading] = useState(true);
```

**Cotacoes.tsx:**
```typescript
const [showForm, setShowForm] = useState(false);
const [formData, setFormData] = useState({
  title: '',
  description: '',
  sector: '',
});
const [isSubmitting, setIsSubmitting] = useState(false);
const [submitError, setSubmitError] = useState<string | null>(null);
```

**Perfil.tsx:**
```typescript
const [user, setUser] = useState<User | null>(null);
const [loading, setLoading] = useState(true);
const [error, setError] = useState<string | null>(null);
const [isEditing, setIsEditing] = useState(false);
const [formData, setFormData] = useState({
  name: '',
  company: '',
});
```

---

### 8.3 Estado Compartilhado (useRFQ)

**Hook Status:**
```typescript
const { 
  quotes,      // Quote[] - lista global de RFQs
  loading,     // boolean - carregando?
  error,       // string | null - erro?
  refresh,     // () => Promise<void>
  createRFQ,   // (data) => Promise<RFQ>
  getRFQ,      // (id) => Promise<RFQ>
  clearError,  // () => void
} = useRFQ();
```

**Inicialização:**
```typescript
const [quotes, setQuotes] = useState<Quote[]>([]);
const [loading, setLoading] = useState(true);
const [error, setError] = useState<string | null>(null);

useEffect(() => {
  fetchRFQs();
}, [fetchRFQs]);
```

---

### 8.4 Estado de Persistência (localStorage)

**Authentication:**
```typescript
// Stored on login
localStorage.setItem('token', jwtToken);
localStorage.setItem('userEmail', userEmail);

// Retrieved in App.tsx
const userEmail = localStorage.getItem('userEmail');

// Cleared on logout
localStorage.removeItem('token');
localStorage.removeItem('userEmail');
```

**Usado por:**
- `apiClient` interceptor (token adicionado aos headers)
- `App.tsx` Layout component (exibe user email)

---

### 8.5 Padrão de Props vs State

**Componentes NÃO recebem props:**
- Todos os componentes importam diretamente `useRFQ`
- Não há prop drilling
- Cada página é autossuficiente

**Exemplo:**
```typescript
// ❌ Não faz assim (prop drilling)
<Dashboard user={user} quotes={quotes} />

// ✅ Faz assim (hook direto)
function Dashboard() {
  const { quotes } = useRFQ();
}
```

---

### 8.6 Fluxo de Dados Recomendado para Expansão

**Cenário:** Necessário estado global mais complexo

**Option 1: Expandir useRFQ (Simples)**
```typescript
// Adicionar mais estado ao hook
const [responses, setResponses] = useState<Response[]>([]);
const [rankings, setRankings] = useState<Ranking[]>([]);

// Adicionar métodos
const getResponses = async (rfqId) => { ... };
const getRankings = async (rfqId) => { ... };
```

**Option 2: Context API (Médio)**
```typescript
// Criar RFQContext
const RFQContext = createContext<UseRFQReturn | null>(null);

// Provider em App.tsx
<RFQProvider>{/* pages */}</RFQProvider>

// Hook wrapper
export const useRFQLContext = () => useContext(RFQContext);
```

**Option 3: Multiple Custom Hooks (Modular)**
```typescript
// useRFQ.ts para RFQs
// useUser.ts para dados de user
// useResponses.ts para responses
// useRankings.ts para rankings

// Cada página usa os hooks necessários
```

---

## SEÇÃO 9: Padrão de Error Handling

### 9.1 Níveis de Error Handling

#### Nível 1: Service (rfqService.ts)
```typescript
try {
  const response = await apiClient.get('/rfq');
  // ...
} catch (error: any) {
  const errorMsg = error.response?.data?.error 
    || error.message 
    || 'Failed to fetch RFQs';
  console.error('[RFQService] ❌ Error:', errorMsg);
  throw new Error(errorMsg);  // ← Propaga para hook
}
```

**Responsabilidades:**
- Trata erros de rede/HTTP
- Extrai mensagem do backend se disponível
- Log em console
- Relança erro normalizado

#### Nível 2: Hook (useRFQ.ts)
```typescript
try {
  const data = await rfqService.listRFQs();
  setQuotes(data);
  setError(null);
} catch (err: any) {
  const errorMsg = err.message || 'Failed to fetch RFQs';
  setError(errorMsg);  // ← Atualiza estado
  console.error('[useRFQ] ❌ Error:', errorMsg);
  setQuotes([]);      // ← Fallback para array vazio
} finally {
  setLoading(false);
}
```

**Responsabilidades:**
- Atualiza `error` state
- Limpa dados parciais
- Log para debug
- Define `loading` como false

#### Nível 3: Componente (páginas)
```typescript
if (error) {
  return (
    <div className="flex items-center justify-center h-screen bg-gray-50">
      <div className="bg-red-50 border border-red-200 rounded-lg p-6">
        <h3 className="text-red-800 font-semibold mb-2">Erro ao Carregar</h3>
        <p className="text-red-600">{error}</p>
      </div>
    </div>
  );
}
```

**Responsabilidades:**
- Exibe erro ao usuário (UI)
- Oferece feedback claro
- Sem ação de "retry" no MVP

---

### 9.2 Tipos de Errors Tratados

#### Network Errors
```typescript
// Axios detecta automaticamente
error.message: "Network Error"
error.code: "ERR_NETWORK"
```

**Handled:** Service lança `new Error(error.message)`

#### HTTP Status Errors
```typescript
error.response?.status: 400, 401, 403, 404, 500, etc
error.response?.data?.error: "Backend message"
```

**Handled:** Service extrai `error.response?.data?.error`

#### Validation Errors
```typescript
// Em Cotacoes.tsx (form)
if (!formData.title.trim()) {
  setSubmitError('Título é obrigatório');
  return;
}
```

**Pattern:** Código local no handler `handleSubmit`

#### Data Normalization Errors
```typescript
// Em rfqService.ts
const rfqs = normalizeResponse(response);
if (rfqs.length === 0) {
  throw new Error('RFQ not found');
}
```

---

### 9.3 Error Recovery

**Estratégia Atual:**
- ❌ Nenhum retry automático
- ❌ Nenhum retry manual
- ✅ Mensagem ao usuário
- ✅ Estado atualizado com erro

**Recomendado para Expansão:**
```typescript
// Adicionar refresh button
{error && (
  <div>
    <p>{error}</p>
    <button onClick={refresh}>Tentar Novamente</button>
  </div>
)}

// Ou usar retry exponential backoff
const retryOperation = async (fn, maxRetries = 3) => {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i === maxRetries - 1) throw err;
      await new Promise(r => setTimeout(r, Math.pow(2, i) * 1000));
    }
  }
};
```

---

### 9.4 Logging Pattern

**Console Logging:**
```typescript
// Success
console.log('[useRFQ] ✅ Loaded 5 quotes');

// Warning/Info
console.log('[useRFQ] 🔄 Fetching RFQs...');

// Error
console.error('[useRFQ] ❌ Error:', errorMsg);
```

**Format:** `[Module/Hook] [emoji] Message`

**Níveis:**
- 🔄 = Operation started
- 📝 = Creating
- 📥 = Fetching
- 📤 = Sending
- 👁️ = Getting
- ✅ = Success
- ❌ = Error

---

## SEÇÃO 10: Padrão de Loading/Skeleton States

### 10.1 Loading State (Indicador Spinner)

**Componente Reutilizável:**
```tsx
if (loading) {
  return (
    <div className="flex items-center justify-center h-screen bg-gray-50">
      <div className="text-center">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600 mx-auto mb-4"></div>
        <p className="text-gray-600">Carregando [contexto]...</p>
      </div>
    </div>
  );
}
```

**Tailwind Classes Usadas:**
- `animate-spin` - rotação contínua
- `rounded-full` - círculo
- `h-12 w-12` - 48x48px
- `border-b-2 border-blue-600` - apenas borda inferior azul

**Variações de Mensagem:**
- "Carregando dashboard..."
- "Carregando cotações..."
- "Carregando ranking..."
- "Carregando acompanhamento..."
- "Carregando perfil..."

---

### 10.2 Dados Carregando no Componente

**Pattern:**
```typescript
// Estado é global, mas fetch adicional é local
const [userLoading, setUserLoading] = useState(true);

useEffect(() => {
  const fetchUser = async () => {
    try {
      const userData = await rfqService.getCurrentUser();
      setUser(userData);
    } catch (err) {
      // error handling
    } finally {
      setUserLoading(false);
    }
  };
  fetchUser();
}, []);

// Check ambos
if (loading || userLoading) return <LoadingSpinner />;
```

---

### 10.3 Skeleton States (Não Implementado)

**Recomendado para Implementação:**

Ao invés de full-page spinner, mostrar "skeletons" dos componentes:

```tsx
// Skeleton de Quote Card
<div className="bg-white rounded-lg p-6 animate-pulse">
  <div className="h-4 bg-gray-300 rounded w-3/4 mb-2"></div>
  <div className="h-4 bg-gray-300 rounded w-1/2"></div>
</div>

// Skeleton de Stats Grid
<div className="grid grid-cols-5 gap-4">
  {[...Array(5)].map((_, i) => (
    <div key={i} className="bg-white rounded p-6 animate-pulse">
      <div className="h-6 bg-gray-300 rounded mb-2"></div>
      <div className="h-10 bg-gray-300 rounded"></div>
    </div>
  ))}
</div>
```

**Vantagens:**
- Melhor UX (não vê grande spinner)
- Mostra layout esperado
- Mais profissional

---

### 10.4 Form Submission Loading

**Padrão:**
```typescript
const [isSubmitting, setIsSubmitting] = useState(false);

const handleSubmit = async (e: React.FormEvent) => {
  e.preventDefault();
  setIsSubmitting(true);
  
  try {
    await createRFQ(formData);
  } finally {
    setIsSubmitting(false);
  }
};

<button disabled={isSubmitting} className="disabled:opacity-50">
  {isSubmitting ? 'Criando...' : 'Criar Cotação'}
</button>
```

**UX considerado:**
- Button texto muda durante submissão
- Button fica disabled para evitar double-submit
- Disable com opacity reduzida é visual

---

## SEÇÃO 11: Endpoints do Backend Chamados

### 11.1 Mapeamento Completo de Endpoints

#### 1️⃣ **GET /api/rfq** - List all RFQs
```
Chamado por: useRFQ → rfqService.listRFQs()
Usado em: Dashboard, Cotacoes, RankingIA, Acompanhamento
Query Params: limit=100
Response Format: 
  - Formato A: { data: [RFQ[], ...] }
  - Formato B: { data: { data: [RFQ[], ...] } }

Normalization Applied: Sim
Mapping Aplicado: RFQ → Quote
  - status: DRAFT|SENT|... → EM_MONTAGEM|ENVIADO|...
  - number: gerado from rfq.id.substring(0, 8)
  - _count.items: from rfq.items.length
  - _count.responses: from rfq.quotes.length
```

**Fluxo Completo:**
```
Dashboard monta
  ↓
useRFQ executa
  ↓
rfqService.listRFQs() chama
  ↓
apiClient.get('/rfq?limit=100')
  ↓
normalizeResponse() trata ambos formatos
  ↓
Quote[] mapeado e setQuotes()
  ↓
Dashboard renderiza stats
```

---

#### 2️⃣ **GET /api/rfq/{id}** - Get single RFQ
```
Chamado por: useRFQ → rfqService.getRFQ(id)
Usado em: Potencialmente para detalhe (não usado no MVP)
Path Params: id (RFQ id)
Response Format: Similar a list

Uso Potencial:
  - Página de detalhe de RFQ
  - Ver items específicos
  - Ver respostas de fornecedores
```

---

#### 3️⃣ **POST /api/rfq** - Create new RFQ
```
Chamado por: Cotacoes.tsx → createRFQ() hook → rfqService.createRFQ()
Payload:
{
  title: string (obrigatório),
  description?: string,
  sector?: string,
  items?: [{
    name: string,
    quantity: number,
    unit: string
  }]
}

Response: RFQ object (nova RFQ criada)

Comportamento:
- Hook auto-refetch da lista após sucesso
- Form reset, showForm = false
- User feedback (no toast/notification em MVP)
```

**Form usado em:**
```
Cotacoes.tsx
├─ title: "Ex: Compra de Equipamentos Eletrônicos"
├─ description: textarea
├─ sector: select ["Tecnologia", "Materiais", "Serviços", "Consultoria"]
└─ Buttons: Criar | Cancelar
```

---

#### 4️⃣ **GET /api/auth/me** - Get current user
```
Chamado por: Dashboard → useEffect + getCurrentUser()
Chamado por: Perfil → useEffect + getCurrentUser()
Auth: Obrigatório (Bearer token no header)

Response:
{
  data: {
    id: string,
    email: string,
    name?: string,
    company?: string
  }
}
ou
{
  id: string,
  email: string,
  name?: string,
  company?: string
}

Flexibilidade: Both formats handled

Uso:
- Dashboard: Exibe "Bem-vindo, [name/email]"
- Perfil: Exibe/permite editar profile info
```

---

### 11.2 Resumo de Endpoints Necessários

| Método | Endpoint | Descrição | Autenticação |
|--------|----------|-----------|---------------|
| GET | /api/rfq?limit=100 | Listar RFQs | Bearer Token |
| GET | /api/rfq/{id} | Obter RFQ específica | Bearer Token |
| POST | /api/rfq | Criar nova RFQ | Bearer Token |
| GET | /api/auth/me | Dados do usuário logado | Bearer Token |
| ❌ GET | /api/rfq/{id}/responses | Respostas (mockado) | Bearer Token |
| ❌ GET | /api/rfq/{id}/ranking | Ranking (mockado) | Bearer Token |

**⚠️ Nota:** Endpoints não implementados ficam mockados nas páginas RankingIA, Acompanhamento

---

### 11.3 Autenticação e Headers

**Interceptor Axios Adicionado:**
```typescript
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

**Headers Padrão:**
```
Content-Type: application/json
Authorization: Bearer [TOKEN]
```

**Token Provider:**
- localStorage.getItem('token')
- Requer login prévio (não implementado no MVP)
- Lógica de logout em App.tsx

---

### 11.4 Base URL Configuration

**Prioridade de Resolução:**
```
1. VITE_API_URL env var (production)
   VITE_API_URL=https://seu-backend.onrender.com/api

2. /api (development - Vite proxy)
   vite.config.ts com proxy para backend local

3. /api (production - same-origin)
   Frontend e backend no mesmo domínio
```

**Variáveis de Ambiente Necessárias:**
```
# .env
VITE_API_URL=http://localhost:3000/api  # Development

# .env.production
VITE_API_URL=https://seu-backend.onrender.com/api  # Production
```

---

### 11.5 Response Format Handling

**Backend Pode Retornar Dois Formatos:**

**Formato 1:**
```json
{
  "data": [
    { "id": "1", "title": "RFQ 1", ... },
    { "id": "2", "title": "RFQ 2", ... }
  ]
}
```

**Formato 2:**
```json
{
  "data": {
    "data": [
      { "id": "1", "title": "RFQ 1", ... },
      { "id": "2", "title": "RFQ 2", ... }
    ]
  }
}
```

**Normalização Automática:**
```typescript
function normalizeResponse(response: any): any[] {
  if (!response || !response.data) return [];
  if (Array.isArray(response.data)) return response.data;
  if (response.data.data && Array.isArray(response.data.data)) {
    return response.data.data;
  }
  return [];
}
```

---

## RESUMO EXECUTIVO: CHECKLIST PARA REPLICAÇÃO

### ✅ Estrutura Necessária
- [x] 5 arquivos de página
- [x] 1 hook customizado (useRFQ)
- [x] 1 service (rfqService)
- [x] 1 router
- [x] 1 componente App com Layout
- [ ] ⚠️ tailwind.config.js (CRIAR)
- [ ] ⚠️ postcss.config.js (CRIAR)
- [ ] ⚠️ vite.config.js (CONFIGURAR proxy)

### ✅ Padrões Core
- [x] React 18+ com hooks
- [x] TypeScript strict
- [x] Tailwind CSS utilities
- [x] Axios com interceptor de auth
- [x] Custom hook para estado global
- [x] Service class para API calls
- [x] React Router 6
- [x] localStorage para auth

### ✅ Estados UI
- [x] Loading spinner
- [x] Error messages
- [x] Empty states
- [x] Form submission handling
- [x] Status badges

### ✅ Funcionalidades
- [x] Sidebar navigation
- [x] Mobile responsive
- [x] Logout
- [x] RFQ listing
- [x] RFQ creation
- [x] User profile display
- [x] Statistics dashboard
- [x] Supplier ranking mock

### ⚠️ Faltam Implementar
- [ ] Edição de perfil
- [ ] Respostas reais de fornecedores
- [ ] Ranking real com IA
- [ ] Detalhes de RFQ
- [ ] Adição de items em RFQ
- [ ] Envio de RFQ para fornecedores
- [ ] Retry logic para erros
- [ ] Toast notifications
- [ ] Skeleton screens
- [ ] Testes

---

## ARQUIVOS NECESSÁRIOS PARA FUNCIONAMENTO COMPLETO

### Frontend
```
frontend/
├── src/
│   ├── App.tsx ✅
│   ├── main.tsx ✅
│   ├── index.css ✅
│   ├── pages/ ✅
│   │   ├── Dashboard.tsx ✅
│   │   ├── Cotacoes.tsx ✅
│   │   ├── RankingIA.tsx ✅
│   │   ├── Acompanhamento.tsx ✅
│   │   └── Perfil.tsx ✅
│   ├── hooks/ ✅
│   │   └── useRFQ.ts ✅
│   ├── services/ ✅
│   │   └── rfqService.ts ✅
│   └── router/ ✅
│       └── router.tsx ✅
├── public/
│   └── index.html
├── package.json ✅
├── vite.config.ts (⚠️ NECESSÁRIO)
├── tailwind.config.ts (⚠️ NECESSÁRIO)
├── postcss.config.js (⚠️ NECESSÁRIO)
├── tsconfig.json ✅
└── .env (⚠️ NECESSÁRIO)
```

---

## CONCLUSÃO

Este documento fornece uma áuditoria **COMPLETA** e **DETALHADA** de cada aspecto do frontend MVP. Todos os padrões, estruturas, componentes, hooks, serviços, estilos, chamadas de API e tratamento de erros estão documentados em profundidade.

**O frontend está pronto para:**
✅ Replicação exata em novo projeto  
✅ Expansão com novos features  
✅ Documentação para time  
✅ Training de novos desenvolvedores  

**Data:** 7 de Março de 2026  
**Status:** AUDITORIA CONCLUÍDA ✅
