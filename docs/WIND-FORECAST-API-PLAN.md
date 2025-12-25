# Plano de Serviços de Previsão de Vento para Kitesurf

## Objetivo
Selecionar o melhor serviço de API para previsão de vento para automação de alertas de kitesurf no Ceará, Brasil.

## Infraestrutura Definida
- **VPS**: Debian OS
- **Orquestração**: Portainer
- **Proxy Reverso**: Traefik
- **Automação**: N8N
- **WhatsApp**: Evolution API

---

## Análise Comparativa de APIs de Previsão de Vento

### 1. Open-Meteo (RECOMENDADO PRINCIPAL)

| Critério | Avaliação |
|----------|-----------|
| **Custo** | Gratuito para uso não-comercial |
| **Limite de Requisições** | Sem limite rígido (uso responsável) |
| **Autenticação** | Não requer API key |
| **Precisão** | Alta - usa modelos GFS, ICON, ECMWF |
| **Atualização** | A cada 1-6 horas dependendo do modelo |
| **Previsão** | Até 16 dias |

#### Endpoint para Vento
```
GET https://api.open-meteo.com/v1/forecast
```

#### Parâmetros Relevantes
```
latitude=<lat>&longitude=<lon>
&hourly=wind_speed_10m,wind_direction_10m,wind_gusts_10m
&wind_speed_unit=kn  (knots!)
&timezone=America/Fortaleza
&forecast_days=7
```

#### Exemplo para Cumbuco, CE
```bash
curl "https://api.open-meteo.com/v1/forecast?latitude=-3.6261&longitude=-38.7358&hourly=wind_speed_10m,wind_direction_10m,wind_gusts_10m&wind_speed_unit=kn&timezone=America/Fortaleza"
```

#### Resposta Exemplo
```json
{
  "hourly": {
    "time": ["2025-01-15T00:00", "2025-01-15T01:00", ...],
    "wind_speed_10m": [18.5, 19.2, 20.1, ...],
    "wind_direction_10m": [85, 90, 88, ...],
    "wind_gusts_10m": [24.3, 25.1, 26.8, ...]
  }
}
```

**Vantagens:**
- Totalmente gratuito
- Sem necessidade de cadastro
- Suporte nativo a knots
- Dados de rajada (gusts)
- Excelente para automação

**Desvantagens:**
- Sem dados de estações em tempo real
- Resolução de ~11km (global) ou ~1-2km (Europa/EUA)

---

### 2. OpenWeatherMap

| Critério | Avaliação |
|----------|-----------|
| **Custo** | Gratuito até 1000 calls/dia |
| **Limite de Requisições** | 1000/dia (One Call 3.0) |
| **Autenticação** | Requer API key + cartão de crédito |
| **Precisão** | Boa |
| **Atualização** | A cada 10 minutos |
| **Previsão** | 48h horário, 8 dias diário |

#### Endpoint
```
GET https://api.openweathermap.org/data/3.0/onecall
```

**Vantagens:**
- Integração nativa com N8N
- Boa documentação
- Dados de alerta governamental

**Desvantagens:**
- Requer cadastro com cartão
- Vento em m/s (precisa converter para knots)
- Limite de 1000 calls/dia

---

### 3. StormGlass

| Critério | Avaliação |
|----------|-----------|
| **Custo** | Freemium (50 calls/dia grátis) |
| **Limite de Requisições** | 50/dia no plano gratuito |
| **Autenticação** | Requer API key |
| **Precisão** | Muito alta - múltiplos modelos + AI |
| **Atualização** | Frequente |
| **Previsão** | Até 10 dias |

**Vantagens:**
- Foco em esportes aquáticos
- Combina múltiplos modelos meteorológicos
- AI para melhorar precisão

**Desvantagens:**
- Limite muito baixo no plano gratuito
- Planos pagos podem ser caros

---

### 4. Windguru

| Critério | Avaliação |
|----------|-----------|
| **Custo** | Gratuito (uso não-oficial) |
| **API Oficial** | Não disponível para previsões |
| **Precisão** | Referência para kitesurf |

**Vantagens:**
- Padrão ouro para kitesurfers
- Spots já cadastrados no Ceará

**Desvantagens:**
- Não possui API pública de previsão
- Apenas widgets embeddable
- Scraping não recomendado (ToS)

