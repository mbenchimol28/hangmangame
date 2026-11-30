# Jogo da Forca em Python

Jogo da forca para o terminal. As palavras não vêm de uma lista escrita à mão: elas saem do corpus `mac_morpho` do NLTK, e a dica de categoria (por exemplo "canino" ou "fruta") vem da WordNet.

## Como funciona

- A classe `Hangman` guarda a palavra secreta, as letras certas, as erradas e o estado da partida.
- `get_random_word_and_hint()` sorteia palavras com mais de 4 letras, só com letras, e busca na WordNet o hiperônimo da primeira definição. Por exemplo, a WordNet registra que *cachorro* é um tipo de *canino*, então a dica é "canino".
- Você tem 6 erros. O desenho da forca cresce a cada erro.

## Pré-requisitos

- Python 3.7 ou superior
- NLTK

## Instalação

```bash
git clone https://github.com/mbenchimol28/hangmangame.git
cd hangmangame

python -m venv venv
venv\Scripts\activate      # Linux/macOS: source venv/bin/activate

pip install nltk
python -c "import nltk; nltk.download('mac_morpho'); nltk.download('wordnet'); nltk.download('omw-1.4')"
```

Os três pacotes são baixados uma única vez. Se algum estiver faltando, o jogo mostra os comandos para instalá-lo e encerra.

## Jogar

```bash
python "# Hangman Game (Jogo da Forca).py"
```

O nome do arquivo começa com `#`, por isso use aspas no comando.

## Licença

Distribuído sob a [licença MIT](LICENSE).
