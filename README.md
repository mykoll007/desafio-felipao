# 🦸‍♂️ Desafio Classificador de Nível de Herói

Projeto desenvolvido como parte do bootcamp da **DIO (Digital Innovation One)**, com o objetivo de praticar conceitos fundamentais de **JavaScript**.

---

## 🎯 Objetivo do Desafio

Criar um sistema que classifica o nível de um herói com base na sua quantidade de experiência (XP), utilizando:

- Variáveis
- Operadores
- Estruturas de decisão
- Lógica de programação

Ao final, o sistema exibe a mensagem:

> **"O Herói de nome {nome} está no nível de {nível}"**

---

## 🧠 Regras de Classificação

| XP do Herói | Nível |
|------------|------|
| Menor que 1.000 | Ferro |
| 1.001 a 2.000 | Bronze |
| 2.001 a 5.000 | Prata |
| 5.001 a 7.000 | Ouro |
| 7.001 a 8.000 | Platina |
| 8.001 a 9.000 | Ascendente |
| 9.001 a 10.000 | Imortal |
| Maior ou igual a 10.001 | Radiante |

---

## 💻 Código Fonte (JavaScript)

```javascript
let nomeHeroi = "Artemis";
let xpHeroi = 7500;
let nivel = "";

if (xpHeroi < 1000) {
    nivel = "Ferro";
} else if (xpHeroi <= 2000) {
    nivel = "Bronze";
} else if (xpHeroi <= 5000) {
    nivel = "Prata";
} else if (xpHeroi <= 7000) {
    nivel = "Ouro";
} else if (xpHeroi <= 8000) {
    nivel = "Platina";
} else if (xpHeroi <= 9000) {
    nivel = "Ascendente";
} else if (xpHeroi <= 10000) {
    nivel = "Imortal";
} else {
    nivel = "Radiante";
}

console.log(`O Herói de nome ${nomeHeroi} está no nível de ${nivel}`);

📤 Exemplo de Saída
O Herói de nome Artemis está no nível de Platina

🚀 Tecnologias Utilizadas

JavaScript

Node.js (opcional para execução local)

📚 Aprendizados

Uso de estruturas condicionais (if / else)

Organização de lógica de classificação

Boas práticas de código

Publicação de projetos no GitHub

👨‍💻 Autor

Projeto desenvolvido por Mykoll
Bootcamp DIO

⭐ Dica

Se você gostou deste projeto, não esqueça de deixar uma ⭐ no repositório!

