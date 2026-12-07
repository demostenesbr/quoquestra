# quoquestra
The AI company based to reduce costs, orquestration of agents and tokens

## Docker

Com o Docker em execução e o Docker Compose disponível, rode na raiz do projeto:

```powershell
docker compose --profile smoke-test config --quiet
docker compose run --rm smoke-test
```

O primeiro comando valida a configuração. O segundo baixa a imagem `hello-world` se necessário, imprime `Hello from Docker!` e remove o contêiner ao terminar.

### Adicionar uma aplicação

Quando o código de uma aplicação estiver disponível, coloque o repositório em uma subpasta da raiz ou aponte o contexto de build para o checkout existente. Adicione um `Dockerfile` e um `.dockerignore` no contexto da aplicação. Em `compose.yaml`, adicione um serviço em `services` e ajuste o caminho e a porta conforme a aplicação. Por exemplo, para uma API que escuta em `0.0.0.0:3000` dentro do contêiner:

```yaml
  api:
    build:
      context: ./api
    ports:
      - "127.0.0.1:3000:3000"
```

Com o serviço configurado, use `docker compose up --build -d` para iniciar as aplicações, `docker compose logs -f` para acompanhar os logs e `docker compose down` para encerrar. Serviços na mesma rede do Compose podem se comunicar pelo nome do serviço, como `http://api:3000`.
