Control-M Job Color Codes with status
==========================================

🟢 Green — Completed Successfully (No ticket required)
🔴 Red — Failed (Sev-4)
🟡 Yellow — Running Long (Job still running beyond expected time)
🔵 Blue — Waiting / Held (Job waiting for: Dependency, File arrival, Manual release) - Not failed but impacts SLA
🟣 Pink / Purple — Rerun / Restarted / force-completed/ manually Intervention
🟠 Orange — Scheduled / Not Started

Tickets of sev-4, sev-5 are created automatically
Severity of tickets is raised manually to sev-3, sev-2, sev-1 as per offshore or onsite high level mngmt team decided in 
Incident bridge calls based on the amount of time taken to resolve, impact or loss

Raw Control-M Job Data
        ↓
Daily MIS (Operational View)
        ↓
Weekly MIS (Trend & Governance View)
        ↓
Monthly MIS (Management & Client View)

Job names Prefix
====================
Primary ownership platform based , 
LS Support does NOT own jobs.

They:

Own application logic

Handle data correctness

Validate reconciliation mismatches

Decide whether rerun is safe

They are engaged when:

Infra fix doesn’t resolve issue

Re-run fails

Data anomalies appear

governance is STAR MIS
BATCH_		STAR MIS
APP_ 	STAR MIS
RECON_	STAR MIS
ARCH_		STAR MIS
CLEAN_ / PURGE_	UNIX / DB	UNIX / DB	Operations	STAR MIS
BKP_    STAR MIS

Database jobs: DB, ORA, BAT_, PROC_
Windows jobs: WIN_, BAT_, RPT_
UNIX jobs: UX_, UNX_, SH_, FTP_, TRG_, DEP_
UNIX / Database: BATCH_, APP_, RECON_, ARCH_, CLEAN_, PURGE_, BKP_  

Batch operations were classified primarily by business function—such as Batch Processing, Reconciliation, Backup, and Reporting
and managed according to their execution platforms, including UNIX, Windows, and Database environments.

Function Comes First (MIS View)

MIS teams care about:
      Business impact
      SLA & severity
      Audit relevance

Platform Comes Second (Operations View)

Operations teams then act based on:

UNIX issues → shell / file / permissions
Windows issues → scripts / services
DB issues → locks / performance / space

Strict BFSI Compliance

Capital One environments were:

Highly audited
Required ticket creation for any deviation, even if resolved in minutes

High ticket volume due to scale and compliance
Managed high-volume production support operations generating 100+ daily tickets, 
including job failures, SLA breaches, dependency delays, and monitoring alerts, with the majority resolved within defined SLAs.

Map this into Excel KPIs for MIS dashboards

Simplified Ownership Flow (How It Worked Daily)

Operations detects failure (Control-M)

Platform team fixes infra issue

LS Support validates business/data

Operations reruns job

STAR MIS reports metrics
