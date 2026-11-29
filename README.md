# Clima Tempo

Aplicativo de previsão do tempo para desktop, escrito em **Free Pascal / Lazarus (LCL)**, que consome o serviço gratuito [wttr.in](https://wttr.in). <br>
A interface foi inspirada nos aplicativos de clima do Android.

![Ícone do aplicativo](ClimaTempo.ico)

> **Status:** o código foi escrito e revisado, mas ainda não foi compilado em um ambiente com Lazarus. Se aparecer algum erro na primeira compilação, ele deve ser pequeno de corrigir.

## Funcionalidades

- **Cabeçalho:** cidade, região e país, hora local, temperatura grande, ícone da condição, descrição em português, máxima/mínima do dia e sensação térmica. O fundo muda conforme o clima e se é dia ou noite.
- **Previsão por hora:** faixa rolável (arrastar com o mouse, roda do mouse ou barra) com curva de temperatura, ícones e chance de chuva.
- **Próximos dias:** nome do dia, ícone, chance de chuva e barra de mínima/máxima.
- **Detalhes:** sensação térmica, umidade, vento (velocidade e direção), pressão, índice UV com classificação, visibilidade, nuvens, precipitação, nascer e pôr do sol (com duração do dia), fase da lua.
- **Busca por cidade:** aceita nome (`Barretos`), `cidade,país`, coordenadas (`-20.55,-48.56`), códigos de aeroporto, entre outros formatos aceitos pelo wttr.in.
- **Meu local:** detecta a localização automaticamente pelo IP.
- **Favoritos:** salva cidades e permite alternar entre elas pela lista da caixa de busca.
- **Unidades:** alterna entre °C e °F (também muda km/h ↔ mph, hPa ↔ inHg, km ↔ mi, mm ↔ in).
- **Atualização automática** a cada 30 minutos.
- **Loader circular** enquanto os dados são obtidos.
- **Modo offline:** mostra o último resultado salvo quando não há conexão.
- Requisição de rede em **thread separada**, sem travar a janela.

## Requisitos

| Item | Versão |
|---|---|
| Lazarus | 2.0 ou superior |
| Free Pascal | 3.2 ou superior (usa `opensslsockets`) |
| Sistema | Windows, Linux (e outros alvos suportados pela LCL) |

**HTTPS:**

- **Windows:** copie as DLLs do OpenSSL 1.1.1 (`libssl-1_1-x64.dll` e `libcrypto-1_1-x64.dll` para 64 bits) para a pasta do `.exe`.
- **Linux:** instale o pacote `libssl` do sistema.
- Se o HTTPS falhar, o programa tenta automaticamente `http://wttr.in`.


## Sobre o wttr.in

O aplicativo usa o formato JSON `j1`:

```
https://wttr.in/<local>?format=j1&lang=pt
```

- Não exige chave de API.
- `lang=pt` retorna as descrições das condições em português.
- Local vazio faz o serviço detectar a localização pelo IP.
- A resposta traz `current_condition` (agora), `nearest_area` (local encontrado) e `weather[]` (3 dias, cada um com 8 blocos de 3 horas e dados astronômicos).
- Para um local desconhecido, o serviço devolve texto puro em vez de JSON; o aplicativo trata esse caso e avisa o usuário.

### Limitações

- Apenas **3 dias** de previsão.
- Sem alertas meteorológicos e sem radar.
- A detecção de localização por IP pode ser imprecisa.

## Dados salvos no computador

O aplicativo grava na pasta de configuração do usuário (`GetAppConfigDir`), por exemplo `%LOCALAPPDATA%\ClimaTempo\` no Windows e `~/.config/ClimaTempo/` no Linux:

- `settings.ini`: unidade (°C/°F), última cidade e favoritos.
- `lastreport.json`: último resultado recebido, usado no modo offline.

## Personalização rápida

- **Intervalo de atualização:** propriedade `Interval` do componente `tmrRefresh` em `View.Main.lfm` (milissegundos).
- **Cidade inicial:** valor padrão de `LastQuery` em `LoadSettings`, no `View.Main.pas`.
- **Cores:** constantes `Col...` no início da seção `implementation` do `View.Main.pas`, e `HeroColors` para os fundos do cabeçalho.
- **Ícones de clima:** `Util.WeatherIcons.pas`.

## Licença e créditos

- Dados meteorológicos: [wttr.in](https://github.com/chubin/wttr.in) (serviço de terceiros; respeite os limites de uso do serviço).
- Licença: Free, use por sua conta e risco.
