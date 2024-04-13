# Atores

* Cliente - Individuo que possivelmente vai consumir produtos na lanchonete
* Sistema - Sistema de gerenciamento, criação, atualização, pagamento e acompanhamento de pedido
* Cozinha - Area responsável por receber, preparar, atualizar e entregar o pedido quando estiver pronto
* Sistema de Pagamento - Mergado Pago que gerará um QR Code para o pedido ser pago

# Objetos de trabalho

* Identificação - Processo que permite cadastro e identificação do cliente
* Pedido - Conjunto de itens selecionados por um cliente.
    Um pedido é composto por 4 tipos de Produtos: Lanche, Acompanhamento, Bebida e Sobremesa
* Pagamento - Método utilizado para confirmação do pedido, que fará uma integração por 
    QR Code com o Mercado Pago
* Notificação - Evento utilizado para informar os atores das atualizações do pedido
