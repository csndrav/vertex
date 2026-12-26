# Vertex

Deterministic pricing and overbooking optimizer in pure TypeScript.

[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

## English

Vertex finds a ticket price `p` and sales quota `Q` for a single event with fixed capacity `C`. It computes discrete normal demand and conditional binomial attendance directly in TypeScript with no random sampling and no runtime dependencies.

<p align="center">
  <img src="assets/vertex-mental-model.png" alt="Vertex mental model" width="100%" />
</p>

### 100 seat example

From [`STRESS_EXAMPLE`](src/data/presets.ts): `C = 100`, base attendance `88%`, stress attendance `93%`, overflow limit `5%`.

| Policy | Price | Quota | Expected profit | Risk at 88% | Risk at 93% |
| --- | ---: | ---: | ---: | ---: | ---: |
| `withoutOverbooking` | 111 | 100 | 5,164.95 | 0% | 0% |
| `base` | 107 | 112 | 5,235.70 | 2.27% | 9.92% |
| `stress` | 108 | 107 | 5,220.70 | 0.25% | 4.73% |

<p align="center">
  <img src="assets/vertex-tradeoff.png" alt="Expected profit and overflow risk across sales quotas" width="100%" />
</p>

At `Q = 112`, overflow risk reaches 9.92% under 93% attendance. Keeping risk at or below 5% in both scenarios drops quota by 5 tickets, adds 1 unit to price, and lowers expected profit by 15.00 units.

### Model

- Demand before truncation is normal with mean $\mu(p) = a - bp$ and standard deviation $\sigma$. Sales are floored to integers and capped at `Q`.
- Given `S = s` tickets sold, attendance follows $A \mid S = s \sim \text{Binomial}(s, r)$ independently.
- Variable cost applies to all attendees. Linear and quadratic overflow penalties apply only above capacity `C`. Fixed cost applies even when `Q = 0`.
- Objective:

$$J(p, Q) = \mathbb{E}[\Pi(p, Q)] - \lambda \cdot \operatorname{Var}(\Pi(p, Q))$$

- `base` enforces $\mathbb{P}(A > C) \le \alpha$ at `showUpRate`. `stress` enforces it at both `showUpRate` and `stressShowUpRate`, while still scoring on the base scenario.
- Ties within `1e-9` of the best score pick the smallest `quota`, then the lowest `price`.

Limits: fixed single price (`maxPrice` on the grid and below `demandIntercept / priceSensitivity`), independent buyer attendance, `MAX_GRID_SIZE = 200_000`, `MAX_TABLE_QUOTA = 1000`.

### Run

Requires Node.js 24+ (reference run: Node.js `24.11.0`, npm `11.6.1`).

```sh
npm ci
npm run typecheck
npm test
npm run --silent reproduce
```

`reproduce` writes one JSON report to stdout with `modelVersion`, `units`, `input`, `gridSize` (17,061 pairs), and unrounded results for `withoutOverbooking`, `base`, and `stress`.

```js
const { STRESS_EXAMPLE } = await import("./src/data/presets.ts");
const { evaluateScenario, optimizeScenario } = await import("./src/model/index.ts");

const input = { ...STRESS_EXAMPLE, maxOverflowProbability: 0.05 };
const manual = evaluateScenario(input, { price: 107, quota: 112 });
const base = optimizeScenario(input, "base");
const stress = optimizeScenario(input, "stress");

console.table([base.withoutOverbooking, base.best, stress.best]);
console.log(manual.baseFeasible, manual.stressFeasible); // true false
```

Rates are proportions (`0.05` means 5%). See [`src/model/types.ts`](src/model/types.ts) for all fields.

### API and layout

Exports in [`src/model/index.ts`](src/model/index.ts): `evaluateScenario`, `optimizeScenario`, `ModelError`, `SCORE_TOLERANCE`, `MAX_GRID_SIZE`, `MAX_TABLE_QUOTA`. For all three policies at once, use `comparePolicies` from [`src/pipeline/compare.ts`](src/pipeline/compare.ts).

| Path | What it does |
| --- | --- |
| `src/model/` | Pure ES2022 engine (`decimal.ts`, `grid.ts`, `validation.ts`, `distributions.ts`, `evaluate.ts`, `optimize.ts`, `types.ts`) |
| `src/data/presets.ts` | `MODEL_VERSION`, `MODEL_UNITS`, `PDF_PRESET`, `STRESS_EXAMPLE` |
| `src/pipeline/compare.ts` | Builds the three policy comparison object |
| `src/cli/reproduce.ts` | Prints the reference JSON report |
| `benchmarks/optimize.ts` | Median and p95 latency across 7 workloads |
| `tests/` | `node:test` checks for math, validation, CLI, and ES2022 isolation |

Commands: `npm run typecheck`, `npm test`, `npm run benchmark`, `npm run --silent reproduce`. Engine rules are in [`AGENTS.md`](AGENTS.md).

---

## Bahasa Indonesia

Vertex menghitung harga tiket `p` dan kuota penjualan `Q` untuk satu acara berkapasitas tetap `C`. Permintaan normal diskret dan kehadiran binomial bersyarat dihitung langsung dalam TypeScript murni tanpa sampel acak dan tanpa dependensi runtime.

<p align="center">
  <img src="assets/vertex-mental-model.png" alt="Vertex mental model" width="100%" />
</p>

### Contoh 100 kursi

Dari [`STRESS_EXAMPLE`](src/data/presets.ts): `C = 100`, kehadiran dasar `88%`, kehadiran tekanan `93%`, batas overflow `5%`.

| Kebijakan | Harga | Kuota | Ekspektasi profit | Risiko pada 88% | Risiko pada 93% |
| --- | ---: | ---: | ---: | ---: | ---: |
| `withoutOverbooking` | 111 | 100 | 5.164,95 | 0% | 0% |
| `base` | 107 | 112 | 5.235,70 | 2,27% | 9,92% |
| `stress` | 108 | 107 | 5.220,70 | 0,25% | 4,73% |

<p align="center">
  <img src="assets/vertex-tradeoff.png" alt="Ekspektasi profit dan risiko overflow terhadap kuota penjualan" width="100%" />
</p>

Pada `Q = 112`, risiko naik menjadi 9,92% saat kehadiran 93%. Jika batas 5% dipakai di kedua skenario, kuota turun 5 tiket, harga naik 1 satuan, dan ekspektasi profit turun 15,00 satuan.

### Model

- Permintaan sebelum pemotongan berdistribusi normal dengan rata rata $\mu(p) = a - bp$ dan simpangan baku $\sigma$. Penjualan dibulatkan ke bawah dan dibatasi pada `Q`.
- Untuk `S = s` tiket terjual, kehadiran mengikuti $A \mid S = s \sim \text{Binomial}(s, r)$ secara independen.
- Biaya variabel dihitung untuk semua yang hadir. Penalti linear dan kuadratik hanya dikenakan di atas kapasitas `C`. Biaya tetap tetap dihitung saat `Q = 0`.
- Objektif:

$$J(p, Q) = \mathbb{E}[\Pi(p, Q)] - \lambda \cdot \operatorname{Var}(\Pi(p, Q))$$

- `base` membatasi $\mathbb{P}(A > C) \le \alpha$ pada `showUpRate`. `stress` membatasinya di kedua tingkat kehadiran sambil tetap memakai skor dasar `J`.
- Seri dalam toleransi `1e-9` dari skor tertinggi dipilih dari `quota` terkecil, lalu `price` terendah.

Batas: satu harga tetap (`maxPrice` di kisi dan di bawah `demandIntercept / priceSensitivity`), kehadiran pembeli independen, `MAX_GRID_SIZE = 200_000`, `MAX_TABLE_QUOTA = 1000`.

### Jalankan

Butuh Node.js 24+ (acuan: Node.js `24.11.0`, npm `11.6.1`).

```sh
npm ci
npm run typecheck
npm test
npm run --silent reproduce
```

`reproduce` mencetak laporan JSON ke stdout berisi `modelVersion`, `units`, `input`, `gridSize` (17.061 pasangan), serta hasil tanpa pembulatan untuk `withoutOverbooking`, `base`, dan `stress`.

```js
const { STRESS_EXAMPLE } = await import("./src/data/presets.ts");
const { evaluateScenario, optimizeScenario } = await import("./src/model/index.ts");

const input = { ...STRESS_EXAMPLE, maxOverflowProbability: 0.05 };
const manual = evaluateScenario(input, { price: 107, quota: 112 });
const base = optimizeScenario(input, "base");
const stress = optimizeScenario(input, "stress");

console.table([base.withoutOverbooking, base.best, stress.best]);
console.log(manual.baseFeasible, manual.stressFeasible); // true false
```

Masukkan persentase sebagai proporsi (`0.05` untuk 5%). Semua field ada di [`src/model/types.ts`](src/model/types.ts).

### API dan struktur

Ekspor di [`src/model/index.ts`](src/model/index.ts): `evaluateScenario`, `optimizeScenario`, `ModelError`, `SCORE_TOLERANCE`, `MAX_GRID_SIZE`, `MAX_TABLE_QUOTA`. Untuk langsung mengambil ketiga kebijakan sekaligus, pakai `comparePolicies` dari [`src/pipeline/compare.ts`](src/pipeline/compare.ts).

| Lokasi | Isi |
| --- | --- |
| `src/model/` | Mesin ES2022 murni (`decimal.ts`, `grid.ts`, `validation.ts`, `distributions.ts`, `evaluate.ts`, `optimize.ts`, `types.ts`) |
| `src/data/presets.ts` | `MODEL_VERSION`, `MODEL_UNITS`, `PDF_PRESET`, `STRESS_EXAMPLE` |
| `src/pipeline/compare.ts` | Pembentuk objek perbandingan tiga kebijakan |
| `src/cli/reproduce.ts` | Pencetak laporan JSON acuan |
| `benchmarks/optimize.ts` | Median dan p95 latensi untuk 7 beban kerja |
| `tests/` | Pengujian `node:test` untuk hitungan, validasi, CLI, dan isolasi ES2022 |

Perintah: `npm run typecheck`, `npm test`, `npm run benchmark`, `npm run --silent reproduce`. Aturan mesin ada di [`AGENTS.md`](AGENTS.md).
