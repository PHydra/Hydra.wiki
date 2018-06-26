O protocolo de testes do Hydra está dividido em três fases:

* Fase 1: Análises dos casos base;
* Fase 2: Análises paramétricas dos módulos matemáticos (KERNEL);
* Fase 3: Análises de eventos na interface gráfica (GUI).

# Fase 1: Análises dos Casos Base
Nesta primeira fase o plugin será testado com quatro casos reais. As profundidades das análises para cada um dos casos são apresentadas na figura 1. Estas profundidades foram escolhidas com base em três critérios: topo e base do sal, sapatas e rochas com elevada fluência (Taquidrita e Carnalita).

![Profundidades das analises](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/Casos%20Base/h_analises.png)

Figura 1: Profundidades das análises relacionandas a cada caso

# Fase 2: Análises Paramétricas dos módulos matemáticos (KERNEL)
Nesta fase será realizada uma analise paramétrica de cada um dos casos base com  o objetivo de testar as funcionalidades do software. Para isso, foram identificadas a relações que existem entre os itens do plugin. Estas relações estão divididas em 4 subgrupos: Revestimentos, Litologia-geopressões, Eventos e Análises.

O primeiro subgrupo é dos revestimentos, formado pelos itens: tubos, seção  transversal, cimentos e tubos e sapatas. A figura 2 apresenta as suposições realizadas para cada caso. 


![Revestimentos](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/KERNEL/Revestimentos.png)

Figura 2: Análises paramétricas dos revestimentos

O segundo subgrupo é das rochas e as geopressões, formado pelos itens: rochas, litologia e geopressões (figura 3)

![Litologia_geopressões](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/KERNEL/Rochas_Geopress%C3%B5es.png)

Figura 3: Análises paramétricas da litologia e as geopressões

O terceiro subgrupo é dos eventos, formado somente pelo item eventos (figura 4)

![Eventos](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/KERNEL/Eventos.png)

Figura 5: Análises paramétricas dos eventos

O quarto subgrupo é das análises, formado somente pelo item análises (figura 6)

![Analises](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/KERNEL/Analises.png)

Figura 6: Análises paramétricas das análises

Salienta-se que em cada caso será realizada uma unica analise, desta forma evitam-se testes muito extensos. Alem disso, para cada caso analisado o restante das condições iniciais serão mantidas conforme foram especificadas no correspondente caso base. Dessa forma no total teremos 16 análises/caso base num total de 64 (16*4) analises simuladas. As profundidades destas análises são apresentadas na figura 7.

![h das analises](https://github.com/PHydra/Hydra/blob/master/Figuras/Protocolo%20de%20Testes/KERNEL/h_analises.png)

Figura 7: Profundidades das analises

# Fase 3: Análises de eventos na interface gráfica (GUI)
Nesta fase será testada a interface gráfica. Os testes estão divididos em dois grandes grupos: Testes relacionados aos eventos dos botões e testes relacionados à comunicação de dados na interface.

## Fase 3.1: Testes Relacionados aos Eventos dos Botões
A interface gráfica possui 18 diferentes tipos de botões: Adicionar, Remover, Grau, ajuda, Arquivo(.Csv), Novo, Editar, Copiar, Deletar, Submeter, Resultados, Salvar, Carregar, Fechar Janela, Abrir Janela, OK, Continuar e Cancelar.
O objetivo é testar individualmente os eventos de cada uma dos botões, dentro de cada um dos itens do plugin. Estes eventos são classificados de 12 formas diferentes:
 1. Adicionar ou remover uma linha
 2. Adicionar um arquivo .csv
 3. Criar um Novo elemento
 4. Editar um elemento 
 5. Copiar um elemento
 6. Deletar um elemento
 7. Submeter uma analise para simulação
 8. Resultados (carregar arquivo .odb)
 9. Salvar um arquivo .hy ou .cae
 10. Carregar um arquivo .hy ou .cae
 11. Fechar ou abrir a janela
 12. Ok, continuar e Cancelar

Para realizar este teste 

