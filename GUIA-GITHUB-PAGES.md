# Guia Passo a Passo — Deploy no GitHub Pages (`totalventures.com.br`)

Este guia foi dividido em **duas fases** seguindo boas práticas de consultoria:
1. **Fase A (Homologação):** colocar o site no ar em uma URL temporária do GitHub Pages (`*.github.io`) para o Eder validar — **sem alterar nada no DNS ainda**.
2. **Fase B (Produção):** após aprovação visual, inserção das logos oficiais e URLs finais, conectar o domínio `totalventures.com.br` no Registro.br com HTTPS automático, preservando os e-mails (`MX`) e verificações (`TXT`).

---

## Pré-requisitos

- Conta no GitHub com acesso à criação de repositórios (idealmente dentro de uma **GitHub Organization**, ex.: `total-ventures` ou a organização da sua consultoria com previsão de transferência ao cliente).
- `git` instalado no Windows (valide no PowerShell com `git --version`).
- Acesso ao painel do **Registro.br** (necessário **apenas** na Fase B).

---

## Fase A — Subir para Validação do Cliente (Homologação)

### Passo 1: Criar o repositório no GitHub
1. No GitHub, clique em **New repository**.
2. **Owner:** selecione a Organization definida para o projeto (ou sua conta, se for transferir depois).
3. **Repository name:** `totalventures-portal` *(padrão multi-repo: um repositório por site/contrato)*.
4. **Visibility:** **Public** *(necessário para usar GitHub Pages gratuitamente; como é um site institucional estático sem dados sigilosos ou credenciais, o código HTML/CSS já é público no navegador)*.
5. **Não marque** *Add a README*, *.gitignore* ou *License* (para evitar conflito no primeiro push).
6. Clique em **Create repository**.

### Passo 2: Preparar a pasta local e iniciar o Git
Antes do primeiro commit, crie um `.gitignore` simples para nunca subir arquivos temporários do sistema ou pastas locais duplicadas.

No PowerShell, dentro de `c:\totalventures`:

```powershell
cd c:\totalventures

# 1. Criar .gitignore básico
@"
.DS_Store
Thumbs.db
*.log
.env
.env.*
logomarcas/
"@ | Out-File -Encoding utf8 .gitignore

# 2. Inicializar o repositório na branch principal 'main'
git init -b main

# 3. Conferir exatamente quais arquivos serão versionados
git status
```

> **Dica de revisão:** verifique no `git status` que nenhum arquivo sensível ou temporário está listado. Nesta etapa de validação, subir `index.html` e `index-v4.html` juntos permite enviar **dois links navegáveis** ao Eder:
> - `https://<owner>.github.io/totalventures-portal/` (Versão 1)
> - `https://<owner>.github.io/totalventures-portal/index-v4.html` (Versão 4)

### Passo 3: Fazer o primeiro commit e enviar ao GitHub
Substitua `<owner>` pelo nome da sua Organization ou usuário no GitHub:

```powershell
git add .
git commit -m "feat: versao inicial do portal institucional Total Ventures"
git remote add origin https://github.com/<owner>/totalventures-portal.git
git push -u origin main
```

### Passo 4: Ativar o GitHub Pages
1. No repositório no GitHub, acesse **Settings** → **Pages** (menu lateral esquerdo).
2. Em **Build and deployment → Source**, selecione **Deploy from a branch**.
3. Em **Branch**, selecione **`main`** e a pasta **`/ (root)`**, depois clique em **Save**.
4. Aguarde de **1 a 3 minutos** e atualize a página (ou acompanhe em tempo real na aba **Actions** do repositório).
5. O GitHub exibirá no topo:
   `Your site is live at https://<owner>.github.io/totalventures-portal/`

### Passo 5: Validar antes de enviar ao Eder
Abra no celular e no desktop:
- `https://<owner>.github.io/totalventures-portal/index-v4.html`
- Teste `F12` → Console (deve estar **zero erros**, inclusive sem `404` de favicon).
- Teste os cliques nos links ativos (`Total Andaimes` e `CADH`) e a navegação via teclado (`Tab` + `Enter`).
- Envie o link ao Eder para aprovação visual e solicite formalmente:
  1. As 5 logos oficiais em alta resolução (preferencialmente `.svg` branco).
  2. As URLs oficiais de **AI SENSE®** e **MultiRoll**.

