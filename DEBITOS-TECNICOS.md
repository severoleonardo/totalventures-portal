# Registro de Débitos Técnicos e Melhorias — Grupo Total Ventures

Documento vivo para rastrear pendências técnicas, riscos operacionais, oportunidades de melhoria e decisões arquiteturais levantadas ao longo do projeto.

> **Uso em consultoria:** Mantenha este arquivo atualizado a cada entrega ou descoberta. Ele serve tanto como guia técnico quanto como evidência transparente de diagnóstico e recomendações para o cliente (Eder), diferenciando claramente o que faz parte do **escopo contratado** do que é **melhoria/oportunidade futura**.

---

## Legenda de Prioridade e Status

- **Prioridade:** `P0 Crítico` (bloqueia produção ou afeta receita/e-mail) | `P1 Alta` (impacta entrega oficial ou percepção da marca) | `P2 Média` (melhoria estrutural / boas práticas) | `P3 Baixa` (polimento futuro)
- **Status:** `Aberto` | `Aguardando Cliente` | `Em Andamento` | `Concluído` | `Fora do Escopo (Recomendação)`

---

## 1. Débitos Técnicos e Pendências do Portal (`totalventures.com.br`)

| ID | Item | Categoria | Prioridade | Status | Dependência / Próximo Passo |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **DT-01** | **Substituir logomarcas provisórias por arquivos oficiais em SVG** (ou PNG/WebP `@2x` com `>= 400px` e fundo transparente) para as **5 marcas**: Total Ventures, Total Andaimes, AI SENSE®, MultiRoll e CADH — em versão monocromática branca caso a V3/V4 seja aprovada. | Design / Assets | `P1 Alta` | `Aguardando Cliente` | Receber kit de marca oficial em alta resolução; trocar o conteúdo interno de cada `.logo-slot` por `<img>` e remover a pasta duplicada `logomarcas/` antes do commit inicial. |
| **DT-02** | **Adicionar Favicon oficial** (`favicon.svg` + fallback `favicon.ico` / `apple-touch-icon.png`). | Identidade Visual | `P1 Alta` | `Aguardando Cliente` | Aguardar entrega da marca oficial da Total Ventures para substituir `<link rel="icon" href="data:,">` pelo ícone definitivo. |
| **DT-03** | **Publicar domínio raiz `totalventures.com.br` com HTTPS** e substituir/remover o `CNAME` legado `www → ghs.googlehosted.com.` preservando intactos os registros `MX` e `TXT` do Google Workspace. | Infra / DNS | `P0 Crítico` | `Aberto` | Definir versão aprovada (V1, V2, V3 ou V4), escolher hospedagem (GitHub Pages ou Cloudflare Pages) e executar o checklist em [DEPLOY.md](./DEPLOY.md). |
| **DT-04** | **Consolidar versão aprovada e remover protótipos não escolhidos antes do deploy definitivo** (`index-v2`, `index-v3`, `index-v4`). | Higiene de Código | `P1 Alta` | `Aguardando Cliente` | Após apresentação ao Eder, promover a versão aprovada para `index.html` (+ `styles.css` se separado) e remover ou arquivar em branch as demais versões. |
| **DT-05** | **Criar imagem Open Graph (`og:image`, `1200×630 px`)**, `robots.txt` e `sitemap.xml`. | SEO / Compartilhamento | `P2 Média` | `Aberto` | Após aprovação visual final, gerar banner simples com fundo `#002d70` e logo oficial para pré-visualização limpa no WhatsApp/LinkedIn. |
| **DT-06** | **Auditoria final Lighthouse & Cross-Browser** (Chrome, Edge, Safari/iOS, Firefox + navegação por teclado). | QA / Acessibilidade | `P2 Média` | `Aberto` | Executar após inserir as logos oficiais e publicar em HTTPS; meta: 95–100 em Performance, Accessibility, Best Practices e SEO. |
| **DT-07** | **Obter e validar empiricamente as URLs oficiais da AI SENSE® e da MultiRoll** (testando `raiz` e `www.` no navegador) e confirmar grafia oficial (`AI SENSE` vs `IA Sense`). | Conteúdo / QA | `P0 Crítico` | `Aguardando Cliente` | Na `index-v4.html` estão com âncoras provisórias (`#ai-sense` e `#multiroll`). Substituir pelas URLs oficiais com `target="_blank" rel="noopener noreferrer"` antes de publicar. |

