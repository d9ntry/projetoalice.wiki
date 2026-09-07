# Tarefa Alice
**WIKI da tarefa no programa Alice 3**

*Storyboard feito pelo aluno Eric Kanomata*
<img width="1280" height="720" alt="5af41117-3cd7-4ef7-91b0-31d67fe1530f" src="https://github.com/user-attachments/assets/a0e6aac1-5a1a-4f5a-bff5-35c32fc3a98a" />

**Planejamento da Implementação**

*Personagens e Objetos Utilizados:*

*--Personagens--*

- Loki (new Loki())
- Troll (new Troll())

*--Objetos--*
- Barraca (new Tent())
- Nuvens:
  * this.cloud(new Cloud(CUMULUS))
  * this.cloud2(new Cloud(STRATUS))
  * this.cloud3(new Cloud(CUMULUS))
- Sol (new SunFace())
- Cogumelos:
  * this.mushroom(new Mushroom(TALL_RED)) 
  * this.mushroom2(new Mushroom(TALL_RED))
  * this.mushroom3(new Mushroom(TALL_RED))
  - *(Todos os cogumelos são iguais, apenas mudei o tamanho e posição deles.)*
- Tronco (new CedarTreeLog()):
  * *Tronco vinha em pé, apenas rotacionei ele para que ficasse deitado.*
 
**História / Lógica da Animação**

1. Os dois começam um do lado do outro. Loki dá a ideia de irem descansar na barraca e o Troll responde.
2. Os dois andam até a barraca (Troll vai primeiro e Loki vai depois).
3. Loki avista o tronco com os cogumelos e eles conversam.
4. A câmera move para o tronco para mostrar os cogumelos e depois volta a focar nos dois personagens.
5. Eles conversam mais uma vez e andam juntos até o tronco.
6. Os dois comem um cogumelo cada:
   * Usei o `getLeftWrist` para mover o pulso em direção ao cogumelo.
   * Depois direcionei o pulso e o cogumelo para a boca (`getMouth`).
   * Coloquei a opacidade do cogumelo em 0.0 para ele sumir.
7. Eles conversam uma última vez.
8. A câmera foca no sol, que vira 180 graus e revela o rosto, e o céu fica roxo.

**Arquivo do Projeto Alice**
* [Download do Arquivo do Projeto (.a3p)](https://github.com/d9ntry/projetoalice/raw/refs/heads/main/LucasOliveira_TarefaAlice.a3p)

**Vídeo Explicativo**
* [Assistir Vídeo no YouTube](https://www.youtube.com/watch?v=agjxOhnStbc)

*Feito por Lucas Oliveira (RA: 10736078)*