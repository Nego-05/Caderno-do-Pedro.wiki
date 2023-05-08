# Caderno Python
Este é o exemplo de código em python

``print("Olá Mundo")``

No sistema operacional Windows o interpretador Python deverá ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

python --version 

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digitar python:

`python`

Para sair do prompt do python digitar:

`exit()`

Identação no python(TAB) significa um bloco de código, em outras linguagens de programação usa-se {} em python usa-se a identação(TAB)

## 2 - Exercicios de programação 

1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números. 
Resposta: https://github.com/Nego-05/Caderno-do-Pedro/blob/main/3multiplicador.py

2 - Faça um programa que pergunte ao usuario sua idade, o programa responde se ele é de maior ou menor de idade.
Resposta: https://github.com/Nego-05/Caderno-do-Pedro/blob/main/4idade.py

## 3 - Game RENPY
Questões:

3.1 - O que é RENPY?

R: É um aplicativo que você pode criar usando sua criatividade usando imagens, falas entre personagens e etc.

3.2 - Como Fazemos para instalar e criar um novo jogo no RENPY?

R: Abra o Ren'Py, clique em "+ Create New Project"; Em seguida, coloque o nome do projeto e aperte Enter; Escolha "English" e clique em Continue; Irá abrir um painel pra você escolher como você deseja a interface da sua VN; Ao se decidir, clique novamente em Continue.

3.3 - Qual o comando para criar um novo personagem?

R: define b = Character

3.4 - Como exibir a fala do personagem?

R: # These display lines of dialogue. b "voce acabou de criar um jogo"

## 4 - Menu interativo RENPY
4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R: 
                                             
menu:

    "Já ouvi sim!":
        jump sim

    "Não, nunca ouvi.":
        jump não

label sim:

    m "Vou para sala do hokage agora"

    jump marry

label não:

    m "Vou para a sala dos uchihas "

    jump marry

label marry:

    "And so, we become a visual novel creating duo."

## 5 - Exercícios Python
5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].

R: 'nome=input("Qual seu nome?")'
'print('Seja bem vindo'+nome)'

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

C = 5 * ((F-32) / 9). 

`f=input("Qual a temperatura em graus Fahrenheit? ")`

`x=float(f)`

`print(x)`

`c = 5 * ((x-32) / 9)`

`print(c)`

5.3 - Faça um programa que peça para o usuario digitar uma letra e verifique se a letra é vogal ou consoante
