<p align="center">
  <img src="Assets/MusicHub.svg" alt="Logo" width="540" />
</p>

<p align="center">
  Plataforma web de streaming e gerenciamento de acervo musical disponível em <a href="https://seudominio.com"><strong>seudominio.com</strong></a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-mit-brightgreen?style=for-the-badge" />
  <img src="[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://GitHub.com/Naereen/StrapDown.js/graphs/commit-activity)" alt="Website Status" />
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

## 👥 Contribuição
- Diogo Chelles (Scrum Master, Developer)
- Gabriel (Developer)
- Gael (Developer)
- Tchindjia (Product Owner, Developer)
- Willian (Developer)


## Licença
Distribuído sob a licença **MIT**. Consulte `LICENSE` para mais informações.