---

### 5. Windy.app

| Critério | Avaliação |
|----------|-----------|
| **Custo** | API paga |
| **Precisão** | Muito alta |
| **Atualização** | 4x ao dia |
| **Previsão** | Até 10 dias |

**Vantagens:**
- Excelente para esportes de vento
- Spots de kitesurf já mapeados
- Histórico de 13 anos

**Desvantagens:**
- API comercial (não gratuita)

---

## Recomendação Final

### Solução Principal: **Open-Meteo**

Razões:
1. **100% gratuito** - sem limites rígidos
2. **Sem cadastro** - sem API key necessária
3. **Suporte nativo a knots** - parâmetro `wind_speed_unit=kn`
4. **Dados de rajada** - importante para kitesurf
5. **Fácil integração** - REST simples via HTTP Request no N8N
6. **Confiável** - usa modelos GFS, ICON, ECMWF

### Solução Backup: **OpenWeatherMap**

Usar como fallback caso Open-Meteo esteja indisponível. Já possui integração nativa no N8N.

---

## Spots de Kitesurf no Ceará - Coordenadas

| Spot | Latitude | Longitude | Orientação da Praia |
|------|----------|-----------|---------------------|
| Cumbuco | -3.6261 | -38.7358 | NE-SW |
| Taíba | -3.5117 | -38.9056 | N-S |
| Paracuru | -3.4067 | -39.0333 | NE-SW |
| Pecém | -3.5383 | -38.8117 | N-S |
| Jericoacoara | -2.7975 | -40.5142 | NE-SW |
| Preá | -2.8000 | -40.4167 | NE-SW |
| Guajiru | -3.3833 | -39.2500 | NE-SW |
| Icaraí de Amontada | -2.9333 | -39.9833 | NE-SW |
| Flecheiras | -3.2333 | -39.2833 | NE-SW |
| Barra Grande (PI) | -2.9167 | -41.4000 | N-S |

---

## Classificação de Direção do Vento

Para determinar se o vento é **terral**, **maral** ou **lateral**, consideramos a orientação da praia:

### Lógica de Classificação

```javascript
function classificarVento(direcaoVento, orientacaoPraia) {
  // Orientação da praia em graus (perpendicular ao mar)
  const orientacoes = {
    'N-S': 90,      // Praia norte-sul, mar a leste
    'NE-SW': 135,   // Praia nordeste-sudoeste
    'E-W': 180,     // Praia leste-oeste, mar ao sul
    'NW-SE': 45     // Praia noroeste-sudeste
  };

  const perpMar = orientacoes[orientacaoPraia];
  let diferenca = Math.abs(direcaoVento - perpMar);
  if (diferenca > 180) diferenca = 360 - diferenca;

  if (diferenca <= 45) {
    return 'MARAL (Onshore)';  // Vento vindo do mar
  } else if (diferenca >= 135) {
    return 'TERRAL (Offshore)'; // Vento vindo da terra
  } else {
    return 'LATERAL (Cross-shore)'; // Vento lateral
  }
}
```

### Direções de Vento para Ceará

No Ceará, os ventos predominantes são os **Alísios de Sudeste (SE)** e **Leste (E)**:

| Direção | Graus | Classificação Típica (costa NE) |
|---------|-------|--------------------------------|
| N (Norte) | 0° | Lateral/Terral |
| NE (Nordeste) | 45° | Lateral |
| E (Leste) | 90° | Maral |
| SE (Sudeste) | 135° | Maral/Lateral |
| S (Sul) | 180° | Lateral/Terral |

### Condições Ideais para Kitesurf

| Condição | Valor |
|----------|-------|
| Velocidade Mínima | 12-14 knots |
| Velocidade Ideal | 18-25 knots |
| Velocidade Máxima (segura) | 30-35 knots |
| Direção Preferida | Lateral ou Maral-lateral |
| Direção Perigosa | Terral forte |

---

## Arquitetura da Solução no N8N

