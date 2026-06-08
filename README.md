# VÉRTICE · Inteligência Financeira

Plataforma de análise financeira para apresentar a clientes — receita, custos, despesas,
margens, KPIs, diagnóstico automático e recomendações. **Interativa** (filtros de período
que recalculam tudo) e **alimentada por planilha Excel**.

---

## 📁 Estrutura dos arquivos

```
Plataforma/
├── index.html              ← a plataforma (não precisa editar)
├── README.md               ← este guia
└── data/
    ├── financeiro.xlsx      ← receita, custos, despesas por mês (planilha principal)
    ├── financeiro.csv       ← alternativa em CSV
    ├── clientes.xlsx        ← faturamento por cliente/mês (compõe a receita)
    ├── comercial.xlsx       ← funil: visitas, leads, propostas, vendas (aba Comercial)
    └── config.json          ← nome do cliente exibido na tela
```

A plataforma tem **três abas**: **Financeiro**, **Clientes** e **Comercial**. Cada planilha alimenta uma parte:
- `financeiro.*` → KPIs financeiros, margens, despesas.
- `clientes.*` → "Receita por cliente", KPI de **prazo médio de recebimento** e a aba **Clientes** (portfólio: novos, retidos em alta/queda e perdidos vs. ano anterior; consulta de vendas por cliente).
- `comercial.*` → aba **Comercial** (funil de visitas e conversões).

**Planilha `clientes`** — colunas: `cliente ; segmento ; prazo_dias ; mes ; faturamento`
(uma linha por cliente por mês; `prazo_dias` é o prazo de recebimento daquele cliente).

**Planilha `comercial`** — colunas: `mes ; visitas ; leads ; propostas ; vendas ; investimento`
(uma linha por mês).

A plataforma lê, nesta ordem: `data/financeiro.xlsx` → `data/financeiro.csv`.
Ou seja: **basta manter sua planilha em `data/financeiro.xlsx`.**

---

## 📊 Formato da planilha

A planilha (`data/financeiro.xlsx`) precisa de uma aba com estas **4 colunas obrigatórias** (na 1ª linha):

| mes      | receita  | custos | despesas |
|----------|----------|--------|----------|
| 2025-01  | 820000   | 430000 | 238000   |
| 2025-02  | 860000   | 452000 | 250000   |

Regras:
- **mes**: `AAAA-MM` (ex.: `2025-01`) ou `01/2025`, ou uma data real do Excel — todos funcionam.
- **receita / custos / despesas**: valores em **reais** (pode usar formato brasileiro: `1.180.000,00`).
- O resto (lucro, margens, EBITDA, KPIs, diagnóstico) é **calculado automaticamente**.
- O nome das colunas é flexível: "faturamento" também é aceito no lugar de "receita".

### Colunas opcionais — detalhamento de despesas por categoria

Se quiser o gráfico **"Despesas por categoria"** com números reais, acrescente estas colunas
(em reais). Sem elas, o gráfico mostra um aviso em vez de inventar uma divisão:

| ... | pessoal | marketing | ocupacao | tecnologia | administrativo | logistica |
|-----|---------|-----------|----------|------------|----------------|-----------|
| ... | 99960   | 42840     | 33320    | 21420      | 19040          | 21420     |

- Preencha só as que tiver — o que faltar para o total de `despesas` aparece como **"Não classificado"**.
- Também dá para lançar essas categorias pelo formulário **Gerenciar dados → Lançar mês**.

Para mudar o **nome do cliente** que aparece na tela, edite `data/config.json`:
```json
{ "client": "Nome do Cliente Aqui", "compare": "yoy" }
```

---

## 🌐 Publicar para o cliente (GitHub Pages) — passo a passo

1. No GitHub, crie um repositório (ex.: `painel-cliente-lumen`) e **suba esta pasta** inteira
   (`index.html`, `README.md` e a pasta `data/`).
   - Pelo site: botão **Add file → Upload files** → arraste os arquivos → **Commit changes**.
2. No repositório, vá em **Settings → Pages**.
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
4. Em **Branch**, selecione **main** e a pasta **/(root)** → **Save**.
5. Aguarde ~1 minuto. O GitHub mostra o link público:
   `https://SEU-USUARIO.github.io/painel-cliente-lumen/`
6. **Envie esse link ao cliente.** Pronto — ele acessa direto pelo navegador.

> Dica: para deixar privado/personalizado, você pode usar um domínio próprio em Settings → Pages.

---

## 🔄 Atualizar os dados todo mês (e o cliente vê sozinho)

Quando fechar um novo mês:

**Opção A — pelo site do GitHub (sem instalar nada):**
1. Atualize sua planilha no Excel (adicione a linha do mês novo) e salve.
2. No repositório, entre na pasta `data/` → abra `financeiro.xlsx` → **botão de lixeira ou**
   **Add file → Upload files** e envie a versão nova (substitui a antiga) → **Commit changes**.
3. Em ~1 minuto o GitHub Pages republica. O cliente, ao **atualizar a página** (ou clicar no
   botão ↻ "Recarregar"), **já vê os números novos**. Não precisa mexer em mais nada.

**Opção B — com GitHub Desktop (mais prático no dia a dia):**
1. Instale o GitHub Desktop e clone o repositório para sua máquina.
2. A planilha `data/financeiro.xlsx` fica numa pasta no seu PC — edite no Excel normalmente.
3. No GitHub Desktop: **Commit** → **Push**. Site atualizado.

> É isto que torna a atualização "automática": **a única coisa que você faz é trocar a planilha.**
> A apresentação se recalcula sozinha a partir dela.

---

## ⚡ (Opcional) Atualização instantânea, sem GitHub — via Google Sheets

Se quiser editar a planilha e o cliente ver **sem precisar subir nada ao GitHub**:
1. Coloque os dados num **Google Sheets** (mesmas colunas).
2. No Sheets: **Arquivo → Compartilhar → Publicar na web → formato CSV → Publicar.** Copie o link.
3. Abra `index.html`, ache a linha `const REMOTE_CSV_URL='';` e cole o link entre as aspas.
4. Agora, sempre que editar o Google Sheets, o cliente vê a atualização ao recarregar
   (o Google leva alguns minutos para propagar).

---

## 🧪 Testar no seu computador

- **Duplo-clique no `index.html`** já abre e funciona — mas, por segurança do navegador, nesse
  modo ele mostra os **dados de exemplo** (não consegue ler a planilha via `file://`).
- Para testar **lendo a planilha de verdade**, rode um servidor local na pasta:
  ```
  npx serve
  ```
  e abra o endereço que aparecer (ex.: `http://localhost:3000`). No GitHub Pages isso é automático.

---

## 🔒 Observações

- Os dados ficam **na planilha do repositório** (fonte da verdade para o cliente).
- O painel "Gerenciar dados" dentro da plataforma serve para **lançar/editar/importar localmente**
  (prévia para você). Para publicar ao cliente, sempre atualize a planilha no repositório.
- Use o botão **Exportar PDF** para gerar uma versão para reunião/impressão.
