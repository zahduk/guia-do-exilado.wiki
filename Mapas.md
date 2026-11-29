# Mapas

Ajuda a responder três perguntas sobre waystones: **posso fazer?**, **vale a pena?** e **como achar vários no stash?**

As abas são **Meus critérios**, **RegEx**, **Perfis**, **Histórico** e **Ajustes**. O **perfil de risco** e o **perfil de farm** ativos mudam a avaliação: escolha-os dentro de Meus critérios (um em cada coluna) e no topo de RegEx.

## Meus critérios

![Meus critérios](images/mapas-criterios.png)

- **Evitar modificadores:** até 3 caveiras por modificador (quanto mais caveiras, pior para a sua build).
- **Procurar modificadores:** até 3 estrelas por modificador, com valores mínimos opcionais (raridade, quantidade, pack size).
- **+ Adicionar** escolhe um modificador; o **Catálogo completo** lista todos, com filtros e busca.
- O que você não configurar fica neutro.

## RegEx

![RegEx dos mapas](images/mapas-busca.png)

Gera a busca para o stash com dois critérios independentes, lado a lado:

- **Evitar mapas:** esconde waystones com modificadores a partir de 1, 2 ou 3 caveiras.
- **Procurar mapas:** mostra waystones com modificadores procurados a partir de 1, 2 ou 3 estrelas, com "pelo menos um" ou "todos".

O quadro **Resumo da busca** explica o resultado. **Detalhes da Regex** mostra o texto gerado. Depois é só **Copiar** e colar no stash com Ctrl+F → Ctrl+V.

## Histórico

![Histórico](images/mapas-historico.jpg)

Lista de mapas e chefes. O Guia registra sozinho o tempo e as mortes de cada passada, lido do `Client.txt` (nada é lido da tela).

## Perfis

![Perfis](images/mapas-perfis.png)

Duas colunas: **Perfis de risco** (modificadores que você quer evitar com cada build) e **Perfis de farm** (os que você quer encontrar). Clique num perfil para ativá-lo; **+ Novo** cria outro. Embaixo, **Importar · Exportar · Gerenciar**; em Gerenciar dá para renomear e apagar. Depois de criados, a troca é feita pelos seletores de Meus critérios e de RegEx.

## Ajustes

As opções do overlay do waystone (mostrar ao copiar, modo compacto, esconder modificadores neutros) e os atalhos do item.

## Painel do waystone no jogo

Passe o mouse num waystone e use a [omnikey](Item-info-e-omnikey): o painel mostra os números do mapa e um veredito em quatro categorias (**Bom**, **Risco baixo**, **médio** ou **alto**), com os pontos de atenção e os modificadores procurados primeiro.
