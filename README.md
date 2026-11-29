# Mercado Imobiliário BH

Painel de análise do mercado imobiliário de Belo Horizonte. Ele compara o que os imóveis **pedem** nos anúncios com o que eles **valem de fato**, a partir das vendas registradas no ITBI da prefeitura.

🔗 🔗 **[Ver o dashboard em produção](https://imoveis-bh.netlify.app/v2.html)** · [versão clássica](https://imoveis-bh.netlify.app/)

## O que dá para fazer

- **Anúncios à venda:** cada anúncio do QuintoAndar em BH e Nova Lima é comparado com o valor estimado pelo modelo e classificado como barato, na faixa ou caro.
- **Vendas registradas no ITBI:** escolha um bairro e uma rua para ver todas as vendas desde 2008, com valor declarado, valor base da prefeitura, área, andar e o valor que o modelo estima para a unidade hoje.
- **Mercado:** R$/m² vendido, valor mediano, número de vendas e estoque de anúncios por bairro e por rua. Mostra a evolução em até 18 anos e a diferença entre o preço pedido e o preço vendido.
- **Calculadora:** estima o valor de uma unidade a partir do endereço, da área e do andar.

## Os dados

| Fonte | O que é | Volume |
|---|---|---|
| ITBI, Prefeitura de BH (dados abertos) | vendas registradas, com valor declarado e valor base da prefeitura | cerca de 410 mil transações, de 2008 a 2026 |
| QuintoAndar | anúncios de venda em BH e Nova Lima, coletados toda semana | cerca de 12 mil anúncios por coleta |

## Como funciona

- **Pipeline:** as camadas bronze, silver e gold ficam num lakehouse local com PySpark e Delta Lake, orquestrado pelo Airflow em Docker. A coleta dos anúncios roda toda semana, com regras de qualidade de dados em cada etapa.
- **Modelo de preço:** usa gradient boosting sobre o R$/m², com as vendas anteriores do mesmo prédio e da vizinhança. Vendas mais recentes pesam mais, com meia-vida de 3 anos. Cada estimativa vem com uma faixa provável e um nível de confiança.
- **Anúncio × prédio do ITBI:** o anúncio não informa o número do prédio. Ele é ligado ao prédio pela localização no mapa e pelo nome da rua. Numa conferência manual de 27 anúncios, 22 foram ligados ao prédio certo (81%).
- **Dashboard:** HTML e JavaScript estáticos, com Chart.js, hospedados no Netlify. O modelo roda no próprio navegador.

## Cuidados na leitura

- **Áreas diferentes:** a área do ITBI inclui as vagas de garagem, e a do anúncio é a privativa. Por isso o R$/m² pedido tende a sair acima do vendido.
- **Pedido × declarado:** os anúncios mostram o preço pedido, não o de fechamento. O ITBI mostra o valor declarado na transmissão.
- **Ágio dos anúncios:** "barato" e "caro" já descontam o ágio típico dos anúncios em relação ao valor de venda.

## Sobre este repositório

O código do pipeline ainda não é público. Este repositório guarda a descrição do projeto e o link de produção. O arquivo `bh_imoveis.html` é a primeira versão do dashboard, de 2025.
