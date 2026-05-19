# 🏆 Landing Page — Kit +1200 Atividades da Copa do Mundo

Landing page de vendas mobile-first para o produto **Kit +1200 Atividades da Copa do Mundo**.

---

## 📁 Estrutura do projeto

```
landing-copa/
├── index.html              ← Página principal
├── css/
│   └── styles.css          ← Todos os estilos
├── js/
│   └── main.js             ← Timer, scroll, tracking
├── assets/
│   └── images/
│       ├── mockup-produto.png   ← (você coloca aqui)
│       ├── favicon.png          ← (opcional)
│       └── og-preview.jpg       ← (opcional, p/ compartilhamento)
├── .gitignore
├── package.json            ← opcional, só pra usar Live Server / Vite
└── README.md
```

---

## 🚀 Como rodar no VS Code

### Opção 1 — Mais simples (Live Server)

1. Abra a pasta `landing-copa/` no VS Code (`File → Open Folder`)
2. Instale a extensão **Live Server** (autor: Ritwick Dey)
3. Clique com botão direito no `index.html` → **"Open with Live Server"**
4. A página abre no navegador em `http://127.0.0.1:5500`
5. Edições no código atualizam em tempo real

### Opção 2 — Com Node (Vite — recomendado se for fazer build pra produção)

```bash
# Na pasta do projeto:
npm install
npm run dev      # abre em http://localhost:5173
npm run build    # gera pasta dist/ otimizada pra deploy
```

---

## 🖼️ Trocar as imagens do produto

A página chama duas vezes a mesma imagem:

```html
<img src="assets/images/mockup-produto.png" alt="..." class="product-image">
```

**Para trocar:**
1. Coloque sua imagem em `assets/images/`
2. Renomeie para `mockup-produto.png` (ou troque o `src` nas duas chamadas dentro do `index.html`)
3. Recomendado: PNG transparente, largura entre **800px e 1200px**, peso até 200KB
4. Pode otimizar em [tinypng.com](https://tinypng.com) antes de subir

Se preferir manter formatos diferentes (jpg, webp), só ajuste a extensão no `src`.

---

## 🔗 Conectar os botões ao checkout

Atualmente os botões dos planos são `<button>` sem link. Para conectar:

### Plano Essencial (R$ 10,00)

No `index.html`, localize:

```html
<button class="basic-btn" data-cta="plan-essential">QUERO O PLANO ESSENCIAL</button>
```

E substitua por:

```html
<a class="basic-btn" data-cta="plan-essential"
   href="https://pay.kiwify.com.br/SEU_LINK_PLANO_ESSENCIAL"
   target="_blank" rel="noopener">
  QUERO O PLANO ESSENCIAL
</a>
```

### Plano Completo (R$ 19,90)

Localize:

```html
<button class="price-btn" data-cta="plan-complete">QUERO O KIT DA COPA AGORA</button>
```

E substitua por:

```html
<a class="price-btn" data-cta="plan-complete"
   href="https://pay.kiwify.com.br/SEU_LINK_PLANO_COMPLETO"
   target="_blank" rel="noopener">
  QUERO O KIT DA COPA AGORA
</a>
```

Os outros botões (Hero, "Sim, quero", etc.) usam `scrollToCheckout()` e levam o usuário até essa seção de planos — não precisa de link neles.

---

## 📊 Meta Pixel + UTMify

### Meta Pixel
1. No `index.html`, descomente o bloco marcado `<!-- META PIXEL -->` no `<head>`
2. Substitua `SEU_PIXEL_ID` pelo ID real do seu pixel
3. No `js/main.js`, descomente as linhas de `fbq(...)` na seção de tracking

### UTMify (opcional, recomendado pra atribuição)
1. Cole o snippet do UTMify dentro do `<head>` do `index.html`, no bloco marcado `<!-- UTMIFY -->`
2. Os parâmetros UTM serão capturados automaticamente e propagados pro checkout

---

## 🎨 Personalizar cores

Todas as cores principais ficam em **CSS variables** no topo do `css/styles.css`:

```css
:root {
  --red: #e63946;
  --green: #1ea64a;
  --green-light: #2bc55c;
  --yellow: #ffc83d;
  --purple: #6b3fa0;
  --blue: #2a5dd6;
  /* ... */
}
```

Trocar uma variável muda tudo de uma vez.

---

## ⏱️ Timer regressivo

Configurado pra **10 minutos**, reinicia a cada visita.

Pra mudar:
- Abra `js/main.js`
- Linha `let totalSeconds = 10 * 60;`
- Mude o valor (em segundos)

Se quiser que o timer **persista entre visitas** (não reinicie quando o usuário recarrega), descomente o bloco "OPCIONAL — Timer persistente" no `main.js`.

---

## 🌐 Deploy

Como é HTML/CSS/JS estático, dá pra subir em qualquer lugar:

- **Vercel** (mais fácil): `vercel deploy` ou conectar repo do GitHub
- **Netlify**: arrastar a pasta `landing-copa/` no app deles
- **Cloudflare Pages**: conectar repo
- **Hostinger / próprio servidor**: subir os arquivos via FTP

---

## ✅ Checklist antes de subir

- [ ] Trocar imagem `mockup-produto.png` pela imagem real
- [ ] Adicionar `favicon.png` (16x16 ou 32x32) em `assets/images/`
- [ ] Adicionar `og-preview.jpg` (1200x630) em `assets/images/` (preview de compartilhamento WhatsApp/Facebook)
- [ ] Substituir `https://seu-dominio.com.br/` nas meta tags pelo domínio real
- [ ] Conectar botões aos links do checkout (Kiwify / Hotmart / Cartpanda)
- [ ] Colar Meta Pixel ID e ativar fbq
- [ ] Colar UTMify (opcional)
- [ ] Testar no celular (responsividade)
- [ ] Testar timer e scroll
- [ ] Validar no [PageSpeed Insights](https://pagespeed.web.dev/) antes do tráfego

---

## 📞 Estrutura técnica

- HTML5 semântico
- CSS puro com variáveis (sem framework)
- JavaScript vanilla (sem dependências)
- Mobile-first, responsivo até 380px
- Fontes: Fredoka + Nunito (Google Fonts, via preconnect)
- Acessibilidade: tap targets ≥ 44px, contraste WCAG AA
