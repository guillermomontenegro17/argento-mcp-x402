Argento Toolkit (argento-mcp-x402) 🇦🇷

Real-time Argentine financial data, BCRA credit risk, inflation adjustment, and tax validation via x402 micropayments (USDC on Base) and MCP.
Built on Cloudflare Workers with dual access: direct HTTP REST endpoints (x402 v2 compliant) and Model Context Protocol (MCP) over Streamable HTTP.

🔗 Live Endpoints

• Service Manifest & x402 Discovery: https://argento-mcp-x402.gifted-judge.workers.dev
• MCP Endpoint (Streamable HTTP): https://argento-mcp-x402.gifted-judge.workers.dev/mcp
• OpenAPI Specification: https://argento-mcp-x402.gifted-judge.workers.dev/openapi.json
• Well-Known x402 Manifest: https://argento-mcp-x402.gifted-judge.workers.dev/.well-known/x402.json

💳 Payment Details (x402 Protocol)

• Network: Base Mainnet (eip155:8453)
• Currency: USDC (0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913)
• Facilitator: https://facilitator.payai.network
• Recipient Wallet: 0x2D2eC269Fd328E81ed2aD65C79345afF1f649437

🛠️ Available Tools (REST & MCP)


Tool Name	REST Endpoint (GET)	Price (USD)	Description
riesgo_cuit
	/api/riesgo-cuit?cuit=30546689979	$0.02	Argentine company credit risk check from official BCRA Central de Deudores & Bounced Checks (returns green/yellow/red traffic light).
indices_y_ajuste
	/api/ajustar-monto?monto=100000&desde=2025-12-01&indice=ipc	$0.02	Adjusts an ARS amount between dates using official INDEC CPI (ipc), uva, cer, or icl indexes.
dias_habiles_ar
	/api/dias-habiles?fecha=2026-03-24&sumar_habiles=10	$0.01	Checks if a date is a business day or national/bridge holiday in Argentina (Law 27.399) and calculates business day deadlines.
cotizacion_dolar
	/api/dolar?tipo=blue	$0.01	Real-time USD/ARS exchange rates (oficial, blue, MEP, CCL, tarjeta, mayorista, cripto) via DolarApi.
indicadores_economia_ar
	/api/indicadores	$0.01	Latest monthly inflation, year-over-year inflation, and country risk index (EMBI+ Argentina).
validar_cuit
	/api/validar-cuit?cuit=30546689979	$0.01	Validates Argentine CUIT/CUIL format and AFIP/ARCA modulo 11 check digit.
ping
	/api/ping	Free	Server health and status check.


⚡ Quick Example (REST + x402)

curl -i "https://argento-mcp-x402.gifted-judge.workers.dev"


Returns HTTP/1.1 402 Payment Required with standard x402 payment requirements for autonomous AI agents.
