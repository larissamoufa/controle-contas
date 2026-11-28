# Controle de Contas - App de Análise de Faturas e Gastos

Aplicativo simples em Streamlit para:

- Analisar faturas em **PDF** e planilhas **Excel/CSV**
- Separar gastos automaticamente por categoria (Uber, Pix, padaria, supermercado, etc.)
- Somar valores por categoria e ver balanço mensal
- Controlar **gastos recorrentes** (Spotify, internet, água mineral, etc.)
- Montar lista de compras de supermercado e comparar preços (Big Mais, Atacadão, Mart Minas, Mercado Livre)

## Como rodar

```bash
pip install -r requirements.txt
streamlit run controle_contas.py
```

Dados salvos em controle_contas.db
