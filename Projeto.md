O projeto **P2P Rust** consiste no desenvolvimento de um sistema descentralizado de compartilhamento de arquivos baseado na linguagem **Rust**. O objetivo é criar uma infraestrutura segura, eficiente e escalável para transferência de dados entre múltiplos peers.

## 1️⃣ Componentes Principais
- **Tracker (`tracker.rs`)** – Gerencia a rede de peers e indexa os arquivos disponíveis.
- **Peer (`peer.rs`)** – Clientes que compartilham e baixam arquivos entre si.
- **Chat (`chat.rs`)** – Comunicação direta entre peers via mensagens P2P.
- **File Utils (`file_utils.rs`)** – Manipulação de arquivos, divisão em chunks e checagem de integridade.
- **Servidor Web (`server.rs`)** – Interface para gerenciar e visualizar as operações do sistema.

## 2️⃣ Bibliotecas Utilizadas
- **Axum** – Framework para APIs REST.
- **Tokio** – Runtime assíncrono para operações concorrentes.
- **Reqwest** – Cliente HTTP para comunicação entre peers e tracker.
- **SHA2** – Verificação de integridade de arquivos via hash SHA-256.
- **Serde** – Serialização e deserialização de dados JSON.

Este projeto visa oferecer uma solução segura e eficiente para transferência descentralizada de arquivos, com suporte a criptografia e alta disponibilidade.

---
📢 [Voltar para a Home](https://github.com/aluizi0/projetolp/wiki/Home-Wiki)