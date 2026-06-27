# M2 DEV — Landing Page

Landing page profissional para serviços M2 DEV (PWA, delivery, agendamento, lojas).

## Stack

- **Next.js 14** (App Router, `output: 'export'` — geração estática)
- **TypeScript**
- **CSS Modules** (design system Doppler adaptado para M2 DEV)
- **Google Fonts** — Inter

## Desenvolvimento local

```bash
npm install
npm run dev
```

Acesse: http://localhost:3000

## Build

```bash
npm run build
```

Gera a pasta `/out` com os arquivos estáticos prontos.

## Deploy na Vercel

1. Faça push do projeto para um repositório GitHub
2. Acesse https://vercel.com/new
3. Importe o repositório
4. Configurações automáticas (Next.js detectado)
5. Clique em **Deploy**

## Deploy na Cloudflare Pages

1. Faça push para GitHub
2. Acesse https://dash.cloudflare.com → Pages → Create a project
3. Conecte o repositório
4. **Build command:** `npm run build`
5. **Build output directory:** `out`
6. Clique em **Save and Deploy**

## Personalização

- **WhatsApp:** Substitua `5500000000000` pelo número real em todos os componentes
- **Email:** Atualize `contato@m2dev.com.br` no `Contact.tsx`
- **Logo:** Substitua o SVG inline em `Hero.tsx` pela imagem real em `/public/logo.png`
- **Cores:** Ajuste as variáveis em `globals.css`

## Estrutura

```
src/
  app/
    layout.tsx      # Meta tags, fonte
    page.tsx        # Monta todas as seções
    globals.css     # Design tokens / reset
  components/
    Header.tsx      # Nav fixa com glass blur
    Hero.tsx        # Hero com logo SVG + cards flutuantes
    Services.tsx    # Grid de 6 serviços
    Features.tsx    # 6 funcionalidades
    HowItWorks.tsx  # 4 passos com timeline
    Contact.tsx     # CTA final com WhatsApp
    Footer.tsx      # Links + tech badges
    FloatingWpp.tsx # Botão WhatsApp flutuante
```
