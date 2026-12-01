# Mapa de Ativos Digitais — Grupo Total Ventures (`totalventures.com.br`)

Documento de governança e custódia técnica do portal institucional **Total Ventures**.
Seu objetivo é garantir que o cliente (**Grupo Total Ventures**) tenha **visibilidade total, autonomia e propriedade** sobre domínio, DNS, código-fonte, hospedagem e serviços vinculados — evitando perda de histórico em futuras manutenções.

- **Última atualização:** 2026-12-01
- **Responsável técnico (Consultoria):** `[Seu Nome / Nome da Consultoria]`
- **Contato do cliente:** Eder (`[e-mail / telefone]`)
- **Status do ambiente:** Em validação (Homologação)

> **Segurança:** Este documento **nunca** deve conter senhas, tokens ou chaves privadas. Ele registra apenas *onde* cada ativo está, *quem* detém a titularidade e *como* acessá-lo com segurança.

---

## 1. Visão Geral dos Ativos Principais

| Ativo | Onde está / Provedor | Identificador / URL | Titular / Custódia | Custo Recorrente | Observações |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Domínio Principal** | Registro.br | `totalventures.com.br` | `[Razão Social / CNPJ do Cliente]` | Anual (Registro.br) | Ativo — validade atual até **15/01/2027**. |
| **Gestão de DNS** | Servidores DNS do Registro.br | Zona `totalventures.com.br` | `[Conta Registro.br do Cliente]` | Incluso no domínio | Zona contém registros críticos de e-mail (`MX`) e verificação (`TXT`). |
| **Código-Fonte (Repositório)** | GitHub | `https://github.com/<owner>/totalventures-portal` | `[GitHub Org do Cliente ou Consultoria c/ transferência]` | Gratuito (repo público) | Arquitetura **Multi-repo**: repositório exclusivo do portal institucional. |
| **Hospedagem Web** | GitHub Pages | Homologação: `https://<owner>.github.io/totalventures-portal/`<br>Produção: `https://totalventures.com.br/` | Vinculado ao repositório GitHub acima | Gratuito | Site estático puro (HTML5/CSS3), sem banco de dados ou servidor dedicado. |
| **Certificado SSL / HTTPS** | Let's Encrypt (via GitHub Pages) | `totalventures.com.br` e `www.totalventures.com.br` | Renovação automática pelo GitHub Pages | Gratuito | Ativar opção **Enforce HTTPS** após propagação do DNS. |
| **E-mail Corporativo** | Google Workspace | `*@totalventures.com.br` | `[Administrador Google Workspace do Cliente]` | Conforme contrato Google | **Ativo crítico:** depende dos registros `MX` e `TXT` na zona DNS. |

---

## 2. Configuração da Zona DNS (`totalventures.com.br`)

Registro completo da configuração prevista no **Registro.br** após a entrada em produção:

| Tipo | Host / Nome | Valor / Destino | Prioridade | Finalidade | Regra de Manutenção |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `MX` | `@` (raiz) | `smtp.google.com` | `1` | E-mail corporativo (Google Workspace) | **NÃO ALTERAR** |
| `MX` | `@` (raiz) | `moqeg465c6z7zqpijxlomrzwp3e2yuzxhmewb7b3ttupzowrslna.mx-verification.google.com.` | `15` | Verificação MX Google | **NÃO ALTERAR** |
| `TXT` | `@` (raiz) | `"google-site-verification=0ZWx0YCZk_PEaePoBqbhTjn4J5OebdGsc603oo6-ww8"` | — | Verificação de propriedade Google | **NÃO ALTERAR** |
| `A` | `@` (raiz) | `185.199.108.153` | — | Apontamento web (GitHub Pages) | Adicionado na Fase B |
| `A` | `@` (raiz) | `185.199.109.153` | — | Apontamento web (GitHub Pages) | Adicionado na Fase B |
| `A` | `@` (raiz) | `185.199.110.153` | — | Apontamento web (GitHub Pages) | Adicionado na Fase B |
| `A` | `@` (raiz) | `185.199.111.153` | — | Apontamento web (GitHub Pages) | Adicionado na Fase B |
| `CNAME` | `www` | `<owner>.github.io.` | — | Subdomínio `www` → GitHub Pages | Substitui o legado `ghs.googlehosted.com.` (Google Sites fora do ar) |

---

## 3. Empresas e Links Integrados ao Portal

| Empresa / Marca | URL de Destino Configurada | Status do Link | Logo Oficial (SVG / Alta Res.) | Observações Técnicas |
| :--- | :--- | :---: | :---: | :--- |
| **Total Andaimes** | `https://www.totalandaimes.com.br/` | Validado | Pendente (`DT-01`) | Funcionando normalmente. |
| **AI SENSE®** | `[A confirmar com o cliente]` | Pendente (`DT-07`) | Pendente (`DT-01`) | Confirmar grafia oficial (`AI SENSE®`) e testar domínio com e sem `www`. |
| **MultiRoll** | `[A confirmar com o cliente]` | Pendente (`DT-07`) | Pendente (`DT-01`) | Solicitar URL oficial e testar com e sem `www`. |
| **CADH** | `https://cadhonline.com.br/` | Validado (raiz) | Pendente (`DT-01`) | **Alerta (`EXT-01`):** `www.cadhonline.com.br` retorna `NXDOMAIN`; recomendado corrigir no DNS da CADH. |

---

## 4. Responsabilidades de Acesso e Procedimento de Handover

Para evitar que a empresa volte a perder a custódia de seus ativos digitais no futuro:

- [ ] **Titularidade do Domínio:** Confirmar que o ID de titular no Registro.br está vinculado ao CNPJ da empresa e a um e-mail corporativo sob controle da diretoria (nunca a um e-mail pessoal de ex-prestador).
- [ ] **Acesso Técnico Separado:** Configurar o contato técnico da consultoria no Registro.br (ou acesso temporário supervisionado) sem transferir a titularidade do domínio.
- [ ] **Custódia do Repositório GitHub:** Caso o repositório nasça sob a organização da consultoria, manter registrada a possibilidade de transferência integral (**Settings → Transfer ownership**) para uma GitHub Organization do Grupo Total Ventures ao término do contrato.
- [ ] **Cofre de Credenciais do Cliente:** Recomendar ao cliente guardar os acessos-mestre (Registro.br, Google Workspace, GitHub) em um gerenciador de senhas corporativo (ex.: Bitwarden / 1Password) com autenticação em dois fatores (2FA) ativa.
- [ ] **Documentação Vinculada:** Este mapa acompanha [GUIA-GITHUB-PAGES.md](./GUIA-GITHUB-PAGES.md) e [DEBITOS-TECNICOS.md](./DEBITOS-TECNICOS.md).
