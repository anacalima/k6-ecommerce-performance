# Relatório de Evidências de Performance — Gargalos Identificados (Bônus)

## 1. SLOs Avaliados
Durante os testes de carga na **E-commerce Performance Lab API** (`http://localhost:3000`), os endpoints foram avaliados frente aos seguintes Objetivos de Nível de Serviço (SLOs):
* **Latência média máxima esperada:** `<= 400 ms`
* **Taxa máxima de erros da aplicação:** `<= 1%`

Sob carga combinada (modelo fechado até 15 VUs + modelo aberto de 15 iterações/s), **3 endpoints violaram os SLOs**, comprovando gargalos de latência e disponibilidade na API.

---

## 2. Evidência 1 — Degradação de Latência em `GET /search/products`

* **Endpoint:** `GET /search/products?q={termo}`
* **SLO Violado:** Latência média (`avg <= 400 ms`)
* **Métricas Coletadas (`custom_tempo_busca_produtos`):**
  * **Média (`avg`):** **`780,17 ms`** (quase o dobro do limite de 400 ms)
  * **Percentil 90 (`p90`):** **`2.579,04 ms` (2,58 s)**
  * **Percentil 95 (`p95`):** **`2.971,37 ms` (2,97 s)**
  * **Máxima (`max`):** **`5.690,57 ms` (5,69 s)**

### Trecho do Código de Teste (`scenarios/ecommerce-flow.js`)
```javascript
const resBusca = http.get(`${baseUrl}/search/products?q=${itemProduto.busca}`, {
  tags: { name: 'GET /search/products' },
});
tempoBuscaProdutos.add(resBusca.timings.duration);
check(resBusca, { 'GET /search/products status 200': (r) => r.status === 200 });