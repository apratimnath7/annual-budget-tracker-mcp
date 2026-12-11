# Architecture & Technical Diagrams

This guide visualizes how **Annual Budget Tracker MCP** works under the hood—from the interactive browser popup you click through, to the 4-tab Excel formula engine, to local `.xlsx` and Google Drive delivery.

---

## 1. System Architecture

How MCP clients (AI assistants) and standalone browser previews connect through `src/index.js` and `src/mcp/server.js` to the core engines and the SEP-1865 interactive HTML popup.

```mermaid
flowchart TD
    subgraph Clients["User Entry Points"]
        MCP["MCP Clients (Antigravity, Claude Desktop, Cursor, VS Code)"]
        Browser["Local Browser User (npm run preview)"]
    end

    Entry["Entry Point (src/index.js)"]
    Server["MCP Server (src/mcp/server.js)"]

    MCP -->|"JSON-RPC 2.0 (stdio)"| Entry
    Browser -->|"HTTP Preview Server"| Entry
    Entry --> Server

    subgraph Surface["MCP Protocol Surface"]
        Tools["7 MCP Tools (launch, state, save, preview, drive, export, reset)"]
        Resources["3 MCP Resources (builder.html, state/current, schema/workbook)"]
        Prompts["3 MCP Prompts (create, rollover, review-alerts)"]
    end

    Server --> Tools
    Server --> Resources
    Server --> Prompts

    subgraph UI["Interactive SEP-1865 Popup"]
        Popup["SEP-1865 HTML Popup (builderAppHtml.js)"]
    end

    Resources -->|"ui://annual-budget-tracker/builder.html"| Popup
    Tools -->|"Hydrates & Updates"| Popup

    subgraph Core["Core Engines (Zero-PII & Database-Free)"]
        Schema["budgetSchema (4-Tab Rules & Generic Defaults)"]
        Preview["previewEngine (Live 4-Tab Recalculation)"]
        Excel["excelGenerator (ExcelJS .xlsx Builder)"]
        Drive["driveExporter (gdrive CLI / Runtime OAuth)"]
        Store["store (Local JSON Draft Persistence)"]
    end

    Tools --> Schema
    Tools --> Preview
    Tools --> Excel
    Tools --> Drive
    Tools --> Store
    Prompts --> Schema
    Preview --> Schema
    Excel --> Schema
```

---

## 2. Interactive HTML Popup & Preview-Edit-Save Sequence

Step-by-step message flow when a user launches the 5-step wizard, previews the 4-tab workbook, makes inline edits in Preview Mode, saves the draft, and exports the final file.

```mermaid
sequenceDiagram
    actor User
    participant Popup as SEP-1865 HTML Popup
    participant Host as MCP Host / Preview Server
    participant Core as Core Engines & Store
    participant Delivery as Local File / Google Drive

    User->>Host: Request new budget or open preview
    Host->>Core: Call budget_launch_wizard
    Core->>Core: Load saved draft or generic defaults (store + budgetSchema)
    Core-->>Popup: Render builder.html with hydrated JSON state
    User->>Popup: Complete 5-step wizard (year, income, accounts, plans, delivery)
    User->>Popup: Click "Customize & Preview Excel"
    Popup->>Host: Trigger budget_preview_compute
    Host->>Core: Run previewEngine across all 4 tabs
    Core-->>Popup: Return KPIs, Smart Alerts, Balances, and 4-Tab Grid Data

    loop Inline Customization in Preview Mode
        User->>Popup: Edit opening balance, baseline, or Monthly Log row
        Popup->>Popup: Mark state as Dirty (Unsaved Edits)
        Popup->>Host: Re-run budget_preview_compute
        Host->>Core: Recalculate formulas, balances, and charts
        Core-->>Popup: Refresh live 4-tab preview
    end

    User->>Popup: Click "Save Changes"
    Popup->>Host: Call budget_save_draft
    Host->>Core: Persist draft JSON via store
    Core-->>Popup: Confirm draft saved (clean state)

    User->>Popup: Click "Finalize Excel"
    Popup->>Host: Call budget_finalize_export
    Host->>Core: Generate 4-tab workbook via excelGenerator
    alt Local Download Selected
        Core-->>Delivery: Write .xlsx file or stream browser Blob download
    end
    alt Google Drive Selected
        Core->>Delivery: Upload .xlsx via driveExporter (optional Sheet conversion)
    end
    Delivery-->>User: Deliver ready-to-use Annual Budget Tracker
```

