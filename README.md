# WorkPulse — Project Management Workload

Web app untuk alokasi beban kerja, timesheet, deteksi lembur, dan pipeline project (Ongoing / Upcoming).

## Menjalankan

```bash
cd C:\Users\Vivobook\Projects\workpulse
npm install
npm run dev
```

Buka **http://localhost:5174** di browser (atau port alternatif jika 5174 sibuk).

## Fitur

- **Dashboard Analytics** — KPI, chart plan vs actual, alert overload/lembur, export CSV
- **Project Management Workload** — Pipeline Ongoing / Upcoming / Completed dengan progress bar
- **Workload Planner** — Alokasi jam per karyawan/job/hari (Manager)
- **Timesheet Portal** — Input jam aktual dengan deteksi lembur real-time (Staff)
- **Team & Jobs Directory** — Kelola anggota tim dan daftar job/client
- **Filter per pekan** — Data alokasi & timesheet difilter berdasarkan pekan yang dipilih

## Data

Data disimpan di `localStorage` browser. Gunakan tombol **Reset Demo** untuk memulihkan data contoh.

## Build production

```bash
npm run build
npm run preview
```
