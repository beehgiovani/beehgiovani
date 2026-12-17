# Entregas: por que guardar o histórico além do status

No [FarmaDelivery](https://github.com/beehgiovani/FarmaDelivery), painel, Android e PWA precisam mostrar a mesma entrega sem perder o contexto da operação. O status responde onde ela está agora. O histórico permite entender o que aconteceu até chegar ali, como uma atribuição ou uma ocorrência no trajeto.

### Um caso para testar

Simule a conexão caindo após o servidor aceitar a conclusão, mas antes de o aplicativo receber a confirmação. Ao voltar à rede, o cliente pode repetir o envio. Um bom resultado é confirmar a mesma conclusão sem registrar o evento duas vezes. Também vale conferir se uma atualização atrasada consegue fazer a entrega “voltar” para um estado anterior.

### O que fica fora do histórico

Para explicar uma transição, normalmente bastam a entrega, o tipo de evento, o horário e uma referência ao responsável. Telefone, endereço completo e foto do comprovante não precisam ser copiados para logs técnicos.

O FarmaDelivery é um MVP técnico. Esses cenários são critérios de validação, não um relato de operação comercial.