```
┌─────────────────────────────────────────────────────────────┐
│                        N8N Workflow                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────┐    ┌─────────────┐    ┌──────────────────┐   │
│  │ Cron     │───▶│ HTTP Request│───▶│ Processar Dados  │   │
│  │ Trigger  │    │ Open-Meteo  │    │ de Vento         │   │
│  │ (6:00AM) │    │             │    │                  │   │
│  └──────────┘    └─────────────┘    └────────┬─────────┘   │
│                                               │              │
│                         ┌─────────────────────┴──────┐      │
│                         │                            │      │
│                         ▼                            ▼      │
│              ┌──────────────────┐      ┌─────────────────┐  │
│              │ Relatório Diário │      │ Verificar       │  │
│              │ (todos os spots) │      │ Alertas         │  │
│              └────────┬─────────┘      └────────┬────────┘  │
│                       │                         │           │
│                       ▼                         ▼           │
│              ┌──────────────────┐      ┌─────────────────┐  │
│              │ Formatar         │      │ Condição Ideal? │  │
│              │ Mensagem         │      │ (>15kn, lateral)│  │
│              └────────┬─────────┘      └────────┬────────┘  │
│                       │                         │           │
│                       ▼                         ▼           │
│              ┌──────────────────────────────────────────┐   │
│              │          Evolution API (WhatsApp)        │   │
│              │          Enviar Mensagem                 │   │
│              └──────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Próximos Passos

1. **Configurar Evolution API** - Conectar WhatsApp Business
2. **Criar Workflow N8N** - Implementar a lógica de busca e alertas
3. **Definir Spots** - Cadastrar coordenadas dos spots favoritos
4. **Configurar Alertas** - Definir thresholds personalizados
5. **Testar** - Validar previsões vs condições reais

---

## Links Úteis

- [Open-Meteo API Docs](https://open-meteo.com/en/docs)
- [Open-Meteo GitHub](https://github.com/open-meteo/open-meteo)
- [OpenWeatherMap N8N Integration](https://n8n.io/integrations/openweathermap/)
- [StormGlass API](https://stormglass.io/)
- [Evolution API Docs](https://doc.evolution-api.com/)

---

## Integração com KiteRadar (Dados em Tempo Real)

O KiteRadar/WindRadar é uma plataforma brasileira com **sensores de vento em tempo real** e **câmeras ao vivo** em diversos spots.

### Dados Disponíveis no Dashboard KiteRadar

| Dado | Descrição |
|------|-----------|
| **Velocidade Atual** | Vento em tempo real do sensor (knots) |
| **Velocidade Média** | Média dos últimos minutos |
| **Rajadas (Gusts)** | Picos de vento |
| **Direção** | Direção do vento em graus e cardinal |
| **Temperatura** | Temperatura ambiente |
| **Câmera ao Vivo** | Link para visualização em tempo real |
| **Timestamp** | Horário da última leitura |

### Estrutura do Link do Dashboard

```
https://view.kiteradar.com.br/v1/dashboard/{JWT_TOKEN}
```

O JWT token contém:
- `id`: ID do spot/sensor
- `sub`: ID do usuário
- `exp`: Timestamp de expiração
- `origin`: "dashboard"

### Spots KiteRadar no Ceará (Exemplos)

| Spot | ID Provável | Câmera |
|------|-------------|--------|
| Cumbuco | 186 | Sim |
| Taíba | - | Verificar |
| Paracuru | - | Verificar |
| Cauípe | - | Verificar |

> **Nota**: Para obter os IDs dos spots e links permanentes das câmeras, é necessário ter uma conta no KiteRadar e verificar os endpoints disponíveis.

---

## Estratégia de Dados: Híbrida

### Combinação Recomendada

```
┌─────────────────────────────────────────────────────────────────┐
│                    FONTES DE DADOS                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐              ┌─────────────────┐           │
│  │   OPEN-METEO    │              │   KITERADAR     │           │
│  │   (Previsão)    │              │  (Tempo Real)   │           │
│  ├─────────────────┤              ├─────────────────┤           │
│  │ • Previsão 7d   │              │ • Sensor atual  │           │
│  │ • Tendência     │              │ • Câmera ao vivo│           │
│  │ • Rajadas prev. │              │ • Dados locais  │           │
│  │ • Gratuito      │              │ • Precisão alta │           │
│  └────────┬────────┘              └────────┬────────┘           │
│           │                                │                     │
│           └──────────────┬─────────────────┘                     │
│                          │                                       │
│                          ▼                                       │
│              ┌──────────────────────┐                           │
│              │   N8N WORKFLOW       │                           │
│              │   Combina + Formata  │                           │
│              └──────────┬───────────┘                           │
│                         │                                        │
│                         ▼                                        │
│              ┌──────────────────────┐                           │
│              │  EVOLUTION API       │                           │
│              │  (WhatsApp)          │                           │
│              └──────────────────────┘                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Quando Usar Cada Fonte

