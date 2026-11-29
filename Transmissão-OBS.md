# Transmissão (OBS)

Mostra na live os overlays do Guia e o app aberto, **sem transmitir a tela inteira**. Tudo é desenhado ao vivo pelo próprio OBS, a partir dos mesmos dados do app: não há capturas de tela nem imagens, então pesa pouco para o jogo.

## Como configurar

1. Em **Configurações → Transmissão (OBS)**, ligue a integração.
2. No OBS, adicione uma fonte **Navegador** para cada overlay que quiser, colando o link correspondente:

| Link | Mostra | Tamanho sugerido |
| --- | --- | --- |
| **HUD** | Act Tracker | 440 × 300 |
| **Timer (alarmes)** | Alarmes ativos | ajuste conforme o cartão |
| **Notas fixas** | Notas fixadas no jogo | ajuste conforme o cartão |
| **App aberto** | O app, quando aberto por cima do jogo (segurando ESC) | 1320 × 822 |
| **Tela inteira** | Todos os overlays e o app numa fonte só | resolução da sua tela (pesa mais) |

3. Posicione e redimensione cada fonte na sua cena.
4. Para ficar bem liso, ajuste o **FPS** da fonte para 60 e marque **Desligar fonte quando não estiver visível**.

O fundo é transparente. Cada overlay só aparece enquanto estiver visível no jogo. O app só vai para a live quando é aberto por cima do jogo (ESC): abrir o app pela bandeja não aparece na transmissão.

## Segurança

O servidor é local (127.0.0.1) e protegido por uma chave: só mostra o que é do próprio Guia (nunca o jogo). **Não mostre os links na live.** Em **Gerar nova chave** você invalida os links antigos.
