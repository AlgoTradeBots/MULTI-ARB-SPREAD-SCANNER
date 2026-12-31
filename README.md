
MULTI ARB SPREAD SCANNER (DEX ↔ CEX & CEX ↔ CEX)

A high-speed, local-first cryptocurrency arbitrage spread scanner built in Python using async REST and WebSockets. Designed for macOS and Windows with zero cloud dependencies — all API keys (Read-Only only) stay strictly on your local machine.

 * 📺 Full Live Demo & Configuration Walkthrough on YouTube: https://youtu.be/_olIQ7j3xHM?si=BfCPFlc6P5TihnCI

 * 💬 Inquiries, Purchase & Setup Support (Telegram): https://t.me/ira_ex (@ira_ex)
<img width="2850" height="1288" alt="Снимок 28 12 2026 в 12 34" src="https://github.com/user-attachments/assets/63ea9419-4464-44b7-b187-ac1499800e47" />

🔥 Key Highlights & Execution Workflow


 * Direct Click-to-Pool Navigation (TOP POOL): Click the interactive DexScreener link directly below the live terminal table to jump straight into the exact highest-liquidity or best-price DEX pool for the top opportunity—no manual contract hunting required.

 * True Net Profit Over Raw Spread: Automatically calculates real executable profit (Est. Profit) for your exact target trade volume (trade_amount_usdt) by walking CEX order book depth and deducting CEX taker fees, DEX slippage, and network gas costs.

 * Flexible Toggle Architecture: Enable or disable any blockchain network or centralized exchange in seconds (true / false) without touching code.

 * Automated Contract & Wallet Status Checks: Verifies smart contract addresses, network matches, and open deposit/withdrawal statuses via exchange APIs (SIGNAL (WS) / Contract OK vs. SIGNAL (No Key) / Monitor).

 * CSV Signal Logging: Automatically records every triggered arbitrage opportunity to scanner_signals.csv with timestamps, spreads, and direct DexScreener links.

⚙️ Complete config.yaml Configuration Guide

Every parameter of the scanner is controlled through a clean, human-readable config.yaml file:

1. Interface, Stream Mode & Proxy (stream_and_proxy)

 *   language ("EN" / "RU"): Switch the entire terminal interface and status labels between English and Russian.

 * stream_mode & hide_exchange_above_pct: Built-in privacy mode for live streaming or screen sharing—automatically masks exchange names under a custom badge whenever a spread exceeds your chosen threshold (e.g., 1.5%).

 * contact_info: Custom banner text displayed in the terminal header (e.g., "Telegram: @ira_ex").

 * proxy_url: Full support for HTTP / SOCKS5 proxies to bypass regional restrictions or distribute rate limits.

 * jupiter_api_key: Integration with the free Jupiter Developer Portal API for fast, reliable Solana DEX quotes.

2. Core Scanning & Trade Volume (general)


 * trade_amount_usdt (e.g., 100.0): Set your exact working trade size in USDT. The scanner walks the real CEX order book up to this exact dollar amount to ensure sufficient liquidity before calculating spreads.

 * min_trade_usdt (e.g., 5.0): Ignores thin/empty order books below your minimum liquidity floor.

 * enable_bridge_arb (true / false): Toggle cross-chain bridge arbitrage routing (powered by LI.FI) when buying on a DEX in one network and depositing to a CEX on another network, or restrict scanning to fast single-chain transfers (false)

 *  scan_interval_sec (e.g., 3): Refresh interval in seconds for recalculating spreads and updating the live terminal table.

 * table_rows_limit (e.g., 35): Number of top-ranked arbitrage rows displayed simultaneously on your monitor.

3. Risk Management, Slippage & Spread Thresholds (risk_management)


 * max_slippage_pct (e.g., 0.5): Expected DEX swap slippage percentage—automatically deducted from your estimated profit to prevent false alerts on volatile pools.

 * min_spread_instant_pct (e.g., 1.0): Minimum net profit threshold (%) required to trigger a signal on instant CEX ↔ CEX routes.

 * min_spread_transfer_pct (e.g., 1.0): Minimum net profit threshold (%) required for same-network DEX ↔ CEX transfers.

 * min_spread_bridge_pct (e.g., 4.0): Higher minimum net spread threshold (%) for cross-chain bridge routes to safely absorb longer bridge confirmation times.

4. Token Discovery & Manual Watchlist (token_discovery & watchlist)


 * auto_discovery & max_auto_tokens (e.g., 300): Automatically discovers and monitors hundreds of overlapping tokens across enabled DEX networks and CEX exchanges in real time.

 * min_dex_liquidity_usd & min_market_cap_usd: Filters out dead or illiquid DEX pools below your minimum USD liquidity and market cap thresholds (e.g., $1,000+).

 * wallet_check_interval_sec (e.g., 120): Background interval (in seconds) for refreshing CEX deposit/withdrawal statuses and smart contract matches.

 * use_watchlist & watchlist: Pin priority tokens by exact smart contract address, decimals, and network (e.g., WIF, JUP, BONK, PYTH on Solana) for continuous high-priority tracking regardless of auto-discovery rotation.

