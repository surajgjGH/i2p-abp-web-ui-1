# Invoice-to-Pay ABP Simulation App (Web UI)

This is a fully browser-based simulation of an **Agent-Based Process (ABP)** for the **Invoice-to-Pay** workflow, including:

- ✅ Agents operating on business goals and objects
- 📋 A complete audit trail of all actions
- ⚠️ Anomaly detection in synthetic invoices
- 🖥 Visual interface with logs and tables

## 🗂 File Structure

```
.
├── index.html         # Main UI (self-contained simulation logic)
├── style.css          # Optional styling
├── abp.json           # Agent/goal/object definitions
└── data/
    └── invoices.json  # 1000 synthetic invoices (STP + anomalies)
```

## 🚀 To Run It

1. Upload this project to a **GitHub repository**
2. Deploy it to **Vercel** or **Netlify** as a static site

### Example using Vercel:

- Go to: https://vercel.com/import/git
- Select your GitHub repo with this app
- It will auto-deploy and give you a public URL

## 🧠 Key Features

- Simulates ABP execution across agents
- Handles both STP and exception scenarios
- Flags invoices with missing inputs or anomalies
- Interactive front-end with logs and audit table

## 🔄 Next Steps

- Add filtering or metrics
- Export audit logs as CSV
- Extend to support real-time agent execution tracking

Built for business simulations, agent design validation, and ABP demonstrations.