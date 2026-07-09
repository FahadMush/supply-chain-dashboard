# LuminaChain — Supply Chain Strategy & Inventory Analytics Dashboard

![LuminaChain Dashboard](assets/luminachain_dashboard_mockup.png)

An interactive, high-fidelity supply chain strategy and inventory optimization dashboard designed to address complex logistics and warehouse challenges. It benchmarks safety stock thresholds, analyzes expired/dead stock volumes, and evaluates freight carrier tenders to optimize logistical costs and reduce demurrage risks.

This dashboard is a reflection of data-driven achievements in supply chain roles at **Apex Electronics** (Safety Stock Optimization & Dead Stock Analysis) and **NovaComfort Logistics** (Carrier Rate Benchmarking & Logistical Orchestration).

## Key Features

1. **Inventory Strategy & Safety Stock Benchmarking**
   - Visualizes current safety stock limits vs. actual inventory on hand across warehouses.
   - Highlights reorder alerts based on safety thresholds (inspired by Apex Electronics' Contour Platform benchmarking).

2. **Dead Stock Ageing & Obsolescence Risk Tracker**
   - Monitors dead stock (90d+) and slow-moving stock (60d-90d) volumes and ageing.
   - Summarizes obsolescence cost exposure and alerts logistics teams to reallocate materials before expiration.

3. **Carrier Quotation & Lead-Time Matrix**
   - Maps freight carriers' quotation rates against their transit lead times.
   - Features volume bubble sizes to visually identify optimal 3PL partners for logistics tenders (inspired by NovaComfort Logistics' strategic cost reductions).

4. **Freight Price Negotiation Simulator**
   - Interactive sliding controls allow logistics managers to input projected shipment volumes and base carrier rates to calculate simulated cost savings.
   - Recommends route-bundling strategies dynamically.

5. **Interactive AI Copilot Terminal**
   - A mock conversational interface (simulating Gemini 1.5 Pro) that answers natural language queries about safety stock statuses, dead stock reallocations, and route optimizations.

## Technologies Used

- **Core**: HTML5, JavaScript (ES6)
- **Styling**: Tailwind CSS (Utility-first styling, glassmorphism, responsive grid layout)
- **Charts**: Chart.js (Grouped Bar Chart, Bubble Matrix Chart)
- **Icons**: FontAwesome 6
- **Typography**: Inter (UI font) & JetBrains Mono (Terminal/Data font) via Google Fonts

## How to Run

No build step or server setup is required. 

1. Clone this repository:
   ```bash
   git clone <repo-url>
   cd supply-chain-dashboard
   ```
2. Open `index.html` directly in any web browser (by double-clicking or dragging it into the window).

## Authors

* **Musfiq Bin Fahad** - Supply Chain & Business Analyst
* LinkedIn: [Musfiq Bin Fahad](https://www.linkedin.com/in/musfiq-bin-fahad-75141a1ab)