5. Blockchain Networks (networks)

Selectively enable (enabled: true) or disable (enabled: false) any supported network and customize estimated gas costs (est_gas_usd) deducted from net profit:

 * Enabled by default in example config: Solana (SOL, $0.02 gas), Base (BASE, $0.03 gas), BNB Chain (BSC, $0.15 gas).

 * Ready to toggle anytime: Arbitrum (ARBITRUM), Avalanche (AVALANCHE), Ethereum (ETH), Optimism (OPTIMISM), Polygon (POLYGON), and HyperEVM (HYPEREVM).

6. Centralized Exchanges & Sampling Priority (exchanges)

Independently toggle any exchange on or off (enabled: true/false), set custom taker fees (taker_fee_pct), and control scanning bandwidth allocation (weight_pct):

 * Supported CEX & Perp/Orderbook Venues: Bybit, Bitget, Gate.io, MEXC, Binance, OKX, KuCoin, WhiteBIT, Kraken, Hyperliquid, and Aster.

 * Read-Only API Security: Never requires trading or withdrawal permissions. Exchanges like Bitget, KuCoin, Kraken, Hyperliquid, and Aster work out of the box without keys, while optional Read-Only keys for Bybit, MEXC, Binance, and OKX unlock automated smart contract and deposit/withdrawal status verification.

 * Dynamic Bandwidth Weighting (weight_pct): Automatically redistributes token sampling quotas across active exchanges whenever you disable unused venues.
general: enable_bridge_arb: false min_trade_usdt: 5.0 scan_interval_sec: 3 table_rows_limit: 35 trade_amount_usdt: 100.0

risk_management: max_slippage_pct: 0.5 min_spread_bridge_pct: 4.0 min_spread_instant_pct: 1.0 min_spread_transfer_pct: 1.0

token_discovery: wallet_check_interval_sec: 120 auto_discovery: true max_auto_tokens: 300 min_dex_liquidity_usd: 1000 min_market_cap_usd: 1000 use_watchlist: true

networks: ARBITRUM: chain_id: 42161 enabled: false est_gas_usd: 0.05 name: Arbitrum type: EVM AVALANCHE: chain_id: 43114 enabled: false est_gas_usd: 0.05 name: Avalanche type: EVM BASE: chain_id: 8453 enabled: true est_gas_usd: 0.03 name: Base type: EVM BSC: chain_id: 56 enabled: true est_gas_usd: 0.15 name: BNB Chain type: EVM ETH: chain_id: 1 enabled: false est_gas_usd: 4.5 name: Ethereum type: EVM OPTIMISM: chain_id: 10 enabled: false est_gas_usd: 0.02 name: Optimism type: EVM POLYGON: chain_id: 137 enabled: false est_gas_usd: 0.01 name: Polygon type: EVM SOL: enabled: true est_gas_usd: 0.02 name: Solana type: SOL HYPEREVM: chain_id: 999 enabled: false est_gas_usd: 0.05 name: HyperEVM type: EVM

watchlist:

contract: EKpQGSJtjMFqKZ9KQanSqYXRcF8fBopzLHYxdM65zcjm decimals: 6 enabled: true network: SOL symbol: WIF
contract: JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN decimals: 6 enabled: true network: SOL symbol: JUP
contract: DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263 decimals: 5 enabled: true network: SOL symbol: BONK
contract: HZ1JovNiVvGrGNiiYvEozEVgZ58xaU3RKwX8eACQBCt3 decimals: 6 enabled: true network: SOL symbol: PYTH
exchanges: bitget: enabled: true taker_fee_pct: 0.1 weight_pct: 25 api_key: "" api_secret: "" password: "" bybit: enabled: true taker_fee_pct: 0.1 weight_pct: 25 api_key: "" api_secret: "" gate: enabled: true taker_fee_pct: 0.1 weight_pct: 25 api_key: "" api_secret: "" kraken: enabled: false taker_fee_pct: 0.26 weight_pct: 15 api_key: "" api_secret: "" kucoin: enabled: false taker_fee_pct: 0.1 weight_pct: 25 api_key: "" api_secret: "" password: "" mexc: enabled: true taker_fee_pct: 0.1 weight_pct: 25 api_key: "" api_secret: "" okx: enabled: false taker_fee_pct: 0.1 weight_pct: 25 api_key: "" api_secret: "" password: "" whitebit: enabled: false taker_fee_pct: 0.1 weight_pct: 25 api_key: "" api_secret: "" binance: enabled: false taker_fee_pct: 0.1 weight_pct: 25 api_key: "" api_secret: "" hyperliquid: enabled: false taker_fee_pct: 0.05 weight_pct: 15 aster: enabled: false taker_fee_pct: 0.05 weight_pct: 15

stream_and_proxy:
  language: "EN"
  stream_mode: false
  contact_info: "Telegram: @____"
  proxy_url: ""
  jupiter_api_key: "YOUR_FREE_JUPITER_API_KEY"
  hide_exchange_above_pct: 1.5


