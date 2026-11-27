# Ignite Shop

Aplicação e-commerce desenvolvida com **Next.js**, **React** e **TypeScript**, integrada ao **Stripe** para listagem de produtos, páginas de detalhes e fluxo de checkout de pagamentos.

## Funcionalidades

- Listagem de produtos em carrossel (`keen-slider`) carregada diretamente da API do Stripe com **SSG/ISR** (`getStaticProps` com revalidação a cada 2 horas)
- Página de detalhes do produto (`/product/[id]`) com geração estática sob demanda (`fallback: 'blocking'`) e formatação de preços em `BRL`
- Criação de sessão de pagamento via API Route (`POST /api/checkout`) redirecionando para o **Stripe Checkout**
- Página de confirmação de compra (`/success`) com **SSR** (`getServerSideProps`) exibindo os dados do cliente e do produto adquirido a partir do `session_id`
- Estilização com **Stitches** e suporte a SSR configurado em `_document.tsx`

## Tecnologias

- [Next.js 13](https://nextjs.org/) (Pages Router, SSG, ISR, SSR e API Routes)
- [React 18](https://react.dev/) & [TypeScript](https://www.typescriptlang.org/)
- [Stripe SDK](https://stripe.com/docs/api)
- [Stitches](https://stitches.dev/)
- [Axios](https://axios-http.com/)
- [Keen Slider](https://keen-slider.io/)

## Estrutura do projeto

```text
src/
├── assets/          # Logo da aplicação
├── lib/             # Cliente configurado do Stripe
├── pages/
│   ├── api/         # Endpoint POST /api/checkout
│   ├── product/     # Página dinâmica de detalhes do produto ([id].tsx)
│   ├── index.tsx    # Catálogo inicial de produtos
│   └── success.tsx  # Confirmação da compra após checkout
└── styles/          # Configuração do Stitches e estilos das páginas
```

## Como executar localmente

### Pré-requisitos

- Node.js 18+
- Uma conta no [Stripe](https://stripe.com/) (modo teste) com produtos e preços cadastrados

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/EvertonCarvalho1/ignite-shop.git
cd ignite-shop

# 2. Instale as dependências
npm install
```

Crie um arquivo `.env.local` na raiz do projeto com as variáveis de ambiente:

```env
NEXT_URL=http://localhost:3000
STRIPE_SECRET_KEY=sk_test_sua_chave_secreta_do_stripe
```

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:3000`.

### Outros scripts

```bash
npm run build  # Gera o build de produção
npm start      # Inicia o build de produção
npm run lint   # Executa a verificação de lint
```