| Cenário | Fonte Principal | Motivo |
|---------|----------------|--------|
| Relatório Diário (6h) | Open-Meteo | Previsão do dia todo |
| Alerta Imediato | KiteRadar | Dados em tempo real |
| Planejamento Semanal | Open-Meteo | Previsão 7-16 dias |
| Verificação Antes de Ir | KiteRadar | Condição atual + câmera |

---

## Templates de Mensagem WhatsApp

### Template 1: Relatório Diário (Manhã)

```
☀️ *PREVISÃO KITESURF - {DATA}*
━━━━━━━━━━━━━━━━━━━━━━

📍 *CUMBUCO*
   💨 Vento: {VENTO_MIN}-{VENTO_MAX} kn
   🧭 Direção: {DIRECAO} ({TIPO_VENTO})
   🌬️ Rajadas: até {RAJADA_MAX} kn
   🕐 Melhor horário: {HORA_PICO}
   ⭐ Status: {STATUS}

📍 *TAÍBA*
   💨 Vento: {VENTO_MIN}-{VENTO_MAX} kn
   🧭 Direção: {DIRECAO} ({TIPO_VENTO})
   🌬️ Rajadas: até {RAJADA_MAX} kn
   🕐 Melhor horário: {HORA_PICO}
   ⭐ Status: {STATUS}

━━━━━━━━━━━━━━━━━━━━━━
📊 Fonte: Open-Meteo
🔄 Próxima atualização: 12h

Bons ventos! 🪁
```

### Template 2: Alerta de Condições Ideais

```
🚨 *ALERTA KITESURF* 🚨
━━━━━━━━━━━━━━━━━━━━━━

🔥 Condições EXCELENTES detectadas!

📍 *{SPOT}*
   💨 Vento AGORA: *{VENTO_ATUAL} kn*
   🧭 Direção: {DIRECAO} ({TIPO_VENTO})
   🌬️ Rajadas: {RAJADA} kn
   🌡️ Temp: {TEMPERATURA}°C

📹 *CÂMERA AO VIVO:*
{LINK_CAMERA}

⏰ Previsão: vento se mantém até {HORA_FIM}

━━━━━━━━━━━━━━━━━━━━━━
⚡ Sensor: KiteRadar (tempo real)

Vai pra água! 🏄‍♂️
```

### Template 3: Resumo com Câmera (KiteRadar Style)

```
📡 *KITERADAR - {SPOT}*
━━━━━━━━━━━━━━━━━━━━━━
🕐 {TIMESTAMP}

*CONDIÇÕES ATUAIS*
┌────────────────────┐
│ 💨 Vento:  *{VENTO} kn*    │
│ 📊 Média:  {MEDIA} kn     │
│ 🌬️ Rajada: {RAJADA} kn    │
│ 🧭 Direção: {DIRECAO}°     │
│ 🌡️ Temp:   {TEMP}°C       │
└────────────────────┘

{CLASSIFICACAO_VENTO}
{STATUS_EMOJI} {STATUS_TEXTO}

📹 *VER CÂMERA AO VIVO:*
{LINK_CAMERA}

━━━━━━━━━━━━━━━━━━━━━━
_Dados: sensor em tempo real_
```

### Template 4: Comparativo Multi-Spot

```
🗺️ *MAPA DE VENTO - CEARÁ*
━━━━━━━━━━━━━━━━━━━━━━
📅 {DATA} | 🕐 {HORA}

SPOT           VENTO   DIR    STATUS
━━━━━━━━━━━━━━━━━━━━━━
Cumbuco        {V1}kn  {D1}   {S1}
Taíba          {V2}kn  {D2}   {S2}
Paracuru       {V3}kn  {D3}   {S3}
Pecém          {V4}kn  {D4}   {S4}
Jericoacoara   {V5}kn  {D5}   {S5}
Preá           {V6}kn  {D6}   {S6}

━━━━━━━━━━━━━━━━━━━━━━
🏆 *MELHOR SPOT AGORA:* {MELHOR_SPOT}
📹 Câmera: {LINK_CAMERA_MELHOR}

Legenda:
🟢 Excelente | 🟡 Bom | 🔴 Fraco
```

