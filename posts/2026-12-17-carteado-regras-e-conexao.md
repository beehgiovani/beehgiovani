# Carteado BR: separar as regras da forma de jogar

No [Carteado BR](https://github.com/beehgiovani/CachetaBuraco), Cacheta, Buraco e Tranca compartilham um motor de regras. Jogar contra a máquina, na rede local ou numa sala online muda como a jogada chega. A validade de uma jogada continua sendo uma questão de regra.

### Dois testes que respondem a perguntas diferentes

No teste do motor, dá para montar uma mesa pequena com cartas conhecidas e verificar se uma jogada válida altera só o estado esperado. No teste online, vale interromper a conexão durante uma jogada e confirmar que, ao voltar, a mesa mostra de quem é o turno e quais ações foram aceitas, sem expor cartas de outro jogador.

Um teste de regra não comprova que a reconexão funciona em todos os aparelhos. Por isso, o motor pode ser validado separadamente enquanto o modo online segue em beta.
