# Batalha Naval (CLI)

Implementação clássica do jogo **Batalha Naval** executada via linha de comando (terminal), desenvolvida em Python com foco na aplicação prática de lógica de programação, estruturas de dados e organização de código.

## Objetivos de Aprendizado
Este projeto foi construído sem interface gráfica para priorizar o domínio das mecânicas internas de desenvolvimento:
* **Arquitetura Modular:** Separação de responsabilidades em módulos distintos (lógica do jogo, interface de texto, fluxo principal e persistência).
* **Programação Orientada a Objetos (POO):** Encapsulamento do estado e das regras do tabuleiro utilizando classes e métodos (`tabuleiro.py`).
* **Manipulação de Matrizes:** Geração dinâmica de tabuleiro 6x6, posicionamento aleatório sem sobreposição e validação de coordenadas (ex: `A1` a `F6`).
* **Persistência de Dados:** Leitura, ordenação e gravação de histórico de pontuações em arquivo de texto (`ranking.txt`).

## Mecânicas do Jogo
* **Tabuleiro 6x6** com geração aleatória de **5 navios** (1 posição) e **2 submarinos** (2 posições adjacentes, na horizontal ou vertical).
* **Feedback visual no terminal:**
  * `■` Posição não explorada
  * `_` Água (tiro errado)
  * `⌖` Embarcação parcialmente atingida (submarino)
  * `X` Embarcação totalmente afundada
* **Sistema de Ranking:** Registra o nome do jogador e ordena as melhores partidas pelo menor número de jogadas necessárias para vencer.

## Estrutura do Projeto
* `FrontEnd.py`: Controla o loop principal do jogo, entrada de coordenadas e fluxo de telas.
* `tabuleiro.py`: Contém a classe `Tabuleiro` e toda a regra de negócio (geração de frotas, validação de tiros e condição de vitória).
* `exibicao.py`: Responsável pela formatação visual do menu, tabuleiro e mensagens no terminal.
* `persistencia.py`: Gerencia a leitura e escrita das pontuações no arquivo `ranking.txt`.

## 🚀 Como Executar
1. Certifique-se de ter o **Python 3** instalado.
2. Clone o repositório:
   ```bash
   git clone [https://github.com/SarahBarrozoPerazolo/Batalha-narval.git](https://github.com/SarahBarrozoPerazolo/Batalha-narval.git)
