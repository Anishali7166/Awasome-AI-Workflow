# SE §14 — Performance Engineering

**Parent**: [SE_INDEX.md](../SE_INDEX.md) | **Layer**: L1 — Developer Bible
**Version**: v0.0.0 | **Classification**: ENTERPRISE+++

---

## 14.1 Performance Budgets

| Metric | Budget | Tool |
|:---|:---|:---|
| **App cold start** | [value] | [value] |
| **Time to interactive** | [value] | [value] |
| **OCR inference** | [value] | [value] |
| **Voice transcription** | [value] | [value] |
| **Contact search** | [value] | [value] |
| **Memory (desktop)** | [value] | [value] |
| **Memory (mobile)** | [value] | [value] |
| **Bundle size** | [value] | [value] |
| **Database query** | [value] | [value] |

## 14.2 Performance Testing

- **Baseline**: Recorded on every release, tracked over time
- **Regression**: Any p99 latency increase > 20% blocks release
- **Load testing**: Monthly, simulating 10K contacts + 100 concurrent operations
- **Profiling**: Memory and CPU profiling before every major release
## 14.3 Zero-Latency & Thread Management

### The 16ms Main-Thread Budget (Zero-Latency UX)
*   **Rule**: All filtering and searching must happen in the local state first before syncing. The main thread is strictly reserved for DOM painting and UI interactions.
    *   **Implementation**: ANY data transformation, sorting, or filtering operation that processes an array > 1,000 items MUST be offloaded to an isolated Web Worker. Relying solely on `useMemo` for heavy arrays blocks the thread (violating the 0ms perception) and is therefore banned for large data.

### Core Web Vitals Targets
*   **Rule**: All pages must meet "Good" Core Web Vitals thresholds.
    *   **Implementation**: Maintain the following targets:
        - **LCP (Largest Contentful Paint)**: < 2.5 seconds
        - **FID (First Input Delay)**: < 100 milliseconds
        - **CLS (Cumulative Layout Shift)**: < 0.1
        - **TTI (Time to Interactive)**: < 3 seconds on mid-range devices
        - **Bundle Size**: < 500KB gzipped (excluding model files)

### Hardware-Aware Virtualization (Systematic Degradation)
*   **Rule**: Any list displaying 100+ items must use virtualization, but buffers must degrade strictly based on device constraints.
    *   **Implementation**: Read `navigator.hardwareConcurrency` and `navigator.deviceMemory` on boot. If memory is < 8GB (e.g., a legacy mobile device), automatically shrink virtualization overscan buffers from 10 to 2, disable CSS backdrop-filters (glassmorphism), and disable heavy DOM animations to prevent OS-level Out-Of-Memory (OOM) kills.

### Performance Monitoring
*   **Rule**: Run Lighthouse CI on every PR.
    *   **Implementation**: Block merge if any metric drops below target threshold.

---
*SE §14 — Extracted from SOFTWARE_ENGINEERING_GUIDELINES.md v0.0.0*