general:

  enable_bridge_arb: false
  
  min_trade_usdt: 5.0
  
  scan_interval_sec: 3
  
  table_rows_limit: 35
  
  trade_amount_usdt: 100.0
  

risk_management:

  max_slippage_pct: 0.5
  
  min_spread_bridge_pct: 4.0
  
  min_spread_instant_pct: 1.0
  
  min_spread_transfer_pct: 1.0
  

token_discovery:

  wallet_check_interval_sec: 120
  
  auto_discovery: true
  
  max_auto_tokens: 300
  
  min_dex_liquidity_usd: 1000
  
  min_market_cap_usd: 1000
  use_watchlist: true
  

networks:

  ARBITRUM:
  
    chain_id: 42161
    
    enabled: false
    
    est_gas_usd: 0.05
    
    name: Arbitrum
    
    type: EVM
    
  AVALANCHE:
  
    chain_id: 43114
    
    enabled: false
    
    est_gas_usd: 0.05
    
    name: Avalanche
    
    type: EVM
    
  BASE:
  
    chain_id: 8453
    enabled: true
    est_gas_usd: 0.03
    name: Base
    type: EVM
  BSC:
    chain_id: 56
    
    enabled: true
    
    est_gas_usd: 0.15
    
    name: BNB Chain
    
    type: EVM
    
  ETH:
  
    chain_id: 1
    
    enabled: false
    
    est_gas_usd: 4.5
    
    name: Ethereum
    
    type: EVM
    
  OPTIMISM:
  
    chain_id: 10
    
    enabled: false
    
    est_gas_usd: 0.02
    
    name: Optimism
    
    type: EVM
    
  POLYGON:
  
    chain_id: 137
    
    enabled: false
    
    est_gas_usd: 0.01
    
    name: Polygon
    
    type: EVM
    
  SOL:
  
    enabled: true
    
    est_gas_usd: 0.02
    
    name: Solana
    
    type: SOL
    
  HYPEREVM:
  
    chain_id: 999
    
    enabled: false
    
    est_gas_usd: 0.05
    
    name: HyperEVM
    
    type: EVM
    

watchlist:

  - contract: EKpQGSJtjMFqKZ9KQanSqYXRcF8fBopzLHYxdM65zcjm
  - 
    decimals: 6
    
    enabled: true
    
    network: SOL
    
    symbol: WIF
    
  - contract: JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN
  - 
    decimals: 6
    
    enabled: true
    
    network: SOL
    
    symbol: JUP
    
  - contract: DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263
  - 
    decimals: 5
    
    enabled: true
    
    network: SOL
    
    symbol: BONK
    
  - contract: HZ1JovNiVvGrGNiiYvEozEVgZ58xaU3RKwX8eACQBCt3
  - 
    decimals: 6
    
    enabled: true
    
    network: SOL
    
    symbol: PYTH
    

exchanges:

  bitget:
  
    enabled: true
    
    taker_fee_pct: 0.1
    
    weight_pct: 25
    
    api_key: ""
    
    api_secret: ""
    
    password: ""
    
  bybit:
  
    enabled: true
    
    taker_fee_pct: 0.1
    
    weight_pct: 25
    
    api_key: ""
    
    api_secret: ""
    
  gate:
  
    enabled: true
    
    taker_fee_pct: 0.1
    
    weight_pct: 25
    
    api_key: ""
    
    api_secret: ""
    
  kraken:
  
    enabled: false
    
    taker_fee_pct: 0.26
    
    weight_pct: 15
    
    api_key: ""
    
    api_secret: ""
    
  kucoin:
  
    enabled: false
    
    taker_fee_pct: 0.1
    
    weight_pct: 25
    
    api_key: ""
    
    api_secret: ""
    
    password: ""
    
  mexc:
  
    enabled: true
    
    taker_fee_pct: 0.1
    
    weight_pct: 25
    
    api_key: ""
    
    api_secret: ""
    
  okx:
  
    enabled: false
    
    taker_fee_pct: 0.1
    
    weight_pct: 25
    
    api_key: ""
      
    
    api_secret: ""
    
    password: ""
    
  whitebit:
  
    enabled: false
    
    taker_fee_pct: 0.1
    
    weight_pct: 25
    
    api_key: ""
    
    api_secret: ""
    
  binance:
  
    enabled: false
    
    taker_fee_pct: 0.1
    
    weight_pct: 25
    
    api_key: ""
    
    api_secret: ""
    
  hyperliquid:
  
    enabled: false
    
    taker_fee_pct: 0.05
    
    weight_pct: 15
    
  aster:
  
    enabled: false
    
    taker_fee_pct: 0.05
    
    weight_pct: 15
    
```

📬 Get Full Access & Setup Support

Interested in running MULTI ARB SPREAD SCANNER locally on your macOS or Windows machine?


• 💬 Telegram: https://t.me/ira_ex (@ira_ex)


• 📺 YouTube Video Guide: https://youtu.be/_olIQ7j3xHM?si=BfCPFlc6P5TihnCI


• 💼 Freelancehunt Portfolio: https://freelancehunt.com/freelancer/AlgoTradeBots.html
