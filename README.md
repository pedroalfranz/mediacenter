# Home Media Center

Stack completo de mídia doméstica rodando com Docker Compose.

## Serviços

| Serviço | Porta | Descrição |
|---|---|---|
| [Jellyfin](http://localhost:8096) | 8096 | Servidor de mídia (filmes e séries) |
| [Jellyseerr](http://localhost:5055) | 5055 | Solicitar filmes e séries |
| [Radarr](http://localhost:7878) | 7878 | Gerenciador de filmes |
| [Sonarr](http://localhost:8989) | 8989 | Gerenciador de séries |
| [Prowlarr](http://localhost:9696) | 9696 | Indexador de torrents |
| [qBittorrent](http://localhost:8080) | 8080 | Cliente de torrent |
| FlareSolverr | 8191 | Bypass de Cloudflare para indexadores |

## Estrutura de pastas

```
mediacenter/
├── docker-compose.yml
├── config/          # criado automaticamente (não versionado)
│   ├── jellyfin/
│   ├── jellyseerr/
│   ├── radarr/
│   ├── sonarr/
│   ├── prowlarr/
│   └── qbittorrent/
├── downloads/       # downloads temporários (não versionado)
├── filmes/          # biblioteca de filmes (não versionado)
└── series/          # biblioteca de séries (não versionado)
```

## Como usar

### Pré-requisitos
- Docker e Docker Compose instalados
- Linux (testado no Ubuntu)

### Iniciar

```bash
git clone https://github.com/seu-usuario/mediacenter.git
cd mediacenter
docker compose up -d
```

### Parar

```bash
docker compose down
```

### Ver logs

```bash
docker compose logs -f
```

## Fluxo de download

1. Acesse o **Jellyseerr** e solicite um filme ou série
2. A solicitação vai para o **Radarr** (filmes) ou **Sonarr** (séries)
3. O **Prowlarr** busca o torrent nos indexadores
4. O **qBittorrent** faz o download
5. O **Radarr/Sonarr** importa o arquivo para a biblioteca
6. O **Jellyfin** exibe na sua TV, celular ou computador
