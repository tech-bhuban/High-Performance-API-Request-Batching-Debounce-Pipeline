# ⚡ High-Throughput Request Batching & Debounce Ingestion Pipeline

A specialized Node.js edge telemetry ingestion tier designed to decouple synchronous client-facing HTTP response execution cycles from heavy asynchronous storage disk writes. 

## 🛠 Advanced Features
- **Hybrid Flush Mechanics**: Combines dual operational conditions: counts threshold bounds validation (`BATCH_LIMIT`) alongside strict fallback timeline windows (`DEBOUNCE_TIMER`).
- **Atomic State Protection**: Executes instant buffer shadow-cloning (`[...array]`) and pointer resets before entering async loops to ensure complete protection against runtime request drops.
- **Low-Overhead Streams**: Writes transactional payloads sequentially to file segments exclusively using non-blocking, append-mode `fs.createWriteStream` objects.
- **Resource Aware Validation**: Minimizes microservice thread context-switching rates by deferring internal storage writes until specified data density requirements compile.

## 🚀 Setup & Execution Tracking
1. **Initialize Dependency Space**:
   ```bash
   npm install express
   ```
2. **Start Pipeline Instances**:
   ```bash
   node server.js
   ```
3. **Simulate Live Burst Ingestion**:
   Send a rapid sequence of events to satisfy structural chunk parameters and force an automated flush:
   ```bash
   for i in {1..5}; do curl -X POST http://localhost:3000/api/telemetry -H "Content-Type: application/json" -d "{\"event\": \"click_event_$i\", \"metric\": $i}"; done
   ```
4. **Audit Pipeline Health Metrics**:
   Inspect the telemetry array balances dynamically via the infrastructure endpoint: `http://localhost:3000/api/pipeline/metrics`

## ⚙️ Engineering Principles Behind the Code
Executing hard file attachments or direct analytical database inputs on every user web interaction creates extreme disk saturation and bottleneck states under traffic spikes. This system creates an elegant in-memory structural shield that queues high-frequency traffic loads safely, executing decoupled processing steps smoothly when optimal parameters trigger.

## License
MIT
