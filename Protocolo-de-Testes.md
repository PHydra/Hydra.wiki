O protocolo de testes do Hydra está dividido em três fases:

* Fase 1: Analises dos casos base;
* Fase 2: Analises paramétricas dos módulos matemáticos (KERNEL);
* Fase 3: Analises de eventos na interface gráfica (GUI).

# Fase 1: Analises dos Casos Base
Nesta primeira fase o plugin será testado com quatro casos reais. As profundidades das analises para cada um dos casos são apresentadas na figura 1. Estas profundidades foram escolhidas com base em três critérios: topo e base do sal, sapatas e rochas com elevada fluência (Taquidrita e Carnalita).

![Profundidades das analises](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/Casos%20Base/h_analises.png)

Figura 1: Profundidades das analises relacionandas a cada caso

# Fase 2: Analises Parametricas dos modulos matematicos (KERNEL)
Nesta fase sera realizada uma analise parametrica de cada um dos casos base. Para isso, foram identificadas a relações que existem entre os itens do plugin. Estas relações estão divididas em 4 subgrupos: Revestimentos, Litologia-geopressões, Eventos e Analises. 

O primeiro subgrupo é dos revestimentos, formado pelos itens: tubos, seção  transversal, cimentos e tubos e sapatas. A figura 2 apresenta as suposições realizadas para cada caso. 


![Revestimentos](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/KERNEL/Revestimentos.png)

Figura 2: Analises parametricas dos revestimentos

O segundo subgrupo é das rochas e as geopressões, formado pelos itens: rochas, litologia e geopressões (figura 3)

![Litologia_geopressões](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/KERNEL/Rochas_Geopress%C3%B5es.png)

Figura 3: Analises parametricas da litologia e as geopressões

O terceiro subgrupo é dos eventos, formado somente pelo item eventos (figura 4)

![Eventos](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/KERNEL/Eventos.png)

Figura 5: Analises parametricas dos eventos

O quarto subgrupo é das analises, formado somente pelo item analises (figura 6)

![Analises](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/KERNEL/Analises.png)

Figura 6: Analises parametricas das analises

Salienta-se que em cada caso será realizada um unica analise, desta forma se evitam-se testes muito extensos. Alem disso, para cada caso analisado o restante das condições iniciais serão mantidas conforme foram especificadas no caso base. Dessa forma no total teremos 16 analises para cada caso base. As profundidades destas analises são apresentadas na figura 7.