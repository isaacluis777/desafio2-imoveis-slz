# Análise Exploratória de Dados: Aluguel de Imóveis em São Luís - MA

## Autor
- Isaac Luis Campos Moreira

## 1. Base Escolhida
Utilizei a base `dados/imoveis_aluguel.csv` (328 registros originais e 320 após remoção de duplicados), contendo anúncios de locação em 8 bairros de São Luís (Apartamentos, Casas e Kitnets) com informações de quartos, área, mobília, aceitação de pets, aluguel e condomínio.

## 2. Perguntas Investigadas
1. **Quais bairros de São Luís são os mais caros?**
2. **Imóveis mobiliados têm aluguel significativamente mais caro?** *(Teste de Hipótese)*
3. **Imóveis que aceitam pet custam mais?** *(Teste de Hipótese)*
4. **Como o custo total (aluguel + condomínio) e o preço por m² variam por tipo de imóvel?**

## 3. Preparação dos Dados
- Remoção de **8 linhas duplicadas** (`drop_duplicates()`).
- Conversão da coluna `aluguel` de texto (`"R$ 4.570,00"`) para número (`float`).
- Padronização de categorias com grafias divergentes (`"Ponta da Areia"` -> `"Ponta d'Areia"`, `"Renascenca"` -> `"Renascença"`, `"sim"`/`"nao"` -> `"Sim"`/`"Não"`).
- Preenchimento de valores ausentes em `condominio` (`0.0` para Casas e mediana do grupo para Apartamentos/Kitnets) e em `area_m2` (mediana por tipo de imóvel).

## 4. Principais Conclusões e Teste de Hipótese
- **Ranking de Bairros:** Ponta d'Areia (mediana R$ 3.185,00), Calhau (R$ 3.095,00) e Renascença (R$ 2.760,00) são os bairros mais caros e de maior dispersão. Centro (R$ 1.150,00), Anil (R$ 1.300,00) e Cohab (R$ 1.350,00) são os mais econômicos.
- **Teste de Hipótese (Mobiliado vs. Não Mobiliado):** Testou-se a hipótese nula (H0) de igualdade entre as médias contra a hipótese alternativa (H1) de diferença significativa (nível de significância α = 0,05). Pelo Teste *t* de Welch, obteve-se **t = 3,4295 e valor-p = 0,0008**. Rejeita-se H0: imóveis mobiliados têm aluguel médio R$ 538,32 maior (R$ 2.479,67 contra R$ 1.941,35), diferença estatisticamente significativa.
- **Aceitação de Pets:** Obteve-se **t = 0,3259 e valor-p = 0,7448**, não rejeitando H0: aceitar pets não altera significativamente o valor do aluguel.
- **Custo Total e Preço por m²:** O condomínio faz com que Apartamentos tenham custo total mensal maior que Casas (valor-p = 0,0232), enquanto Kitnets têm o menor valor total, mas o maior preço médio por m² (R$ 35,88/m²).