---

## 3. 4-Tab Excel Formula & Override Dependency Graph

Why you only ever need to type in one tab: `Monthly Log` is the single unlocked sheet with a `Date` column, and universal `COUNTIFS` / `SUMIFS` formulas automatically feed `Income`, `Transfers & Expenses`, and the 6-widget `Overview` dashboard.

```mermaid
flowchart LR
    subgraph Log["Tab 4: Monthly Log (UNLOCKED - ONLY Date Column)"]
        Opening["Opening Bank Balances (Jan 1 per Account)"]
        Txns["Transactions: Date, Month, Type, Item, Account, Amount, Notes"]
    end

    subgraph Override["Universal Override Formulas (Zero _xlfn.)"]
        Rule["COUNTIFS > 0 uses SUMIFS actuals; otherwise planned baseline"]
    end

    subgraph IncomeTab["Tab 2: Income (WARNING-LOCKED - No Date Column)"]
        Members["Household Member Rows (e.g. Primary Earner, Partner)"]
        TotalInc["Total Household Income (Jan-Dec & Annual)"]
    end

    subgraph ExpTab["Tab 3: Transfers & Expenses (WARNING-LOCKED - No Date & No Bank in Category)"]
        Groups["Grouped Categories: Transfers, Recurring Living, Big Plans, Savings, Personal"]
        TotalExp["Monthly & Annual Category Totals (Jan-Dec)"]
    end

    subgraph OverviewTab["Tab 1: Overview Dashboard (WARNING-LOCKED - No Date Column)"]
        Selector["Active Month Selector (Jan-Dec)"]
        W1["Widget 1: Monthly KPIs (Income, Expense, Saving, Net)"]
        W2["Widget 2: Smart Alerts (Formula-Derived IF/TEXT Bullets)"]
        W3["Widget 3: Expense Breakdown (Category Pie Chart)"]
        W4["Widget 4: Bank Start & End Balances (Per Account)"]
        W5["Widget 5: Yearly Income & Expense Trend (Jan-Dec)"]
        W6["Widget 6: Yearly Savings Trend (Jan-Dec)"]
    end

    Txns -->|"Matches Month, Type & Item"| Rule
    Rule --> Members
    Members --> TotalInc
    Rule --> Groups
    Groups --> TotalExp

    Selector --> W1
    Selector --> W2
    Selector --> W3
    Selector --> W4

    TotalInc --> W1
    TotalInc --> W2
    TotalInc --> W5
    TotalInc --> W6

    TotalExp --> W1
    TotalExp --> W2
    TotalExp --> W3
    TotalExp --> W5
    TotalExp --> W6

    Opening --> W4
    Txns -->|"Account Inflows & Outflows"| W4
```

---

## 4. Preview Mode State Machine

Lifecycle of your budget data inside the interactive HTML popup, ensuring you never lose edits accidentally and always know whether changes are saved or ready to export.

```mermaid
stateDiagram-v2
    [*] --> WizardSetup : Launch popup or Reset Draft

    WizardSetup --> PreviewGenerated : Click Customize & Preview Excel (budget_preview_compute)
    PreviewGenerated --> DirtyUnsavedEdits : Edit balance, baseline, or Monthly Log row
    DirtyUnsavedEdits --> PreviewGenerated : Live recalculate preview
    DirtyUnsavedEdits --> SavedDraft : Click Save Changes (budget_save_draft)
    SavedDraft --> DirtyUnsavedEdits : Continue inline editing

    PreviewGenerated --> FinalizedExport : Click Finalize Excel (no pending edits)
    SavedDraft --> FinalizedExport : Click Finalize Excel (budget_finalize_export)

    FinalizedExport --> DeliveredLocalOrDrive : Write .xlsx / Stream Blob / Upload to Drive
    DeliveredLocalOrDrive --> SavedDraft : Re-open to tweak & re-export
    DeliveredLocalOrDrive --> WizardSetup : Reset Draft (budget_reset_draft)
```

