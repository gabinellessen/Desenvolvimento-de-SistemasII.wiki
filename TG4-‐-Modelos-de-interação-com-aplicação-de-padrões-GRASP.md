![image](https://github.com/user-attachments/assets/12df7e23-4178-4c9c-b9a0-cb02fbde2b4a)
# Explicação do Diagrama e Aplicação dos Padrões GRASP

1. **Information Expert (Especialista em Informação):**
   - *Carrinho* fornece os itens e o subtotal para exibição ao usuário.
   - *Produto* verifica a disponibilidade em estoque para cada item.
   - *Pedido* é responsável por armazenar os detalhes do pedido e confirmar ao usuário após a finalização.

2. **Creator (Criador):**
   - O *Sistema de Vendas* cria o *Pedido* após a confirmação do pagamento.
   - O *Usuário* inicialmente cria o *Carrinho* ao selecionar produtos, mas aqui só interage para finalizar a compra.

3. **Controller (Controlador):**
   - O *Sistema de Vendas* coordena o fluxo de validação, pagamento, e criação do pedido, separando a lógica de domínio do fluxo de navegação.

4. **High Cohesion (Alta Coesão) e Low Coupling (Baixo Acoplamento):**
   - Cada objeto se concentra em sua responsabilidade específica (carrinho para itens e subtotal, produto para estoque, e pedido para confirmação final), resultando em um design modular e de fácil manutenção.
