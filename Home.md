
# Mobilidade Rio
O aplicativo Mobilidade Rio utiliza dados do [GTFS](gtfs.org) da cidade do Rio de Janeiro para fornecer informações sobre os ônibus convencionais e BRTs que circulam pela cidade. Com o Mobilidade Rio, você pode pesquisar por códigos de paradas de ônibus ou apontar a câmera do seu smartphone para o QR Code presente na plataforma ou ponto de ônibus para visualizar as informações sobre os ônibus que passam no local.

Ao pesquisar por um código, o aplicativo exibe uma lista de linhas de ônibus que passam pelo local, você também pode visualizar o trajeto completo delas.

O Mobilidade Rio possui duas versões, uma para ônibus convencionais e outra para BRTs. Na versão para ônibus convencionais, você pode visualizar informações sobre as linhas que passam em determinada parada e todo seu trajeto. Já na versão para BRTs, além das informações sobre as linhas, o aplicativo também exibe a localização dos ônibus no corredor BRT em tempo real e seu tempo estimado de chegada, permitindo que você planeje sua viagem com mais precisão.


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
## Como funciona?

1. Abra o aplicativo no seu smartphone.
2. Para buscar informações sobre um ponto de ônibus convencional ou plataforma BRT, pesquise pelo código ou nome da parada ou aponte a câmera do seu smartphone para o QR Code presente na estação ou ponto de ônibus.
3. Ao pesquisar pelo código ou escanear o QR Code, o aplicativo exibirá informações sobre as linhas de ônibus que passam por aquele ponto ou plataforma, no mapa é possível visualizar a localização que foi pesquisada.
4. Na versão para ônibus convencionais e BRTs, você pode visualizar o trajeto completo da linha no mapa e a sequência de pontos.
5. Na versão para BRTs, o aplicativo também exibe a localização dos ônibus no corredor BRT e os horários de chegada de cada ônibus na plataforma pesquisada, permitindo que você planeje sua viagem com mais precisão.

Para mais informações sobre como o app funciona ver a [estrutura](https://github.com/RJ-SMTR/mobilidade-rio-app/wiki/estrutura)