---

## 5. Dual-Delivery Flow (Local `.xlsx` vs Google Drive)

How the same finished 4-tab workbook can be delivered directly to your computer, uploaded to your Google Drive, or sent to both.

```mermaid
flowchart TD
    Start["User Clicks Finalize Excel (budget_finalize_export)"]
    Build["excelGenerator builds 4-Tab .xlsx Workbook"]
    Choice{"Selected Delivery Mode"}

    Start --> Build --> Choice

    Choice -->|"Local Only or Both"| LocalBranch["Local Delivery Path"]
    Choice -->|"Google Drive Only or Both"| DriveBranch["Google Drive Delivery Path"]

    subgraph LocalFlow["Local .xlsx Download"]
        LocalSave["Write .xlsx to BUDGET_DATA_DIR or OS Temp"]
        Blob["Stream Browser Blob Download (if in Popup/HTTP Preview)"]
        OpenLocal["Open in Microsoft Excel, Google Sheets, or LibreOffice Calc"]
        LocalSave --> OpenLocal
        Blob --> OpenLocal
    end

    subgraph DriveFlow["Google Drive Upload (driveExporter)"]
        Check["budget_check_drive_connection"]
        Route{"Available Auth Route"}
        CLI["Host gdrive Plugin CLI (Delegated Auth, Zero Token in Repo)"]
        OAuth["Runtime OAuth Access Token (Browser/Request Memory Only)"]
        Upload["Upload .xlsx to Google Drive"]
        Convert{"Convert to Google Sheets?"}
        NativeSheet["Create Native Google Sheets Spreadsheet"]
        RawXlsx["Keep .xlsx File on Google Drive"]

        Check --> Route
        Route -->|"Antigravity gdrive CLI"| CLI --> Upload
        Route -->|"Standalone Token"| OAuth --> Upload
        Upload --> Convert
        Convert -->|"Yes"| NativeSheet
        Convert -->|"No"| RawXlsx
    end

    LocalBranch --> LocalSave
    LocalBranch --> Blob
    DriveBranch --> Check
```

---

## 6. Database-Free Deployment & Free Hosting Topology

**Annual Budget Tracker MCP** requires zero external databases. You can run it privately on your own computer or deploy the stateless UI/API onto free hosting tiers.

```mermaid
flowchart LR
    subgraph LocalTopo["Option A: Local stdio MCP + Browser UI (Recommended)"]
        LClient["AI Assistant or Local Browser"]
        LNode["Node.js Process (src/index.js)"]
        LStore["Local JSON Draft (.annual-budget-tracker/)"]
        LXlsx["Local .xlsx Export"]
        LClient <--> LNode
        LNode <--> LStore
        LNode --> LXlsx
    end

    subgraph StaticTopo["Option B: Static Client-Side Web App (Free Tier)"]
        SHost["GitHub Pages or Cloudflare Pages"]
        SBrowser["User Browser (HTML Wizard + JS Preview + Blob .xlsx)"]
        SLocal["Browser localStorage Draft"]
        SHost -->|"Static HTML/JS/CSS"| SBrowser
        SBrowser <--> SLocal
    end

    subgraph ServerlessTopo["Option C: Serverless Stateless Function (Free Tier)"]
        FClient["Web Browser or Remote MCP Client"]
        FFn["Vercel or Cloudflare Workers (Stateless Compute)"]
        FDrive["Google Drive API (Request-Scoped OAuth Token)"]
        FBlob["Direct .xlsx Response Stream"]
        FClient -->|"JSON Budget Payload"| FFn
        FFn --> FBlob
        FFn -->|"Optional Upload"| FDrive
    end
```
