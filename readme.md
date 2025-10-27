# CI/CD APLICAÇÃO RUST

Este projeto da N2 da CATOLICASC para a disciplina de GERENCIAMENTO, CONFIGURAÇÃO E PROCESSOS DE SOFTWARE, demonstrando um fluxo completo de Integração Contínua e Entrega Contínua (CI/CD) utilizando uma stack completamente *open-source* e auto-hospedada (*self-hosted*).

O objetivo é simular um ambiente corporativo onde o código-fonte de uma API em Rust é versionado, construído (build), e publicado (deploy) de forma automatizada no Container Registry local.

## 1. Stack Utilizada (A "Fábrica")

### Aplicação (O "Produto")
* **API:** Aplicação minimalista desenvolvida em **Rust**.
* **Containerização:** Docker (com build multi-stage para otimização de imagem).

### Plataforma DevOps
A escolha central é o **GitLab Community Edition (CE)**, que entrega as três necessidades do projeto em uma única instalação:
* **Repositório Git:** Servidor Git completo.
* **Pipeline de CI/CD:** GitLab CI, configurado pelo `.gitlab-ci.yml`.
* **Container Registry:** Registro de imagens Docker embutido e integrado ao projeto.
* **Executor de Pipeline:** GitLab Runner
* **Infraestrutura:** Docker e Docker Compose

## 2. Arquitetura do Fluxo

O fluxo de automação configurado segue o diagrama abaixo, cumprindo os critérios de Automação, Build da Imagem e Publicação em Registry Open Source (Critérios 2, 3 e 4):

`[Developer]` -> `git push` -> `[GitLab CE]` -> `[GitLab Runner (DooD)]` -> `docker build` (Rust) -> `docker push` -> `[GitLab Container Registry]`

---

## 3. Como Reproduzir o Ambiente de DevOps

O repositório está dividido logicamente em:
1.  `lab-devops-infra`: Contém o `docker-compose.yml` para a infraestrutura.
2.  `lab-rust-api`: Contém o código-fonte da aplicação Rust e o `.gitlab-ci.yml`.

### Pré-requisitos

-   Docker e Docker Compose
-   Uma máquina com pelo menos 8GB de RAM (Recomendado)

### A. Subir a Infraestrutura (GitLab + Runner)

1.  **Iniciar os Contêineres:**
    ```bash
    cd lab-devops-infra
    docker compose up -d
    ```

2.  **Configurar o DNS Local:**
    Adicione a seguinte linha ao seu arquivo `/etc/hosts`:
    ```
    127.0.0.1   gitlab.local
    ```

3.  **Acessar e Registrar o Runner:**
    * Acesse `http://gitlab.local` e faça login como `root`.
    * Na **Admin Area > CI/CD > Runners**, crie um novo Runner com a tag `docker` e copie o token.
    * Edite o `config.toml` na pasta `lab-devops-infra` com o token e, em seguida, registre e reinicie:
        ```bash
        docker cp config.toml gitlab-runner:/etc/gitlab-runner/config.toml
        docker compose restart gitlab-runner
        ```
    * *Verifique se a "bolinha" do Runner ficou verde 🟢 no GitLab.*

### B. Fluxo de Versionamento e CI/CD (Critério 1)

1.  **Crie o Projeto no GitLab:**
    * Crie um novo projeto em branco no GitLab (ex: `rust-api`).

2.  **Envie o Código Base (Trigger do CI/CD):**
    * Navegue até a pasta `lab-rust-api`.
    * Configure e envie o código, acionando o primeiro pipeline:
        ```bash
        git init --initial-branch=main
        git remote add origin [http://gitlab.local/root/rust-api.git](http://gitlab.local/root/rust-api.git)
        git add .
        git commit -m "Commit inicial: Adiciona codigo base Rust e pipeline"
        git push -u origin main
        ```

3.  **Demonstre o Fluxo de Merge Request (MR/PR):**
    * Para cumprir o **Critério 1** (Histórico, Branches e MR/PR demonstráveis), crie uma nova branch de desenvolvimento:
        ```bash
        git checkout -b feature/atualiza-versao
        # ... faça uma alteração no código (ex: mude a versão) ...
        git add .
        git commit -m "feat: atualiza versao para demonstracao"
        git push -u origin feature/atualiza-versao
        ```
    * No GitLab, crie um **Merge Request** (MR) da branch `feature/atualiza-versao` para `main`.
    * Verifique na aba **Pipelines** do MR que o CI/CD foi executado e aprovado.
    * Conclua o Merge clicando em **Merge**.

---