---

## Status e Emojis por Condição

```javascript
function getStatus(velocidade, tipoVento) {
  // Status baseado na velocidade
  if (velocidade < 10) {
    return { emoji: '🔴', texto: 'FRACO', desc: 'Vento insuficiente' };
  } else if (velocidade < 14) {
    return { emoji: '🟡', texto: 'MARGINAL', desc: 'Kites grandes (14m+)' };
  } else if (velocidade < 20) {
    return { emoji: '🟢', texto: 'BOM', desc: 'Condições favoráveis' };
  } else if (velocidade < 28) {
    return { emoji: '💚', texto: 'EXCELENTE', desc: 'Condições ideais!' };
  } else if (velocidade < 35) {
    return { emoji: '🟠', texto: 'FORTE', desc: 'Riders experientes' };
  } else {
    return { emoji: '🔴', texto: 'PERIGOSO', desc: 'Não recomendado' };
  }
}

function getTipoVentoEmoji(tipo) {
  switch(tipo) {
    case 'MARAL':
      return '🌊 Maral (onshore)';
    case 'LATERAL':
      return '↔️ Lateral (side-shore) ✅';
    case 'TERRAL':
      return '⚠️ Terral (offshore) - CUIDADO!';
    default:
      return tipo;
  }
}
```

---

## Streaming de Câmeras KiteRadar (Descoberto!)

### Estrutura do Endpoint HLS

O KiteRadar usa **HLS (HTTP Live Streaming)** para as câmeras ao vivo:

```
Servidor: cam1.kiteradar.com.br:8000
Protocolo: HLS (HTTP Live Streaming)
Formato: MPEG-TS (.ts segments)
```

### URL Pattern

```
http://cam{N}.kiteradar.com.br:8000/live/{SPOT_ID}/index.m3u8
```

### Spots Identificados

| Spot ID | Nome Provável | URL da Câmera |
|---------|---------------|---------------|
| `cofecoce` | Spot CE (Ceará) | `http://cam1.kiteradar.com.br:8000/live/cofecoce/index.m3u8` |

### Exemplo de Requisição (descoberto via interceptação)

```bash
# Segmento de stream (.ts)
curl 'http://cam1.kiteradar.com.br:8000/live/cofecoce/index27995.ts' \
  -H 'Host: cam1.kiteradar.com.br:8000' \
  -H 'Accept: */*' \
  -H 'User-Agent: AppleCoreMedia/1.0.0.22G100 (iPhone; U; CPU OS 18_6_2 like Mac OS X; en_us)'

# Playlist principal (m3u8)
curl 'http://cam1.kiteradar.com.br:8000/live/cofecoce/index.m3u8'
```

### Como Usar na Mensagem WhatsApp

Para incluir o link da câmera ao vivo, você pode:

**Opção 1: Link direto para o stream (players que suportam HLS)**
```
📹 Câmera ao vivo:
http://cam1.kiteradar.com.br:8000/live/cofecoce/index.m3u8
```

**Opção 2: Criar uma página web simples com player HLS**
```html
<!-- player.html no seu servidor -->
<video id="video" controls autoplay></video>
<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
<script>
  var video = document.getElementById('video');
  var hls = new Hls();
  hls.loadSource('http://cam1.kiteradar.com.br:8000/live/cofecoce/index.m3u8');
  hls.attachMedia(video);
</script>
```

**Opção 3: Link para o app/dashboard KiteRadar**
```
📹 Ver no KiteRadar:
https://view.kiteradar.com.br
```

### Descobrir Mais Spots

Para descobrir outros spot IDs do KiteRadar, você pode:

1. Usar o app KiteRadar e interceptar o tráfego (como você fez)
2. Tentar variações comuns: `cumbuco`, `taiba`, `paracuru`, `jeri`, etc.
3. Verificar se há um endpoint de listagem de spots

### Próximos Passos - Câmeras

