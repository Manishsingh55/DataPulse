# DataPulse — AWS-Powered E-Commerce Sales Analytics Platform

A GitHub-ready React dashboard based on the AWS Cloud-Based Sales Data Pipeline in the industrial training presentation.

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Build
```bash
npm run build
```

## Deploy with GitHub + Vercel
1. Create a GitHub repository named `datapulse`.
2. Upload the contents of this folder (not the outer zip folder) to the repository.
3. Sign in to Vercel using GitHub and import the `datapulse` repository.
4. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.
5. Deploy. Each push to the connected GitHub branch will trigger a new deployment.

GitHub Pages is also possible, but Vercel is simpler for this Vite app.

## What works now
- Responsive dashboard with INR formatting and computed KPIs/charts.
- Bundled original uploaded `train.csv` (9,800 rows, 18 original columns) with `Shipping Days` derived.
- CSV upload and normalized sales-field mapping.
- Local ETL demonstration and `cleaned_sales.csv` download.
- AWS architecture and setup guidance.
- Athena-compatible SQL example library.

## Important data and cloud notes
- The bundled dataset is the uploaded original `train.csv`.
- Demo mode does not connect to AWS. No live AWS metrics or Athena results are claimed.
- The PPT describes S3 raw → EC2/Python/Pandas/Boto3 with IAM role → S3 processed → Athena → analytics.
- Keep AWS credentials out of frontend code and GitHub. Use an IAM role on EC2 and a secured backend/API for any future live AWS integration.
- Athena charges based on data scanned; check current AWS pricing before use.

## PPT reference facts
The presentation reports 9,800 records processed, 18 original columns, 19 after adding `Shipping Days`, missing Postal Code values handled, and 0 duplicate rows found. These are reported training results, not measurements of the synthetic sample.


## Source CSV limitations
The original CSV contains 18 columns and does not include Quantity or Profit. Sales are displayed in INR using a fixed reference conversion of ₹93.21 per US$1 (30 November 2026), not historical transaction-date exchange rates.
