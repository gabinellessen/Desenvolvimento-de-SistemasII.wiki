![image](https://github.com/user-attachments/assets/828bfc4d-34ba-43b4-a063-35488030cd77)
# Explicação do Diagrama e Aplicação dos Padrões GRASP

O diagrama de sequência modela o caso de uso "Realizar Pedido", mostrando a interação entre o usuário e os objetos do sistema para concluir a compra. O fluxo começa com o usuário interagindo com a Interface do Sistema (View), que repassa as entradas para o Controlador Principal, responsável por gerenciar a lógica.

O controlador valida os itens no Carrinho, verifica a disponibilidade de estoque no Produto, cria o objeto Pedido e processa o pagamento através do Pagamento. Após a confirmação do pagamento, o sistema retorna o recibo e o status do pedido ao usuário via interface.

Padrões GRASP Aplicados:

**Creator (Criador)**
Aplicação: O Controlador Principal é responsável por criar o objeto Pedido.
Motivo: O controlador possui os dados necessários para instanciar o pedido (itens do carrinho, cliente, e status inicial). Isso segue o princípio de que um objeto deve criar outro se possui as informações para isso.

**Controller (Controlador)**
Aplicação: O Controlador Principal centraliza a lógica do caso de uso.
Motivo: Este padrão garante baixo acoplamento e alta coesão ao design. Ele impede que a lógica de negócio seja implementada diretamente na interface ou nos objetos de entidade.

**Information Expert (Especialista em Informação)**
Aplicação:
O Carrinho valida os itens porque é quem armazena as informações do pedido.
O Produto verifica o estoque, já que ele detém os dados necessários.
Motivo: Este padrão atribui responsabilidades aos objetos que possuem as informações necessárias para realizar as tarefas, promovendo coesão.

**Low Coupling (Baixo Acoplamento)**
Aplicação: Os objetos interagem apenas com aqueles diretamente relevantes ao seu contexto.
Motivo: Por exemplo, o controlador não interage diretamente com o sistema de estoque ou pagamento; ele utiliza os objetos especializados para essas funções.

**High Cohesion (Alta Coesão)**
Aplicação: Cada objeto é responsável apenas por tarefas relacionadas ao seu propósito:
O Carrinho gerencia os itens selecionados.
O Produto verifica o estoque.
O Pedido armazena os detalhes consolidados do pedido.
Motivo: Este padrão garante que cada classe tenha uma única responsabilidade bem definida, tornando o sistema mais fácil de manter.

**Polymorphism (Polimorfismo)**
Aplicação: Poderia ser usado na interface de pagamento caso o sistema suporte múltiplos provedores (e.g., cartão, boleto).
Motivo: Atribuir a responsabilidade de processamento de pagamentos ao sistema de pagamento correspondente dinamicamente.

**Protected Variations (Variações Protegidas)**
Aplicação: A interface e o controlador isolam as mudanças internas dos sistemas de estoque e pagamento.
Motivo: Este padrão protege o sistema contra mudanças em serviços externos, como APIs de pagamento ou estoque.