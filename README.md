<p align="center">
  <img src="Assets/Frame 13.svg" alt="Logo" width="540" />
</p>

<p align="center">
  Plataforma web de streaming e gerenciamento de acervo musical disponível em <a href="https://seudominio.com"><strong>seudominio.com</strong></a>.
</p>

<p align="center">
  <img src="[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
" />
  <img src="https://shields.io" alt="Website Status" />
  <img src="https://shields.io" alt="Node.js" />
  <img src="https://shields.io" alt="Docker" />
</p>

## Sobre o Projeto
O **MusicHub** é uma aplicação web construída para catalogar e reproduzir arquivos de áudio via streaming HTTP. Diferente de aplicativos nativos, toda a experiência ocorre no navegador com suporte a cache local e controles de mídia do sistema operacional (Media Session API).

## Arquitetura do Sistema
```text
[Navegador / Cliente] ──▶ [Nginx / Proxy Reverso (HTTPS)] ──▶ [App Web & API]
                                                                    │
                                              ┌─────────────────────┴─────────────────────┐
                                              ▼                                           ▼
                                     [Banco de Dados]                           [Storage de Áudio]
```

## Requisitos de Servidor
- **Node.js** >= 20.0
- **PostgreSQL** >= 15 (metadados de músicas, usuários e playlists)
- **Bucket S3 / MinIO** (hospedagem dos arquivos `.mp3` / `.flac`)
- **Domínio configurado** com certificado SSL (Let's Encrypt / Cloudflare)

## Deploy com Docker (Produção)

1. **Configure o ambiente de produção:**
   ```bash
   cp .env.example .env.production
   ```
2. **Suba os containers:**
   ```bash
   docker compose -f docker-compose.prod.yml up -d --build
   ```
3. **Configure o Proxy Reverso (Nginx):**
   Aponte seu domínio `.com` para a porta exposta pela aplicação (ex.: `localhost:3000`).

## Contribuição
Contribuições são bem-vindas!
1. Faça um **Fork** do projeto.
2. Crie uma branch para sua feature (`git checkout -b feature/nova-funcionalidade`).
3. Faça o commit das suas alterações (`git commit -m 'Adiciona nova funcionalidade'`).
4. Envie para o repositório remoto (`git push origin feature/nova-funcionalidade`).
5. Abra um **Pull Request**.

## Licença
Distribuído sob a licença **MIT**. Consulte `LICENSE` para mais informações.
