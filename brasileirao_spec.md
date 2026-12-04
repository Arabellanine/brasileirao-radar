# BRASILEIRÃO DATA RADAR & PREDICTION ENGINE
### Technical Specification & API Sourcing Dossier

## 0. TECH SPONSORSHIP & REVENUE SPLIT GOVERNANCE
- **Technical Infrastructure Sponsor:** Mitch Enterprise Servers (Hosting, VPS nodes, high-availability data relays).
- **Software Architecture & Newsroom Engine:** Vitalii Nikolaev (Arabella Sovereign Orchestrator, Couriers, Infographics).
- **Revenue Split Model (Tripartite 1/3 Split):**
  1. **33.3% Mitch:** Return on hardware, server provisioning, and network transit.
  2. **33.3% Vitalii:** Product design, prompt engineering, code maintenance, and operations.
  3. **33.4% Continuous Development & R&D:** Dedicated treasury for API tiers (e.g. higher-limit Football APIs, Odds API upgrades), domain assets, and tooling.

---

## 1. APIS & DATA SOURCES EVALUATION

### A. Core Football Data (Standings, Fixtures, Lineups, Results)
1. **football-data.org (PRIMARY - Free Tier)**
   - **Cost:** Free forever (requires email registration).
   - **Coverage:** **Campeonato Brasileiro Série A (BSA)** is part of the standard 12 Tier 1 Free Competitions!
   - **Rate Limit:** 10 requests / minute.
   - **Data Provided:** Match fixtures, live scores, standings table, top scorers, head-to-head records.
   - **Endpoints:**
     - `/v4/competitions/BSA/standings`
     - `/v4/competitions/BSA/matches?status=LIVE`
     - `/v4/competitions/BSA/matches?dateFrom=YYYY-MM-DD&dateTo=YYYY-MM-DD`
     - `/v4/matches/{id}/head2head`

2. **API-Football (v3 - RapidAPI / api-sports.io)**
   - **Free Tier:** 100 requests / day.
   - **Use Case:** Enriching tactical lineups, detailed player ratings, and match events (cards, substitutions, VAR decisions).

3. **Public Editorial Feeds (Context & News)**
   - Globo Esporte (GE) RSS
   - UOL Esporte RSS
   - Agência Brasil (Public domain match photos with CC-BY attribution)

---

### B. Betting Stakes & Prediction Market Implied Probability
We do NOT run betting, take bets, or promote gambling. We invert betting markets to extract pure crowd-wisdom implied probability:
$$\text{Implied Probability \%} = \frac{1}{\text{Decimal Odds}} \times 100$$
*(Normalized across home/draw/away to strip bookmaker vig/overround).*

1. **The Odds API (the-odds-api.com)**
   - **Free Tier:** 500 requests / month.
   - **Sport Key:** `soccer_brazil_campeonato` (Brasileirão Série A).
   - **Markets:** `h2h` (1X2 Match Winner), `totals` (Over/Under 2.5 goals), `spreads`.
   - **Bookmakers Tracked:** Pinnacle (sharpest market benchmark), Bet365, Betfair Exchange.
   - **Update Schedule:** Pull every 4 hours pre-match; during match window pull once at halftime.

2. **Polymarket Sports API (Gamma Markets / PulseScore)**
   - **Endpoint:** `https://gamma-api.polymarket.com/events` filtered by soccer / Brasileirão.
   - **Live Prediction Market Feature:** Shares trade between 0.00 and 1.00 USD, representing direct market-priced probability without bookmaker margin!

---

## 2. THE THREE INFOGRAPHIC ENGINES

### 1. PRE-MATCH INFOGRAPHIC: "O Oráculo Tático" (Tactical Oracle)
- **Timing:** Generated 24h to 2h before kickoff.
- **Components:**
  - **Matchup Header:** Crests, Venue, Kickoff time, Round (Rodada).
  - **Implied Win Probability Dial:** Home % / Empate % / Away % (derived from Pinnacle/Betfair sharp consensus stripped of vig).
  - **Recent Form & Momentum Index:** Last 5 matches with goal differential bars.
  - **Goal Threat Distribution (Poisson Expected Goals xG estimate):** Likelihood of >1.5, >2.5, Both Teams to Score (BTTS).
  - **Head-to-Head History:** Last 5 clashes between clubs.

### 2. LIVE/IN-MATCH INFOGRAPHIC: "Radar de Pressão & Barômetro de Probabilidade"
- **Timing:** Live updates (Minute 15, Halftime, Minute 75).
- **Core Innovation (Live Stakes & Market Momentum):**
  - **Live Win Probability Waveform:** How the market probability shifted minute-by-minute after cards, goals, or dominance shifts.
  - **Market Sentiment Shift:** e.g. "Flamengo probability surged +18% following Palmeiras red card at 34'".
  - **Live Game Momentum & Danger Indicator:** Attacks, shots on target, possession dominance.
  - **Scoreline & Key Match Events Timeline.**

### 3. POST-MATCH INFOGRAPHIC: "Veredito da Rodada" (Post-Match Autopsy & League Impact)
- **Timing:** 5 to 15 minutes post final whistle.
- **Components:**
  - **Final Score & Match Story:** Scorers, xG performance vs actual score (e.g. "Eficiência Cirúrgica: 0.8 xG virou 2 gols").
  - **Expected vs Reality Shock Index:** e.g. "Zebra do Dia: Cuiabá tinha apenas 14% de probabilidade pré-jogo".
  - **Impact on Table (Impacto na Tabela):** Position changes (+2 ranks, into G4, or into Z4 relegation zone).
  - **Key Individual Standout:** MVP rating and match stats summary.
