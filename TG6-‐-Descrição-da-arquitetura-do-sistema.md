
![diagrama_pacotes](https://github.com/user-attachments/assets/74aa8bd3-3b8e-4826-b8ca-22c252b643e8)


Camada de Apresentação → Camada de Negócio:

Motivo: A camada de apresentação é responsável por interagir com o usuário, coletar as entradas e enviar as ações para a camada de negócio, que processa a lógica principal.
Camada de Negócio → Camada de Persistência:

Motivo: A camada de negócio realiza operações que dependem de dados armazenados. Ela utiliza a camada de persistência para gerenciar os dados.
Camada de Negócio → Camada de Serviços Externos:

Motivo: A lógica de negócio depende de serviços externos para validar estoque, processar pagamentos e gerenciar entregas.
Camada de Serviços Externos (Estoque, Pagamento, Entrega):

Motivo: Cada serviço externo realiza operações especializadas, como consultar estoque, processar pagamentos ou gerenciar entregas, conectando-se à camada de negócio.
Camada de Persistência (BDPedidos, BDProdutos, BDUsuarios):

Motivo: A camada de persistência gerencia o armazenamento e recuperação de dados estruturados, organizados por domínio.