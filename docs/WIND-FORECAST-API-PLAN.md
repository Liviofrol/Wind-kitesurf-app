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

## Exemplo de Mensagem WhatsApp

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
