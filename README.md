# Desafio 01 — Jogo das tentativas
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Jogo das tentativas 



Você deve gerar um número aleatório e comparar com a resposta vinda do usuário. Caso seja o mesmo número o usuário ganha 10 pontos, caso seja número diferente o programa deve comparar para saber se o número está 1 acima ou 1 abaixo do número sorteado, caso positivo o usuário ganha 5 pontos, caso negativo o usuário apenas perde. No fim deverá ser exibida a pontuação do usuário. Tudo via console.
Entrega Mínima: Sistema sorteia o número e realiza todas as comparações, no final ele exibe a pontuação correta
Entrega Média: O sistema permite jogar mais de uma vez e soma todas as pontuações.
Entrega Máxima: O sistema permite adicionar nível de dificuldade de alguma forma e exibe, além da pontuação, os números que o usuário errou e acertou.

## O que pratiquei aqui
- Número aleatório (`Random`) comparado com o palpite do usuário
- Pontuação por proximidade do palpite, com laço de tentativas
- Entrada de dados com `Scanner`

## Stack
- Java · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: abra a pasta no IntelliJ e rode `src/JogoDasTentativas.java`.

## Por onde começar a ler
- [`src/JogoDasTentativas.java`](src/JogoDasTentativas.java) — o jogo

## O que eu faria diferente hoje
- Separar a regra de pontuação em um método testável com JUnit 5.
- Validar entradas inválidas sem quebrar o programa.