---

## 2. Governança, Custódia e Arquitetura (Consultoria)

| ID | Item | Categoria | Prioridade | Status | Dependência / Próximo Passo |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **GOV-01** | **Inventário mínimo de ativos digitais e custódia do cliente** (Registro.br, Google Workspace, provedores de hospedagem atuais, domínios e vencimentos). | Governança / Risco | `P1 Alta` | `Aberto` | Como o proprietário não detém histórico técnico anterior, documentar quem controla cada acesso e garantir que contas-mestre fiquem sob custódia do cliente (evitando *vendor lock-in*). |
| **GOV-02** | **Padronizar estratégia Multi-repo sob GitHub Organization** (um repositório independente por site/contrato, ex.: `totalventures-portal`). | Arquitetura / Git | `P1 Alta` | `Aberto` | Definir se a Organization será criada no nome do cliente (recomendado para handover) ou da consultoria, e inicializar repositório com `README.md`, `.gitignore`, `DEPLOY.md` e este arquivo. |
| **GOV-03** | **Política de proteção de branch e revisão** (evitar push direto sem validação em produção quando o projeto crescer). | Engenharia / CI-CD | `P3 Baixa` | `Aberto` | Configurar branch protection na `main` e, se usar GitHub Pages ou evoluir o projeto, adicionar workflow de deploy via GitHub Actions. |

---

## 3. Oportunidades e Problemas Encontrados Fora do Escopo Atual

*Itens identificados durante o diagnóstico técnico que impactam empresas do grupo, mas pertencem a outros domínios/contratos. Excelentes para apresentar ao cliente como valor agregado da consultoria.*

| ID | Item | Empresa Afetada | Severidade | Status | Recomendação |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **EXT-01** | **Subdomínio `www.cadhonline.com.br` retorna `DNS_PROBE_FINISHED_NXDOMAIN`** enquanto `https://cadhonline.com.br/` funciona normalmente. | CADH Online | `P1 Alta` | `Fora do Escopo (Recomendação)` | Reportar ao responsável pelo domínio da CADH Online para criar o registro `CNAME` (ou `A`) de `www` com redirecionamento HTTP `301` para `https://cadhonline.com.br/`. Hoje clientes que digitam `www.` caem em página de erro. |

---

## 4. Histórico de Decisões Rápidas (Mini-ADR)

- **2026-11-30 — Arquitetura Multi-repo escolhida:** Cada site/sistema do Grupo Total Ventures terá seu próprio repositório independente para garantir isolamento de risco, conformidade com avaliações contratuais independentes da consultoria e facilidade de *handover* futuro ao cliente.
- **2026-11-30 — Zero frameworks na Single Page:** Optou-se por HTML5 + CSS3 puros (~35 KB totais) seguindo os princípios *KISS* e *YAGNI*, entregando máxima velocidade, zero custo de manutenção de dependências e fidelidade ao escopo solicitado pelo cliente.
- **2026-11-30 — Link do CADH Online ajustado para domínio raiz:** Alterado para `https://cadhonline.com.br/` (sem `www`) após validação empírica detectar `NXDOMAIN` no subdomínio `www`.
- **2026-12-01 — Expansão de escopo para 4 empresas do grupo (`index-v4.html`):** Incluídas `AI SENSE®` e `MultiRoll` ao lado de `Total Andaimes` e `CADH`, em layout grid 2×2 monocromático branco sem cards, preservando fundo/rodapé da V1 e interação hover da V3. URLs da AI SENSE e MultiRoll registradas como pendência crítica (`DT-07`).
