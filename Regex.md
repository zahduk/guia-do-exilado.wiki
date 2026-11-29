# Regex

Gera buscas para o campo de pesquisa do jogo (vendedor, stash). Tudo é copiado para a área de transferência; no jogo, **Ctrl+F → Ctrl+V**. O limite do jogo é de **250 caracteres**.

## Criar Regex

![Criar Regex](images/regex-criar.png)

Três colunas, cada uma com a **própria barra de rolagem**: **Equipamentos**, **Modificadores** (com campo de busca) e **Resumo da busca**, com a regex gerada.

- Cobre armaduras, mão secundária, armas de uma e duas mãos e acessórios.
- O equipamento escolhido destaca os modificadores mais úteis (botas destacam velocidade de movimento).
- Dá para filtrar por defesa da base, raridade, nível do item, nível exigido e modificadores (resistências, vida, dano adicional, +nível de habilidades, atributos).
- **Copiar Regex** copia na hora (o botão mostra "Copiado").
- **Salvar Regex** guarda em Meus RegEx com o nome digitado (ou um nome sugerido, também com Enter); a **estrela** salva já como favorito do menu F6. Salvar não limpa a seleção.

## Biblioteca

![Biblioteca](images/regex-biblioteca.png)

Lista de buscas prontas (**Favoritos**, **Todos**, **Essenciais** e **Armas**) e, à direita, os detalhes da selecionada: equipamento, modificadores e a regex com o contador de 250 caracteres. **Copiar** leva para o jogo e **Personalizar** abre o construtor já preenchido. A estrela favorita a busca para o menu F6.

Há buscas para botas, resistências, vida, dano adicional, velocidade de ataque e conjuração, +nível de habilidades e uma para cada tipo de arma (Dagger, Sword, Axe, Trap, Bow e outras).

## Meus RegEx

![Meus RegEx](images/regex-meus.png)

Suas buscas salvas: **Acesso rápido** (as favoritas, na ordem do menu F6; arraste ou use ▲▼ para reordenar) e **Demais buscas**. Há busca, filtro por categoria, exportar e importar coleções e **Nova string**.

## Menu rápido (F6)

![Menu rápido](images/regex-menu-rapido.jpg)

Perto de um vendedor, aperte **F6**: aparece um menu com as favoritas. Escolha com o mouse, setas + Enter ou os números **1–9**. A busca é copiada e colada no campo de busca do vendedor (dá para desligar a colagem automática). Uma busca com mais de uma variação abre um submenu.

## Ajustes

![Ajustes do Regex](images/regex-ajustes.jpg)

A tecla do menu, mostrar só favoritas, fechar depois de escolher, lembrar a última opção e colar no campo de busca.
