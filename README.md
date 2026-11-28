# WebXR Augmented Reality for Load Cubing and Guided Picking

Realidade aumentada no navegador para montar paletes e carregar caminhões. Sobre a imagem da câmera, o app mostra onde cada caixa deve ir e avisa quando um empilhamento não é permitido.

![Caçamba destacando que a caixa vermelha não pode ficar sobre a azul](docs/cacamba.png)

**Demonstração:** <https://empilha.karolayne.com>, no Chrome de um Android com ARCore. Funcionará enquanto durar o período de avaliação do trabalho (dezembro-2025).

## Funcionalidades

- **Cubagem de palete:** posicione um palete virtual sobre o real. O app escolhe a posição de cada caixa, mostra uma prévia antes do toque e calcula a ocupação do volume. Com **Escolher posição**, você mira onde quer a caixa, como na caçamba, e o app só confere se ela pode ficar ali.
- **Carga da caçamba:** mire onde quer colocar a caixa. Uma posição inválida fica amarela, junto com as caixas que impedem o empilhamento, e um aviso curto diz o motivo.
- **Caixas geradas na hora:** dimensões aleatórias, de 15 a 55 cm, com a cor definida pelo volume.
- **Área estável:** o palete e a caçamba ficam presos ao mundo real por hit test e âncoras WebXR.
- **Modo de simulação:** sem AR, o app roda no navegador do computador, com o mouse no lugar da câmera.

## Regras de empilhamento

| Cor | Volume | Pode ficar sobre |
|---|---|---|
| Vermelha | mais de 50 L | vermelha |
| Verde | de 25 L a 50 L | verde ou vermelha |
| Azul | até 25 L | qualquer cor |

A caixa também precisa caber na área, respeitar a altura máxima e ter pelo menos 70% da base apoiada.

## Como rodar

No celular, abra a demonstração, toque em **INICIAR AR** e aponte para o chão ou uma mesa até aparecer o anel branco. As regras ficam no botão **?**.

No computador, sirva a pasta com qualquer servidor estático:

```bash
git clone https://github.com/KarolayneAmabile/cg-webxr-cubing-picking.git
cd cg-webxr-cubing-picking
python3 -m http.server 8000
```

Abra <http://localhost:8000>, clique no chão para posicionar a área e arraste para girar a vista; R gira a caixa, N gera outra e P alterna, no palete, entre a sugestão e escolher a posição. Para usar o AR do celular com a versão local, rode `adb reverse tcp:8000 tcp:8000` com o celular ligado por USB e abra `localhost:8000` no Chrome dele.

## Como funciona

![Palete com caixas empilhadas pela cubagem automática](docs/palete.png)

O piso de cada área é um mapa de alturas em células de 5 cm, que guarda a altura de cada pilha e qual caixa está no topo. Com ele, o app sabe em qualquer ponto onde a caixa pousaria e o que ficaria embaixo dela. No palete, a busca testa todas as posições e as duas orientações e escolhe a mais baixa e mais ao fundo. Em 300 paletes simulados, a ocupação mediana foi de 59%, e cada busca leva cerca de 0,24 ms. Na caçamba, o raio do centro da tela percorre o mapa até tocar o topo de uma pilha ou o piso.

Feito com [Three.js](https://threejs.org) r134 e a WebXR Device API (`immersive-ar` com hit test, âncoras e DOM overlay), em JavaScript puro, sem etapa de build. Todos os modelos (palete, caçamba e caixas) são gerados por código.

```
js/main.js        cena, sessão WebXR, hit test e os dois modos
js/container.js   mapa de alturas, validação e busca de posição
js/boxes.js       geração das caixas, cores e regra de empilhamento
js/models.js      palete, caçamba e caixas
```

O enunciado do trabalho está em [`especificacao.txt`](especificacao.txt). Ele não definia os limites de volume nem o tipo de marcador da caçamba. Por isso foram escolhidos 50 L e 25 L, que deixam as três cores com frequência parecida, e a caçamba é fixada por hit test.

## Licença

[MIT](LICENSE). O Three.js, o `ARButton.js` e o `OrbitControls.js`, em `lib/`, também são MIT. No `ARButton.js`, os textos foram traduzidos.

---

## Autoria

Este projeto foi desenvolvido para a disciplina de Computação Gráfica do curso de Bacharelado em Ciência da Computação do Instituto Federal de Educação, Ciência e Tecnologia de Goiás - Câmpus Anápolis. Projeto idealizado pelo Prof. Me. [Alessandro Rodrigues e Silva](https://www.escavador.com/sobre/4512567/alessandro-rodrigues-e-silva) e desenvolvido por [Karolayne Amábile Brito Borges](https://github.com/KarolayneAmabile).
