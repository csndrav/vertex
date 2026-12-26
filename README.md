<div align="center">

# Vertex

Deterministic pricing and overbooking optimizer in pure TypeScript.

[[https://img.shields.io/badge/TypeScript-~5.9-3178C6?style=flat-square&logo=typescript&logoColor=white]](tsconfig.json)
[[https://img.shields.io/badge/Node.js-24+-339933?style=flat-square&logo=node.js&logoColor=white]](package.json)
[[https://img.shields.io/badge/Target-ES2022-F7DF1E?style=flat-square&logo=javascript&logoColor=black]](tsconfig.json)
[[https://img.shields.io/badge/runtime%20deps-0-111827?style=flat-square]](package.json)

[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

</div>

---

## English

Vertex finds the ticket price `p` and sales quota `Q` for a single event with fixed capacity `C`. It evaluates discrete normal demand and conditional binomial attendance directly in TypeScript with no Monte Carlo sampling and zero runtime dependencies.

### Reference scenario (100 seats)

Preset: [`STRESS_EXAMPLE`](src/data/presets.ts) (`C = 100`, base attendance `88%`, stress attendance `93%`, overflow limit `5%`).

| Policy | Price | Quota | Expected profit | Risk @ 88% | Risk @ 93% |
| --- | ---: | ---: | ---: | ---: | ---: |
| `withoutOverbooking` | 111 | 100 | 5,164.95 | 0% | 0% |
| `base` | 107 | 112 | 5,235.70 | 2.27% | 9.92% |
| `stress` | 108 | 107 | 5,220.70 | 0.25% | 4.73% |

<p align="center">
  <img src="assets/vertex-tradeoff.png" alt="Vertex profit and overflow risk tradeoff for the 100 seat reference scenario" width="100%" />
</p>

At `Q = 112`, risk reaches 9.92% under 93% attendance. Keeping overflow risk at or below 5% in both scenarios lowers quota by 5 tickets, raises price by 1 unit, and reduces expected profit in the base scenario by 15.00 units.

### Model

For ticket price `p` and integer quota `Q`:

- **Sales:** Pre-truncation demand is normal with mean $\mu(p) = a - bp$ and standard deviation $\sigma$, floored to integers and capped at `Q`.
- **Attendance:** Conditional on `S = s` tickets sold, attendees follow $A \mid S = s \sim \text{Binomial}(s, r)$ independently.
- **Cost:** Variable cost applies to all attendees. Linear and quadratic overflow penalties apply only to attendance above `C`. Fixed cost applies even when `Q = 0`.
- **Objective:**

$$J(p, Q) = \mathbb{E}[\Pi(p, Q)] - \lambda \cdot \operatorname{Var}(\Pi(p, Q))$$

- **Constraints:** `base` enforces $\mathbb{P}(A > C) \le \alpha$ at `showUpRate`. `stress` enforces it at both `showUpRate` and `stressShowUpRate` while maximizing the base score `J`.
- **Tie-breaking:** Candidates within `SCORE_TOLERANCE = 1e-9` of the global maximum pick the smallest `quota`, then the lowest `price`.

> [!IMPORTANT]
> **Assumptions & limits**
> - Fixed single price throughout the sales window; `maxPrice` must sit on the grid and stay below `demandIntercept / priceSensitivity`.
> - Independent buyer attendance with identical probability (no correlated group arrivals or cancellations).
> - Current caps: `MAX_GRID_SIZE = 200_000` price/quota pairs and `MAX_TABLE_QUOTA = 1000`.

### Quickstart

Requires **Node.js 24+** (reference run: Node.js `24.11.0`, npm `11.6.1`).

```sh
npm ci
npm run typecheck
npm test
npm run --silent reproduce
```

`reproduce` prints one JSON report containing `modelVersion`, `units`, `input`, `gridSize` (141 prices × 121 quotas = 17,061 pairs), and unrounded results for `withoutOverbooking`, `base`, and `stress`.

Programmatic usage from the repo root:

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

Rates are proportions (for example `0.05` for 5%). Full types live in [`src/model/types.ts`](src/model/types.ts).

### API

Exported from [`src/model/index.ts`](src/model/index.ts):

| Symbol | Role |
| --- | --- |
| `evaluateScenario(input, decision)` | Evaluate one `{ price, quota }` pair, including prices between grid steps inside `[minPrice, maxPrice]`. |
| `optimizeScenario(input, mode)` | Search the full grid in `"base"` or `"stress"` mode. |
| `comparePolicies(scenario)` | Helper in [`src/pipeline/compare.ts`](src/pipeline/compare.ts) returning all three policies with metadata. |
| `ModelError` | `RangeError` subclass with typed `code` and `field`. |
| `SCORE_TOLERANCE` | Tie-breaking tolerance (`1e-9`). |
| `MAX_GRID_SIZE` | Grid pair limit (`200_000`). |
| `MAX_TABLE_QUOTA` | Attendance table quota limit (`1000`). |

Core output fields (`EvaluationResult`): `expectedSales`, `expectedProfit`, `profitStdDev`, `expectedOccupied`, `expectedOverflow`, `baseRisk`, `stressRisk`, `scoreJ`, `baseFeasible`, `stressFeasible`.

### Architecture

Dependencies flow strictly one way: `CLI -> Pipeline -> Model API`. `src/model/` and `src/data/` stay free of React, DOM, and Node-specific APIs.

```mermaid
flowchart LR
    CLI["src/cli/reproduce.ts"] --> Pipeline["src/pipeline/compare.ts"]
    Pipeline --> Model["src/model/index.ts"]
    Pipeline --> Presets["src/data/presets.ts"]
    Model --> Optimize["optimize.ts"]
    Model --> Evaluate["evaluate.ts"]
    Optimize --> Evaluate
    Optimize --> Grid["grid.ts"]
    Evaluate --> Dist["distributions.ts"]
    Evaluate --> Valid["validation.ts"]
    Grid --> Decimal["decimal.ts"]
    Dist --> Decimal
```

| Path | Responsibility |
| --- | --- |
| `src/model/index.ts` | Public engine API |
| `src/model/types.ts` | Input/output types, `ValidationCode`, `ModelError` |
| `src/model/decimal.ts` | Decimal scaling for demand thresholds and grid indices |
| `src/model/grid.ts` | Price index generation, quota limits, `MAX_GRID_SIZE` check |
| `src/model/validation.ts` | Input/decision validation and `MAX_TABLE_QUOTA` guard |
| `src/model/distributions.ts` | Normal upper tail, discrete sales mass, binomial attendance table |
| `src/model/evaluate.ts` | `prepareEvaluator` and weighted Welford moment accumulation |
| `src/model/optimize.ts` | Constraint filtering, tie-breaking, capped-quota baseline |
| `src/data/presets.ts` | `MODEL_VERSION`, `MODEL_UNITS`, `PDF_PRESET`, `STRESS_EXAMPLE` |
| `src/pipeline/compare.ts` | Three-policy comparison report |
| `src/cli/reproduce.ts` | JSON CLI runner |
| `benchmarks/optimize.ts` | Median and p95 latency checks across 7 workloads |
| `tests/` | `node:test` suites for math, validation, CLI, and ES2022 isolation |

### Commands

| Command | Purpose |
| --- | --- |
| `npm run typecheck` | Type check with `tsc --noEmit` |
| `npm test` | Run reference, numerical, validation, and architecture tests |
| `npm run benchmark` | Measure median and p95 optimization latency |
| `npm run --silent reproduce` | Emit reference JSON report to stdout |

See [`AGENTS.md`](AGENTS.md) for engine rules and regression test guidance.

---

## Bahasa Indonesia

Vertex menghitung harga tiket `p` dan kuota penjualan `Q` untuk satu acara berkapasitas tetap `C`. Distribusi permintaan normal diskret dan kehadiran binomial bersyarat dihitung langsung dalam TypeScript murni tanpa sampel Monte Carlo dan tanpa dependensi runtime.

### Skenario acuan (100 kursi)

Preset: [`STRESS_EXAMPLE`](src/data/presets.ts) (`C = 100`, kehadiran dasar `88%`, kehadiran tekanan `93%`, batas risiko overflow `5%`).

| Kebijakan | Harga | Kuota | Ekspektasi profit | Risiko @ 88% | Risiko @ 93% |
| --- | ---: | ---: | ---: | ---: | ---: |
| `withoutOverbooking` | 111 | 100 | 5.164,95 | 0% | 0% |
| `base` | 107 | 112 | 5.235,70 | 2,27% | 9,92% |
| `stress` | 108 | 107 | 5.220,70 | 0,25% | 4,73% |

<p align="center">
  <img src="assets/vertex-tradeoff.png" alt="Tradeoff eksak profit dan risiko overflow Vertex pada skenario acuan 100 kursi" width="100%" />
</p>

Pada `Q = 112`, risiko naik menjadi 9,92% saat tingkat kehadiran mencapai 93%. Menjaga batas risiko maksimal 5% di kedua skenario menurunkan kuota 5 tiket, menaikkan harga 1 satuan, dan mengurangi ekspektasi profit dasar sebesar 15,00 satuan.

### Model

Untuk harga tiket `p` dan kuota bilangan bulat `Q`:

- **Penjualan:** Permintaan sebelum pemotongan berdistribusi normal dengan rata-rata $\mu(p) = a - bp$ dan simpangan baku $\sigma$, dibulatkan ke bawah lalu dibatasi pada `Q`.
- **Kehadiran:** Untuk `S = s` tiket terjual, peserta hadir mengikuti $A \mid S = s \sim \text{Binomial}(s, r)$ secara independen.
- **Biaya:** Biaya variabel berlaku untuk semua yang hadir. Penalti linear dan kuadratik hanya berlaku pada peserta di atas kapasitas `C`. Biaya tetap tetap dihitung saat `Q = 0`.
- **Objektif:**

$$J(p, Q) = \mathbb{E}[\Pi(p, Q)] - \lambda \cdot \operatorname{Var}(\Pi(p, Q))$$

- **Kendala:** Mode `base` membatasi $\mathbb{P}(A > C) \le \alpha$ pada `showUpRate`. Mode `stress` membatasinya di `showUpRate` sekaligus `stressShowUpRate`, sambil tetap memaksimalkan skor dasar `J`.
- **Pemecah seri:** Kandidat dalam toleransi `SCORE_TOLERANCE = 1e-9` dari skor maksimum global dipilih dari `quota` terkecil, lalu `price` terendah.

> [!IMPORTANT]
> **Asumsi dan batas**
> - Satu harga tetap selama periode penjualan; `maxPrice` harus jatuh tepat di titik kisi dan kurang dari `demandIntercept / priceSensitivity`.
> - Setiap pembeli hadir independen dengan peluang sama (tidak memodelkan kedatangan atau pembatalan berkelompok).
> - Batas saat ini: `MAX_GRID_SIZE = 200_000` pasangan harga/kuota dan `MAX_TABLE_QUOTA = 1000`.

### Mulai cepat

Membutuhkan **Node.js 24+** (pengujian acuan: Node.js `24.11.0`, npm `11.6.1`).

```sh
npm ci
npm run typecheck
npm test
npm run --silent reproduce
```

Perintah `reproduce` mencetak satu laporan JSON berisi `modelVersion`, `units`, `input`, `gridSize` (141 harga × 121 kuota = 17.061 pasangan), serta hasil presisi penuh untuk `withoutOverbooking`, `base`, dan `stress`.

Contoh pemakaian langsung dari root repo:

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

Masukkan seluruh persentase sebagai proporsi (contoh `0.05` untuk 5%). Daftar tipe lengkap ada di [`src/model/types.ts`](src/model/types.ts).

### API

Diekspor dari [`src/model/index.ts`](src/model/index.ts):

| Simbol | Fungsi |
| --- | --- |
| `evaluateScenario(input, decision)` | Mengevaluasi satu pasangan `{ price, quota }`, termasuk harga di antara titik kisi selama dalam `[minPrice, maxPrice]`. |
| `optimizeScenario(input, mode)` | Mencari optimum pada seluruh kisi dengan mode `"base"` atau `"stress"`. |
| `comparePolicies(scenario)` | Helper di [`src/pipeline/compare.ts`](src/pipeline/compare.ts) untuk mengambil ketiga kebijakan beserta metadata. |
| `ModelError` | Subkelas `RangeError` dengan properti bertipe `code` dan `field`. |
| `SCORE_TOLERANCE` | Toleransi pemecah seri (`1e-9`). |
| `MAX_GRID_SIZE` | Batas pasangan kisi (`200_000`). |
| `MAX_TABLE_QUOTA` | Batas kuota tabel kehadiran (`1000`). |

Field utama pada `EvaluationResult`: `expectedSales`, `expectedProfit`, `profitStdDev`, `expectedOccupied`, `expectedOverflow`, `baseRisk`, `stressRisk`, `scoreJ`, `baseFeasible`, `stressFeasible`.

### Arsitektur

Arah dependensi satu arah: `CLI -> Pipeline -> Model API`. Modul `src/model/` dan `src/data/` bebas dari React, DOM, dan API khusus Node.

```mermaid
flowchart LR
    CLI["src/cli/reproduce.ts"] --> Pipeline["src/pipeline/compare.ts"]
    Pipeline --> Model["src/model/index.ts"]
    Pipeline --> Presets["src/data/presets.ts"]
    Model --> Optimize["optimize.ts"]
    Model --> Evaluate["evaluate.ts"]
    Optimize --> Evaluate
    Optimize --> Grid["grid.ts"]
    Evaluate --> Dist["distributions.ts"]
    Evaluate --> Valid["validation.ts"]
    Grid --> Decimal["decimal.ts"]
    Dist --> Decimal
```

| Lokasi | Tanggung jawab |
| --- | --- |
| `src/model/index.ts` | API publik mesin |
| `src/model/types.ts` | Tipe input/output, `ValidationCode`, `ModelError` |
| `src/model/decimal.ts` | Skala desimal untuk ambang permintaan dan indeks kisi |
| `src/model/grid.ts` | Pembentukan indeks harga, batas kuota, cek `MAX_GRID_SIZE` |
| `src/model/validation.ts` | Validasi input/keputusan dan batas `MAX_TABLE_QUOTA` |
| `src/model/distributions.ts` | Ekor normal atas, massa penjualan diskret, tabel kehadiran binomial |
| `src/model/evaluate.ts` | `prepareEvaluator` dan akumulasi momen Welford berbobot |
| `src/model/optimize.ts` | Penyaringan kendala, pemecah seri, pembanding tanpa overbooking |
| `src/data/presets.ts` | `MODEL_VERSION`, `MODEL_UNITS`, `PDF_PRESET`, `STRESS_EXAMPLE` |
| `src/pipeline/compare.ts` | Laporan perbandingan tiga kebijakan |
| `src/cli/reproduce.ts` | Runner CLI penghasil JSON |
| `benchmarks/optimize.ts` | Pengukuran latensi median dan p95 pada 7 beban kerja |
| `tests/` | Pengujian `node:test` untuk perhitungan, validasi, CLI, dan isolasi ES2022 |

### Perintah

| Perintah | Fungsi |
| --- | --- |
| `npm run typecheck` | Cek tipe dengan `tsc --noEmit` |
| `npm test` | Jalankan pengujian acuan, numerik, validasi, dan arsitektur |
| `npm run benchmark` | Ukur latensi median dan p95 optimasi |
| `npm run --silent reproduce` | Cetak laporan JSON acuan ke stdout |

Lihat [`AGENTS.md`](AGENTS.md) untuk aturan perubahan mesin dan pengujian regresi.

<div align="center">

[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

</div>
