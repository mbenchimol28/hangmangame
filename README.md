Jogo da Forca com Vocabulário Extenso e Dicas (Python)
Este é um projeto de um clássico Jogo da Forca desenvolvido em Python, usando os princípios de Programação Orientada a Objetos.

O diferencial do jogo é não depender de uma lista de palavras escrita à mão. Ele usa a biblioteca NLTK (Natural Language Toolkit) para acessar um vocabulário com milhares de palavras em português. Além disso, usa a WordNet para gerar dicas de categoria automaticamente, o que torna o jogo desafiador e justo.

Funcionalidades
Linguagem: totalmente em português do Brasil.

Paradigma: desenvolvido com POO. A lógica do jogo fica encapsulada na classe Hangman.

Vocabulário grande: usa o corpus mac_morpho do NLTK, com milhares de opções.

Dicas automáticas: usa a WordNet para gerar uma dica de categoria para cada palavra (por exemplo, "Fruta", "Animal" ou "Ferramenta").

Sem arquivos extras: não é preciso criar um arquivo de texto com palavras (palavras.txt).

Como colocar para funcionar
Para executar o projeto na sua máquina, siga os passos abaixo.

Pré-requisitos
Python 3.7 ou superior.

Guia de instalação
1. Clone o repositório

Primeiro, clone este repositório com o Git:

git clone https://github.com/mbenchimol28/hangmangame.git

Depois, entre na pasta do projeto:

cd hangmangame

2. (Opcional, mas recomendado) crie um ambiente virtual

Um ambiente virtual isola as dependências do projeto.

# Criar o ambiente
python -m venv venv

# Ativar o ambiente
# No Windows:
venv\Scripts\activate
# No macOS/Linux:
source venv/bin/activate

3. Instale a biblioteca NLTK

O projeto depende do NLTK. Instale com o pip:

pip install nltk

4. Baixe os pacotes do NLTK

Depois de instalar a biblioteca, baixe os pacotes de dados que o jogo usa (o corpus de palavras e a base da WordNet). Com o ambiente virtual ativado, se você criou um, rode:

python -c "import nltk; nltk.download('mac_morpho'); nltk.download('wordnet'); nltk.download('omw-1.4')"

Esse comando baixa e instala os três pacotes. Você só precisa fazer isso uma vez.

Como jogar
Com tudo instalado, execute o arquivo principal do jogo:

python nome_do_ficheiro.py

Troque nome_do_ficheiro.py pelo nome real do script, por exemplo jogo_forca.py.

Pronto. O jogo inicia no terminal.

Como o código funciona
Classe Hangman: guarda o estado do jogo, como a palavra secreta, as letras certas e erradas, e os métodos para chutar uma letra e verificar o fim da partida.

nltk.corpus.mac_morpho: fornece as palavras em português. O código filtra a lista para escolher apenas palavras adequadas (com mais de 4 letras e sem caracteres especiais).

nltk.corpus.wordnet: é uma base lexical. O código usa as relações de hiperônimos ("é um tipo de") para achar a categoria de uma palavra e usá-la como dica. Por exemplo, a WordNet registra que cachorro é um tipo de canino.
