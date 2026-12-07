Este é o do transaction-service : porta de entrada: recebe o pedido de transferência, garante a idempotência e acompanha o status até o fim.

Os outros serviços serão: payflow-fraud-service, payflow-account-service e payflow-notification-service.