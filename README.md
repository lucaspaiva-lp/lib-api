# Biblioteca API - Estrutura e Reforço de Conceitos

Esta API foi estruturada utilizando **FastAPI** para gerenciar o fluxo de livros e leitores, focando na organização de código por camadas e automação de ambiente com Docker para utilização em diferentes máquinas.
> **Observação:** O projeto foi desenvolvido como uma atividade prática de sala de aula, seguindo estritamente as orientações e requisitos propostos pelo professor para a consolidação de conceitos de backend.

## Execução do Projeto

Para subir o ambiente e a aplicação, utilize o comando:

```
docker-compose up --build
```

A API responde em `http://localhost:8002` e a documentação técnica pode ser consultada via Swagger em `/docs`.
> Essa porta pode ser trocada, caso necessário.

---

## Pontos Reforçados na Atividade

A execução desta atividade serviu para consolidar o entendimento sobre os seguintes pilares de desenvolvimento backend:

* **Padronização de Layout (Src Layout):** Reforcei a prática de isolar o código-fonte na pasta `src/`, mantendo a raiz do repositório limpa apenas com arquivos de configuração (Docker, Requirements, Git).
* **Gestão de Dependências e Ambiente:** Consolidei o fluxo de build de imagens Docker, garantindo que o `PYTHONPATH` esteja alinhado com a nova estrutura de pastas para evitar erros de importação de módulos internos.
* **Contratos de Entrada e Saída (Pydantic):** Reforcei a utilização de Schemas para validar dados e como o FastAPI lida com a serialização de objetos de domínio para JSON, evitando falhas de validação de resposta.
* **Separação de Responsabilidades:** Apliquei a divisão clara entre a lógica de negócio (Services), a definição dos dados (Domain/Schemas) e o acesso aos dados (Repositories), facilitando futuras manutenções no código.
* **Depuração de Erros em Runtime:** A atividade permitiu exercitar o diagnóstico de erros comuns em aplicações ASGI, como falhas de importação de módulos e tipos de dados incompatíveis com o modelo esperado pela API.

## Créditos

Lucas Paiva S. de Oliveira
