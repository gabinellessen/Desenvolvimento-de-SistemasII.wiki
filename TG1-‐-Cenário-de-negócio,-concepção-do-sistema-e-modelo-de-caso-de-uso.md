#  Cenário de Negócio:
   1. Site de venda de roupas crochê.
   2. Existem poucos sites de roupas crochê, poucos fabricantes tem conhecimento de sites e vendem apenas em lojas físicas. Devido a alta demanda desse tipo de roupa acabam perdendo muitas vendas.
   3. Site de venda de roupas crochê, com todas as ferramentas necessárias para compra e venda.
   4. Público-alvo: Jovens adultos, e Fabricantes das roupas de crochê. 
   5. Critérios de qualidade: Facilidade em realizar o pedido, Interface intuitiva e simples.

# Modelo de caso de uso
1.Ator: Cliente-> Realizar pedido, acompanhar pedido, cancelar pedido, avaliar pedido, devolver pedido.
2. 
* Realizar Pedido:
   Um cliente entra no site, seleciona os itens desejados e os tamanhos. O sistema calcula o total dos itens e apresenta o total ao cliente. O cliente entra com os seus dados para efetuar o pagamento, que são validados, e em seguida, registrados pelo sistema. O sistema atualiza o estoque . O cliente recebe um recibo do sistema e o código de rastreio para a entrega do seu pedido.

* Acompanhar Pedido: 
   O Cliente entra no site, insere seus dados e o código de rastreio fornecido na etapa anterior e visualiza as etapas de entrega do produto. O sistema processa as informações do Cliente e retorna o Status do Pedido.

* Cancelar Pedido: 
  O Cliente entra no site, insere seus dados e o codigo de rastreio. Para cancelar o pedido o Cliente seleciona os pedidos que deseja cancelar, responde um questionario de como deseja seu reembolso e confirma o cancelamento. O sistema gera o reembolso, atualiza o pedido para o status cancelado e atualiza o estoque.
* Avaliar Pedido: 
  O Cliente entra no site, insere seus dados, entra na aba de meus pedidos e avalia o pedido e os produtos individualmente de acordo com seu nível de satisfação pelo produto. O sistema atualiza as avaliações dos produtos para melhor reputação de cada produto.

* Devolver Pedido:
  O Cliente ntra no site, insere seus dados, entra na aba de meus pedidos e seleciona o produto que deseja devolver. O sistema gera um questionário da justificativa da devolução, como deseja devolver o produto, se deseja reembolso ou apenas a troca do produto. O sistema processa a devolução e age de acordo com a solicitação do Cliente e por fim atualiza o estoque.

3.Descrição completa do caso de uso Realizar Pedido:
[TG1-Especificacao.de.caso.de.uso.xlsx](https://github.com/user-attachments/files/16900449/TG1-Especificacao.de.caso.de.uso.xlsx)

4.Diagrama de caso de uso:
![image](https://github.com/user-attachments/assets/2dbf71e4-5be5-44d8-9fa4-a65cdee72d8f)

