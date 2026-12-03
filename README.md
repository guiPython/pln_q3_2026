# Análise de notícias e relatórios financeiros com RAG

Projeto da disciplina de Processamento de Linguagem Natural da UFABC, turma 2026-Q3. O notebook consulta notícias e relatórios financeiros associados a um ticker e recupera trechos relevantes para analisar uma pergunta sobre o ativo.

## Notebook

Abra [`Projeto_PLN_RAG_Noticias_Financeiras.ipynb`](./Projeto_PLN_RAG_Noticias_Financeiras.ipynb) no Google Colab.

## Fluxo de análise

1. **Definição da consulta.** O notebook usa o ticker do ativo e uma pergunta em linguagem natural. Por exemplo, `ITUB4` identifica a ação preferencial do Itaú Unibanco.
2. **Recuperação de notícias.** A consulta é executada no índice `vector_store`. Os trechos encontrados ficam em `news_matches`.
3. **Recuperação de relatórios.** A mesma consulta é executada no índice `report_store`. Os trechos encontrados ficam em `report_matches`.
4. **Análise e validação de evidências.** Esta etapa trata das evidências recuperadas das duas bases para a análise da pergunta.
5. **Consulta interativa.** Se a célula `abrir_perguntas_rag` foi adicionada ao final, é possível repetir a consulta pela caixa de texto e pelo botão **Perguntar**.

## Como os trechos são recuperados

A função `retrieve_asset(store, ticker, query, top_k=6)` usa o campo `ticker` dos metadados para restringir a busca ao ativo selecionado. Em seguida, recupera até seis trechos por índice com a configuração padrão. Notícias e relatórios são consultados separadamente:

```python
news_matches = retrieve_asset(vector_store, ticker, query)
report_matches = retrieve_asset(report_store, ticker, query)
```

## Como executar

1. Abra o notebook no Colab e execute as células em ordem até que `vector_store`, `report_store` e `retrieve_asset` estejam disponíveis.
2. Execute as células de análise com o ticker e a pergunta que deseja investigar.
3. Se a célula interativa estiver presente, execute-a uma vez. Depois, edite o ticker e a pergunta e clique em **Perguntar** para cada nova consulta.

Na interface interativa, a chamada abaixo exibe os trechos recuperados das duas bases:

```python
abrir_perguntas_rag(vector_store, report_store)
```

Se houver um modelo de chat compatível configurado no notebook, passe-o como `modelo`. Nesse modo, a interface também gera uma resposta baseada nos trechos numerados. No exemplo, `llm` representa a variável que contém o modelo:

```python
abrir_perguntas_rag(vector_store, report_store, modelo=llm)
```

## Exemplo de consulta

**Ticker** `ITUB4`  
**Pergunta** O que aconteceu com ITUB4, do Itaú Unibanco, nos últimos 30 dias?

Na interface interativa, a expressão “últimos 30 dias” é convertida em um intervalo explícito no fuso de São Paulo. O intervalo entra no texto da consulta. Como o filtro do índice é por ticker, os trechos retornados podem incluir documentos de outras datas.

## Cobertura dos resultados

As respostas dependem do conteúdo e da atualidade dos índices. Uma pergunta sobre o último mês exige documentos que cubram o período. Uma pergunta sobre variação da cotação também exige evidências com preços e datas suficientes para calcular essa variação.