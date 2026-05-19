# Mercado Imobiliário BH

Dashboard de análise e precificação de imóveis em Belo Horizonte, cruzando dados de anúncios (QuintoAndar e VivaReal) com registros reais de ITBI da prefeitura.

🔗 **[Ver dashboard em produção](https://imoveis-bh.netlify.app/)**

## O que é
- 10.017 imóveis anunciados em BH (2024-2025)
- Cruzamento com base ITBI da PBH (500k+ transações)
- Modelo XGBoost para precificação (R²=0.92, MAE=R$34k)
- Dashboard interativo com mapa, filtros e histórico ITBI por rua

## Pipeline
```
python pipeline.py
```

### Pré-requisitos manuais
1. Coletar imóveis: rodar VivaReal.py + scraper QuintoAndar → imoveis_merged.json
2. Baixar ITBI da prefeitura → pda_itbi_normalizado.csv

### Etapas automáticas
0. Gerar JSONs ITBI por bairro (~342 arquivos)
1. Normalizar bairros
2. Match ITBI por bairro + rua + área
3. Treinar modelos ML
4. Atualizar dashboard HTML

## Stack
- Python, XGBoost, scikit-learn, pandas
- HTML/CSS/JS puro (Leaflet, Chart.js)
- Hospedagem: Netlify