- [ ] Testar URL `http://cam1.kiteradar.com.br:8000/live/cofecoce/index.m3u8`
- [ ] Descobrir spot IDs de outros locais (Cumbuco, Taíba, Jeri)
- [ ] Verificar se há outros servidores (cam2, cam3, etc.)
- [ ] Criar página HTML com player HLS para embedar na mensagem

---

## Links das Câmeras Descobertos

| Spot | Stream URL (HLS) | Status |
|------|------------------|--------|
| CE (cofecoce) | `http://cam1.kiteradar.com.br:8000/live/cofecoce/index.m3u8` | ✅ Descoberto |
| Cumbuco | A descobrir | ⏳ |
| Taíba | A descobrir | ⏳ |
| Jericoacoara | A descobrir | ⏳ |

> **Nota**: Os streams HLS podem não abrir diretamente no WhatsApp. Recomenda-se criar uma landing page com player ou usar o link do app KiteRadar.

---

## Exemplo de Mensagem WhatsApp (Versão Simples)

```
🌊 PREVISÃO KITESURF - 15/01/2025

📍 CUMBUCO
   💨 Vento: 22 kn (E)
   📐 Direção: MARAL ✅
   🌬️ Rajadas: 28 kn
   ⭐ Status: EXCELENTE

📍 TAÍBA
   💨 Vento: 18 kn (SE)
   📐 Direção: LATERAL ✅
   🌬️ Rajadas: 24 kn
   ⭐ Status: BOM

📍 JERICOACOARA
   💨 Vento: 25 kn (E)
   📐 Direção: MARAL ✅
   🌬️ Rajadas: 32 kn
   ⭐ Status: EXCELENTE

🔔 ALERTA: Condições ideais em Cumbuco
   entre 10h e 16h!

Bons ventos! 🪁
```

---

## Fluxo N8N Detalhado

### Workflow 1: Relatório Diário (6:00 AM)

```
[Cron Trigger 6:00]
    → [HTTP Request: Open-Meteo (todos os spots)]
    → [Function: Processar dados + classificar vento]
    → [Function: Gerar mensagem formatada]
    → [HTTP Request: Evolution API - Enviar WhatsApp]
```

### Workflow 2: Monitoramento Contínuo (a cada 30 min)

```
[Cron Trigger */30 * * * *]
    → [HTTP Request: Open-Meteo (hora atual)]
    → [IF: Vento > 15 kn E Lateral/Maral?]
        → SIM: [Function: Gerar alerta]
               → [HTTP Request: Evolution API]
        → NÃO: [NoOp]
```

### Workflow 3: Integração KiteRadar (se disponível API)

```
[Webhook: Receber dados KiteRadar]
    → [Function: Processar dados tempo real]
    → [IF: Condições ideais?]
        → SIM: [Function: Gerar alerta + link câmera]
               → [HTTP Request: Evolution API]
        → NÃO: [NoOp]
```

---

## Configuração Evolution API

### Endpoint para Envio de Mensagem

```bash
POST https://{SEU_DOMINIO}/message/sendText/{INSTANCE_NAME}

Headers:
  Content-Type: application/json
  apikey: {SUA_API_KEY}

Body:
{
  "number": "5585999999999",
  "text": "Sua mensagem aqui..."
}
```

### Exemplo no N8N (HTTP Request Node)

```json
{
  "method": "POST",
  "url": "https://evolution.seudominio.com/message/sendText/kitesurf-bot",
  "headers": {
    "Content-Type": "application/json",
    "apikey": "{{ $credentials.evolutionApiKey }}"
  },
  "body": {
    "number": "5585999999999",
    "text": "{{ $json.mensagemFormatada }}"
  }
}
```

---

## Checklist de Implementação

- [ ] Configurar Evolution API no Portainer/Docker
- [ ] Conectar WhatsApp via QR Code
- [ ] Criar workflow N8N para relatório diário
- [ ] Testar chamada Open-Meteo para spots do Ceará
- [ ] Implementar lógica de classificação de vento
- [ ] Configurar alertas de condições ideais
- [ ] Obter links das câmeras KiteRadar (se possível)
- [ ] Testar envio de mensagens WhatsApp
- [ ] Ajustar thresholds conforme feedback
