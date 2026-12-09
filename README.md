# Pipeline de deploy da página SCN

Cada commit na branch `main` do Gitea gera uma imagem Docker da página, envia essa imagem para o registry do Gitea e atualiza a stack `pagina-scn` pela API do Portainer.

A página fica em http://localhost:8081.

## Arquivos

- `site/`: a página
- `Dockerfile` e `default.conf`: imagem com Nginx
- `docker-compose.yml`: stack usada pelo Portainer
- `.gitea/workflows/deploy.yml`: pipeline

## Secrets necessários

- `REGISTRY_TOKEN`: token do Gitea com escrita em pacotes
- `PORTAINER_TOKEN`: token de acesso do Portainer

Página baseada em https://github.com/lanverly/scnpipe (licença MIT).

## Autores
- Gustavo Paz
- Igor Cafagna
