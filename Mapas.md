# Mapas

Ajuda a responder três perguntas sobre waystones: **posso fazer?**, **vale a pena?** e **como achar vários no stash?**

As abas são **Meus critérios**, **RegEx**, **Perfis & builds**, **Histórico** e **Ajustes**. Os perfis de **Build** e de **Farm** ativos aparecem no topo de Meus critérios e de RegEx e mudam a avaliação.

## Meus critérios

![Meus critérios](images/mapas-criterios.jpg)

- **Modificadores perigosos:** até 3 caveiras por modificador (quanto mais caveiras, pior para a sua build).
- **Modificadores desejados:** até 3 estrelas por modificador, com valores mínimos opcionais (raridade, quantidade, pack size).
- **+ Adicionar** escolhe um modificador; o **Catálogo completo** lista todos, com filtros e busca.
- O que você não configurar fica neutro.

## RegEx

![Busca rápida](images/mapas-busca.jpg)

Gera a busca para o stash com dois critérios independentes, lado a lado:

- **Excluir mapas perigosos:** esconde waystones com modificadores a partir de 1, 2 ou 3 caveiras.
- **Encontrar mapas interessantes:** mostra waystones com modificadores desejados a partir de 1, 2 ou 3 estrelas, com "pelo menos um" ou "todos".

O quadro **O que sua busca vai encontrar** explica o resultado. **Detalhes da Regex** mostra o texto gerado. Depois é só **Copiar** e colar no stash com Ctrl+F → Ctrl+V.

## Histórico

![Histórico](images/mapas-historico.jpg)

Lista de mapas e chefes. O Guia registra sozinho o tempo e as mortes de cada passada, lido do `Client.txt` (nada é lido da tela).

## Perfis & builds

Estratégias de farm prontas (Currency, Gold, Experience, Essence, Strongbox) e os perfis de build e de farm: escolha o ativo, crie um novo (**+ Novo**), exporte, importe ou apague.

## Ajustes

As opções do overlay do waystone (mostrar ao copiar, modo compacto, esconder modificadores neutros) e os atalhos do item.

## Painel do waystone no jogo

Passe o mouse num waystone e use a [omnikey](Item-info-e-omnikey): o painel mostra os números do mapa e um veredito em quatro categorias (**Bom**, **Risco baixo**, **médio** ou **alto**), com os pontos de atenção e os modificadores desejados primeiro.
