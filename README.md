<h1 align="center">TaxInvoice</h1>
<p align="center">Calculate GST, preview your invoice, and export it as a PDF.</p>
<p align="center"><a href="https://invoicecacl.vercel.app/"><strong>Open calculator ↗</strong></a> &nbsp;·&nbsp; <a href="invoice.pdf">View sample PDF</a> &nbsp;·&nbsp; <a href="#run-locally">Run locally</a></p>

[![TaxInvoice interface showing the invoice builder, GST and discount inputs, and invoice preview panel](docs/images/taxinvoice-preview.webp)](https://invoicecacl.vercel.app/)

## Invoice workflow

| Step | What you do |
| --- | --- |
| **Add line items** | Enter item names, quantities, and unit prices. Add or remove rows as needed. |
| **Set discount and GST** | Enter an optional percentage discount and a GST rate. The app applies the discount before calculating GST. |
| **Review and export** | Check the subtotal, discount, taxable amount, GST, and final total. Export the validated invoice as a PDF. |

**Example** · A ₹1,000 subtotal with a 10% discount leaves ₹900 taxable. At 18% GST, the invoice total is **₹1,062.00**.

## Run locally

Use Node.js **22.12+** and npm.

```bash
git clone https://github.com/bobbydevarapu/Invoicecacl.git
cd Invoicecacl
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). Run `npm run build` to produce `dist/` and `npm run preview` to check that build locally.

<details>
<summary><strong>Implementation</strong></summary>

Built with **React 19**, **TypeScript**, **Vite**, and **React PDF**.

- [Calculation](src/utils/calculate.ts) handles line totals, discount, and GST.
- [Validation](src/utils/validate.ts) checks line items and percentage bounds.
- [Preview](src/components/InvoicePreview.tsx) presents totals, and [PDF layout](src/components/InvoicePDF.tsx) renders the downloadable invoice.

</details>
