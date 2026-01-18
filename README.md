# STAYCARIBBEAN---New-B2B-Vacation-Accommodation-Partner-Platform-Infrastructure
app/page.tsx
export default function HomePage() {
  return (
    <main className="min-h-screen bg-slate-50 p-10">
      <section className="max-w-6xl mx-auto">
        <h1 className="text-3xl font-bold mb-2">
          Island Hub — Preview Dashboard
        </h1>

        <p className="text-slate-600 mb-8">
          Regulatory-safe, investor-ready metrics preview environment.
        </p>

        <div className="grid grid-cols-1 md:grid-cols-4 gap-6 mb-10">
          <Metric title="Active Partners" value="87" />
          <Metric title="Approved Listings" value="412" />
          <Metric title="Island GMV (YTD)" value="$3.2M" />
          <Metric title="Compliance Score" value="94%" />
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
          <Card title="Permission Matrix (Enforced)">
            <ul className="space-y-2 text-sm text-slate-700">
              <li><strong>Island Admin:</strong> Fee rules, approvals, enforcement</li>
              <li><strong>Finance Admin:</strong> Payouts, escrow, reporting</li>
              <li><strong>Partner Admin:</strong> Properties, rates, bookings</li>
              <li><strong>Auditor:</strong> Read-only ledger access</li>
            </ul>
          </Card>

          <Card title="Fee Logic (Versioned)">
            <pre className="text-xs bg-slate-100 p-4 rounded-lg overflow-x-auto">
{`guestTotal = baseNightlyRate × nights + islandTax
partnerPayout = guestTotal × (1 − platformFeePct − islandFeePct)
platformRevenue = guestTotal × platformFeePct
islandRevenue = guestTotal × islandFeePct`}
            </pre>
          </Card>
        </div>
      </section>
    </main>
  )
}

function Metric({ title, value }: { title: string; value: string }) {
  return (
    <div className="bg-white rounded-2xl shadow p-6">
      <p className="text-sm text-slate-500">{title}</p>
      <p className="text-2xl font-semibold mt-1">{value}</p>
    </div>
  )
}

function Card({ title, children }: { title: string; children: React.ReactNode }) {
  return (
    <div className="bg-white rounded-2xl shadow p-6">
      <h3 className="font-semibold mb-4">{title}</h3>
      {children}
    </div>
  )
}
