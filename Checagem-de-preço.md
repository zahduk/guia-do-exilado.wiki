# Checagem de preço

Passe o mouse sobre um item no jogo e aperte:

- **Ctrl+D**: a janela fecha sozinha ao afastar o mouse (segure Ctrl para mantê-la);
- **Ctrl+Alt+D**: a janela fica aberta até Esc, ao clicar no × ou fora dela.

As teclas se trocam em **Configurações → Preço**.

## Como funciona

![Checagem de preço](images/preco.png)

O app copia o item, monta os filtros (pseudo-mods de resistência e vida marcados, os demais desmarcados, como no Exiled Exchange 2) e consulta o site de trade da GGG. Moedas e fragmentos usam o mercado de câmbio e o poe.ninja. A janela abre ao lado do painel do jogo, sem tirar o foco.

## Filtros

- **Raridade**, **nível do item**, **qualidade**, **soquetes**, **nível exigido**, nível da gema e tier do waystone, com **mínimo e máximo**. Clique no nome para ligar/desligar; mexa nos números com a roda do mouse (de 1 em 1; Shift de 10 em 10), arrastando o campo ou clicando para digitar.
- **Sem espelhados**, **sem santificados**, **anunciado há** (data), **preço em** (moeda) e o tipo de anúncio.
- Cada modificador tem caixa de marcar e mín/máx, com o tier (T1, T2...).

## Recursos

- **Prévia do item:** passe o mouse no olhinho de um anúncio para ver o item ao lado (imagem, propriedades e modificadores).
- **DPS** das armas, tempo do anúncio em minutos, horas, dias e meses, e nome completo da conta ao passar o mouse.
- **Editor de runas:** simula runas, núcleos d'alma e ídolos nos soquetes vazios e busca itens assim.
- **Simular qualidade:** recalcula armadura, evasão, escudo de energia e dano físico para outra qualidade.
- **Anoint** ("Allocates") vira filtro; **únicos não identificados** mostram os nomes possíveis para escolher.
- **Estimativa para raros:** mediana e faixa dos anúncios mais baratos que batem com os filtros (calculada no próprio app; o item não é enviado a terceiros).
- Moedas: preço do poe.ninja, total da pilha, gráfico de 7 dias e itens de valor parecido.

Modelo: [Exiled Exchange 2](https://github.com/kvan7/Exiled-Exchange-2) (MIT); dados de runas derivados dele.

## Observações

- Se aparecer "Aguarde N s", é o limite de consultas da GGG; espere o tempo indicado.
- Clicar num campo de número para digitar pega o teclado; o foco volta ao jogo ao dar Enter.
