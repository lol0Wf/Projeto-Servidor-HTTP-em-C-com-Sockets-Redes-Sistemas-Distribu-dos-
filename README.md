# Servidor HTTP em C: Implementação de Protocolo de Aplicação

Este projeto consiste na implementação de um **servidor HTTP simples** desenvolvido em linguagem **C**, capaz de gerir requisições de ficheiros através do protocolo de camada de aplicação sobre a pilha **TCP/IP**.

## Visão Geral
O servidor foi desenhado para interpretar solicitações do tipo **GET**, processar o pedido e responder com o conteúdo de ficheiros HTML armazenados localmente ou mensagens de erro apropriadas (como o erro 404).



## Funcionalidades e Método GET
O servidor opera de forma sequencial e síncrona, seguindo este fluxo:
1.  **Criação de Socket:** Vinculação a uma porta local e escuta de conexões.
2.  **Processamento de Requisição:** Extração do caminho do recurso solicitado a partir do cabeçalho HTTP.
3.  **Sistema de Ficheiros:** Verificação da existência do recurso no diretório local.
4.  **Resposta HTTP/1.1:**
    * **Código 200 (OK):** Envio do cabeçalho acompanhado pelo conteúdo do ficheiro.
    * **Código 404 (Not Found):** Envio de uma página de erro caso o recurso não seja encontrado.

## Aspetos Técnicos
* **Protocolo de Transporte:** Utilização do **TCP** para garantir a entrega fiável e ordenada dos dados, crucial para a integridade do protocolo HTTP.
* **Socket Programming:** Implementação manual de sockets em C, permitindo controlo detalhado sobre o fluxo de dados e buffers.
* **Manipulação de Ficheiros:** Lógica para leitura e transmissão de recursos locais para o cliente.



## Objetivos Alcançados
* Aplicação prática de conceitos de **Sistemas Distribuídos** e **Redes de Computadores**.
* Compreensão profunda do fluxo de comunicação cliente-servidor.
* Conformidade com a