---

## Fase B — Publicar em Produção no Domínio `totalventures.com.br`

> **IMPORTANTE:** Só execute esta fase depois que o Eder aprovar o layout, as logos oficiais estiverem aplicadas e a versão aprovada tiver sido promovida para `index.html` (removendo os protótipos `index-v2.html`, `index-v3.html`, `index-v4.html` não escolhidos — ver `DT-04` em [DEBITOS-TECNICOS.md](./DEBITOS-TECNICOS.md)).

### Passo 6: Consolidar a versão aprovada como `index.html`
Por exemplo, se a `index-v4.html` for a escolhida pelo Eder:

```powershell
# Substituir index.html pela versão aprovada (após aplicar logos e URLs finais)
Move-Item index-v4.html index.html -Force

# Remover protótipos não usados
Remove-Item index-v2.html, styles-v2.css, index-v3.html, styles.css -ErrorAction SilentlyContinue

git add -A
git commit -m "chore: promove versao aprovada para producao e remove prototipos"
git push
```

### Passo 7: Configurar o Custom Domain no GitHub Pages
1. No GitHub, acesse **Settings → Pages → Custom domain**.
2. Digite: `totalventures.com.br` e clique em **Save**.
3. O GitHub criará automaticamente um arquivo chamado `CNAME` na raiz do repositório contendo `totalventures.com.br`.
   *(Lembre-se de rodar `git pull` no seu computador depois para trazer esse arquivo `CNAME` para sua cópia local!)*

### Passo 8: Apontar o DNS no Registro.br (preservando e-mails!)
1. Acesse o painel do **Registro.br** → selecione `totalventures.com.br` → **DNS → Editar Zona (Modo Avançado)**.
2. **REGRA DE OURO — NÃO APAGUE NEM ALTERE:**
   - `MX` (prioridade `1`): `smtp.google.com`
   - `MX` (prioridade `15`): `moqeg465c6z7zqpijxlomrzwp3e2yuzxhmewb7b3ttupzowrslna.mx-verification.google.com.`
   - `TXT`: `"google-site-verification=0ZWx0YCZk_PEaePoBqbhTjn4J5OebdGsc603oo6-ww8"`
3. **Adicione 4 registros do tipo `A` na raiz** (deixe o campo de subdomínio em branco):
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
4. **Atualize o registro `CNAME` de `www`:**
   - De: `ghs.googlehosted.com.` *(antigo Google Sites)*
   - Para: `<owner>.github.io.` *(com o nome exato do seu usuário ou organização GitHub)*
5. Clique em **Salvar** no Registro.br.

### Passo 9: Ativar HTTPS obrigatório no GitHub Pages
1. Aguarde a propagação do DNS (normalmente de 15 minutos a 2 horas).
2. Volte em **Settings → Pages** no GitHub: assim que o aviso **DNS check successful** aparecer, marque a caixa **Enforce HTTPS**.
3. O certificado TLS (Let's Encrypt) será emitido e renovado automaticamente sem custo.

### Passo 10: Verificação técnica pós-publicação (PowerShell)
Execute os comandos abaixo para comprovar que o site está no ar e que os e-mails continuam intactos:

```powershell
# Deve retornar os 4 IPs do GitHub Pages (fim do NXDOMAIN)
Resolve-DnsName totalventures.com.br -Type A

# Deve apontar para <owner>.github.io
Resolve-DnsName www.totalventures.com.br -Type CNAME

# Devem continuar idênticos aos registros originais do Google Workspace
Resolve-DnsName totalventures.com.br -Type MX
Resolve-DnsName totalventures.com.br -Type TXT
```

Por fim, atualize os campos pendentes no [MAPA-DE-ATIVOS.md](./MAPA-DE-ATIVOS.md) e entregue uma cópia (em Markdown ou PDF) ao Eder junto com o fechamento do projeto.
