
# Mobilidade Rio
O Mobilidade Rio é um aplicativo desenvolvido em React pela equipe de inovação da Secretaria Municipal de Transportes do Rio de Janeiro (SMTR) para ajudar os usuários a planejarem suas viagens na cidade. O app oferece informações em tempo real sobre o tempo de chegada dos ônibus e a localização dos pontos e estações de BRT. Com base nesses dados, o usuário pode escolher a melhor rota para chegar ao seu destino, economizando tempo e evitando transtornos.


## Rodando localmente

Clone o projeto

```bash
  git clone https://github.com/RJ-SMTR/mobilidade-rio-app
```

Entre no diretório do projeto

```bash
  cd my-project
```

Instale as dependências

```bash
  npm install
```
```bash
  npx tailwindcss init -p
```

Inicie o app

```bash
  npm run dev
```
## [Se familiarizando](https://github.com/RJ-SMTR/mobilidade-rio-api/wiki/estrutura)
### O app é divido em 2 telas principais: 
- Tela inicial
<img width="326" alt="Captura de Tela 2023-04-28 às 11 30 58" src="https://user-images.githubusercontent.com/82231197/235175798-ec9e0594-065e-4760-b8c6-5a92c5b32437.png">

- Tela com mapa e cards de informações. Essa tela pode conter 2 temas diferentes que são separados por ``location_type`` (https://gtfs.org/schedule/reference/#stopstxt):
<img width="331" alt="BRT" src="https://user-images.githubusercontent.com/82231197/235176938-e010a9c0-ef00-4649-be2d-b142ca9280cd.png">
<img width="329" alt="Captura de Tela 2023-04-28 às 11 36 30" src="https://user-images.githubusercontent.com/82231197/235177055-e4625091-4174-442a-ac55-de48bf903a02.png">

