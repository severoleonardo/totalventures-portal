# Checklist de Deploy e Apontamento DNS — `totalventures.com.br`

Este guia cobre a publicação da single page estática com **HTTPS gratuito** e o apontamento seguro no **Registro.br**, **preservando os registros de e-mail (`MX`) e verificação (`TXT`) do Google Workspace**.

---

## 1. Regra de Ouro — Registros que NÃO devem ser removidos ou alterados

Antes de qualquer alteração na zona DNS, confirme que estes registros continuam intactos:

| Tipo | Nome / Host | Valor | Função |
| :--- | :--- | :--- | :--- |
| `MX` | `@` (raiz) | `1 smtp.google.com` | Recebimento de e-mails (Google Workspace) |
| `MX` | `@` (raiz) | `15 moqeg465c6z7zqpijxlomrzwp3e2yuzxhmewb7b3ttupzowrslna.mx-verification.google.com.` | Verificação de domínio MX do Google |
| `TXT` | `@` (raiz) | `"google-site-verification=0ZWx0YCZk_PEaePoBqbhTjn4J5OebdGsc603oo6-ww8"` | Verificação de propriedade no Google |

> **Atenção sobre `www`:** O registro atual `CNAME www -> ghs.googlehosted.com.` aponta para o antigo Google Sites (que saiu do ar). Ele só deve ser atualizado quando a nova hospedagem estiver pronta para receber `www.totalventures.com.br`.

---

## 2. Escolha da Hospedagem Estática (com HTTPS automático)

Como o DNS atual está no **Registro.br** (que **não** aceita `CNAME` na raiz `@`, apenas registros `A`/`AAAA` na raiz), há dois caminhos limpos:

### Opção A — Manter o DNS no Registro.br (mais rápido e menor risco para o e-mail)

Ideal usando **Vercel** ou **GitHub Pages**, pois ambos fornecem endereços IP (`A`) estáveis para a raiz e emitem certificado TLS/HTTPS automaticamente (Let's Encrypt).

#### Com Vercel (recomendado pela simplicidade)
1. Suba o projeto (`index.html`, `styles.css`, `assets/`) para um repositório Git (GitHub/GitLab) ou faça deploy via Vercel CLI (`vercel --prod`).
2. No painel do projeto na Vercel, acesse **Settings -> Domains** e adicione `totalventures.com.br` e `www.totalventures.com.br` (configurando redirecionamento de `www` para a raiz, ou vice-versa).
3. No **Registro.br -> Editar Zona (Modo Avançado)**:
   - **Mantenha** todos os `MX` e `TXT` existentes.
   - **Adicione** o registro `A` na raiz (campo nome em branco) apontando para o IP informado pela Vercel (em geral `76.76.21.21` — confirme sempre no painel da Vercel).
   - **Altere** o `CNAME` de `www` de `ghs.googlehosted.com.` para o destino indicado pela Vercel (em geral `cname.vercel-dns.com.`).
4. Salve a zona e aguarde a propagação (normalmente de 15 minutos a 2 horas) e a emissão automática do HTTPS.

#### Com GitHub Pages
1. Crie um repositório no GitHub com `index.html`, `styles.css` e `assets/` na raiz da branch `main`.
2. Em **Settings -> Pages**, selecione **Deploy from a branch** (`main` / `/ (root)`).
3. Informe o **Custom domain**: `totalventures.com.br`.
4. No **Registro.br -> Editar Zona**:
   - **Mantenha** `MX` e `TXT`.
   - **Adicione** os 4 registros `A` na raiz exigidos pelo GitHub Pages:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - **Altere** o `CNAME` de `www` para `<seu-usuario-ou-org>.github.io.`.
5. Após propagar, ative **Enforce HTTPS** em **Settings -> Pages**.

---

### Opção B — Usar Cloudflare Pages (requer migrar o DNS para a Cloudflare)

O Cloudflare Pages usa **CNAME Flattening** na raiz (`@`), recurso que o DNS do Registro.br não oferece. Por isso, exige mover a gestão de DNS para a Cloudflare:

1. Crie a conta gratuita na Cloudflare e adicione `totalventures.com.br`.
2. **Passo crítico:** Revise a zona DNS importada na Cloudflare e **confirme manualmente** que os dois registros `MX` e o registro `TXT` (`google-site-verification=...`) estão idênticos antes de prosseguir.
3. No Registro.br, troque os servidores DNS para os 2 nameservers fornecidos pela Cloudflare.
4. No Cloudflare Pages, conecte o repositório (ou faça upload direto da pasta com `index.html`, `styles.css` e `assets/`).
5. Em **Custom domains**, adicione `totalventures.com.br` e `www.totalventures.com.br` — a Cloudflare cria os registros e ativa o HTTPS automaticamente.

---

## 3. Verificação Pós-Deploy (obrigatória)

Após a propagação do DNS, valide no terminal (PowerShell ou CMD):

```powershell
# 1. Confirmar que a raiz resolve (fim do NXDOMAIN)
Resolve-DnsName totalventures.com.br -Type A

# 2. Confirmar que o www resolve para a nova hospedagem
Resolve-DnsName www.totalventures.com.br -Type CNAME

# 3. Confirmar que os e-mails (MX) e a verificação (TXT) continuam intactos
Resolve-DnsName totalventures.com.br -Type MX
Resolve-DnsName totalventures.com.br -Type TXT
```

Checklist final no navegador:
- [ ] `https://totalventures.com.br` carrega com cadeado HTTPS válido (sem erro de certificado).
- [ ] `http://totalventures.com.br` redireciona automaticamente para `https://`.
- [ ] `https://www.totalventures.com.br` redireciona corretamente para o domínio principal.
- [ ] As logomarcas carregam sem erro `404` no DevTools (aba Network).
- [ ] Os links abrem `https://www.totalandaimes.com.br/` e `https://www.cadhonline.com.br/` em nova aba.
- [ ] Teste de envio/recebimento de e-mail no domínio `@totalventures.com.br` continua funcionando normalmente.
