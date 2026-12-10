# Vértice Fintech — Dashboard de Acompanhamento de Mercado

Interface web responsiva para acompanhamento de ativos financeiros, índices de mercado, análise gráfica, alertas de preço e relatórios consolidados de carteira, desenvolvida a partir do protótipo de alta fidelidade no Figma.

## Telas Implementadas

* **Mercado (`dist/index.html`):** Visão geral do pregão com indicadores principais (IBOVESPA, IFIX e Dólar Comercial), gráfico intradiário vetorial e listagem de maiores altas e baixas.
* **Favoritos (`dist/pages/favoritos.html`):** Monitoramento personalizado de ativos com filtros por classe (Ações, FIIs, BDRs), barra de pesquisa e atalhos rápidos para gráficos e alertas.
* **Gráficos & Análise (`dist/pages/graficos.html`):** Análise detalhada por ativo com gráfico de cotação e volume, indicadores fundamentalistas/técnicos e comparativo contra benchmarks.
* **Alertas de Preço (`dist/pages/alertas.html`):** Gerenciamento de gatilhos automáticos de preço (ativos e disparados) e formulário de configuração de novos alertas.
* **Resumo Periódico (`dist/pages/resumo.html`):** Consolidação de rentabilidade por período, evolução comparada (Carteira vs. IBOV vs. CDI) e distribuição por classe de ativo.

## Tecnologias Utilizadas

* **HTML5 Semântico:** Estruturação acessível com `aside`, `nav`, `main`, `header`, `section` e `article`.
* **Tailwind CSS v4:** Estilização utilitária responsiva (*mobile-first*) com tokens de tema customizados (`@theme` em `src/input.css`) compilados via Tailwind CLI.
* **Font Awesome & SVG:** Iconografia consistente e gráficos vetoriais escaláveis sem perda de nitidez.
* **Git & GitHub Flow:** Versionamento organizado com branches dedicadas por funcionalidade (`feature/favoritos`, `feature/graficos`, `feature/alertas`, `feature/resumo`) integradas à `main`.

## Como Executar Localmente

1. Clone o repositório e instale as dependências de desenvolvimento:
   ```bash
   git clone [https://github.com/Gabriel-F/vertice-fintech.git](https://github.com/Gabriel-F/vertice-fintech.git)
   cd vertice-fintech
   npm install
