![image](https://github.com/user-attachments/assets/12df7e23-4178-4c9c-b9a0-cb02fbde2b4a)
# Explicação do Diagrama e Aplicação dos Padrões GRASP

Padrões GRASP Aplicados:
Creator:

Motivo: O "Controlador" é responsável por criar instâncias de interação com o "Sistema de Estoque", "Sistema de Pagamento" e "Sistema de Entrega" porque possui os dados necessários do pedido para realizar essas operações.
Controller:

Aplicação: O "Controlador" centraliza a lógica do caso de uso "Realizar Pedido".
Motivo: Garante baixo acoplamento e maior coesão, evitando que a "Interface" lide diretamente com múltiplos subsistemas.
Information Expert:

Aplicação: Cada subsistema (estoque, pagamento, entrega) é responsável por suas operações específicas.
Motivo: Atribuir responsabilidades com base no conhecimento necessário, como atualizar o estoque ou processar pagamentos.
Low Coupling:

Aplicação: A interação entre "Interface", "Controlador", e subsistemas é bem definida.
Motivo: Minimiza dependências, facilitando manutenção e escalabilidade.
High Cohesion:

Aplicação: Cada subsistema realiza apenas tarefas relacionadas à sua funcionalidade principal.
Motivo: Evita sobrecarga em um único componente, mantendo a clareza na divisão de responsabilidades.