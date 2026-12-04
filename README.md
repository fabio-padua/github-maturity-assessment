# GitHub Maturity Assessment

A local-first, consultant-led assessment for **GitHub Enterprise and GitHub Copilot**. Customer answers produce an explainable maturity dashboard, prioritized findings, a modernization-path recommendation, and an exportable action plan.

This is a custom advisory framework, **not an official GitHub assessment, certification, or compliance audit**.

## Public demonstration mode

The Azure deployment configuration builds **memory-only assessments**, with no database, automatic browser persistence, or answer telemetry. Refreshing or closing the page discards demo answers. Use fictional data. Explicit report/JSON downloads still work.

```powershell
npm run dev:demo
npm run build:demo
npm run test:demo
```

`.env.demo` enables `VITE_DEMO_MODE=true` at build time. The ordinary local development/build mode below retains the original consultant-led browser-saving behavior.

**Live Azure demo:** use the endpoint configured in the `AZURE_APP_URL` repository secret.

## Run locally

Use Node.js 24 LTS or newer.

```powershell
npm ci
npm run dev -- --host 127.0.0.1
```

Open the localhost URL printed by Vite. Choose **Start an assessment** for real customer work or **Explore sample dashboard** for a conspicuously synthetic example.

```powershell
npm test
npm run lint
npm run build
npx playwright install chromium
npm run test:e2e
```

For a production-build preview, run `npm run preview -- --host 127.0.0.1`. Vite is a local development/preview server, not a production hosting service.

## Customer workflow

1. Capture the customer, facilitator, date, developer count, required development platform, hosting target, and current GitHub plan. Platform options include GitHub, Azure DevOps, GitLab, Bitbucket, a mixed GitHub/Azure DevOps estate, and Other. Selecting Other requires a non-blank platform name before continuing. The plan options are GitHub Business and GitHub Enterprise, with explicit no-plan/not-confirmed states.
2. Answer 30 behavior-specific questions across six dimensions. Record evidence or notes; unknown answers remain unanswered. Not-applicable responses require a rationale and cannot exclude critical controls.
3. Review the dashboard, critical-control gaps, and recommended first workstream: **Optimize + Copilot**, **Hybrid**, **Migrate**, or **Secure DevOps**.
4. Review the report: current and proposed architecture, decision matrix, findings, 30/60/90-day roadmap, pilot plan, and complete response/evidence register.
5. Export JSON backups and Markdown reports, or print the report / save it as PDF using the browser.

Multiple assessments are isolated by identifier. JSON imports are validated and create **new copies**, never silently replacing existing customers. Deletion requires explicit confirmation. In local consultant mode, corrupt storage is preserved for recovery rather than overwritten.

## Scoring

| Dimension | Weight |
| --- | ---: |
| Enterprise & governance | 20% |
| Security & DevSecOps | 20% |
| Delivery & automation | 15% |
| Developer experience | 15% |
| Copilot & responsible AI | 20% |
| Strategy & change readiness | 10% |

Each answer is rated 0–4 using question-specific descriptions.

- **Dimension:** `sum(ratings) / (4 × rated-question count) × 100`.
- **Overall:** weighted mean of dimensions with numeric answers. Excluded dimensions' weights are renormalized.
- **Readiness:** equally weighted mean of assessed Governance, DevSecOps, and Change readiness dimensions.
- **Missing responses are not zero.** Scores remain provisional until every question is answered or justifiably excluded.
- Evidence-only notes are saved without being counted as an answer. Evidence notes are self-reported, not independently verified.
- The radar plots missing dimensions at the center for visualization only; the table and scoring logic preserve their unassessed state.

Levels use unrounded scores: Initial `[0,20)`, Developing `[20,40)`, Defined `[40,60)`, Managed `[60,80)`, and Optimizing `[80,100]`.

### Recommendation precedence

1. Unanswered critical controls or critical ratings below 2 → **Secure DevOps**. Missing controls are explicitly precautionary, not confirmed vulnerabilities.
2. Mixed GitHub/Azure DevOps estate or an Enterprise Server target → **Hybrid**.
3. Primary platform outside GitHub → **Migrate**.
4. Otherwise → **Optimize + Copilot**.

These are transparent advisory heuristics, not an automated architecture approval. Validate regulatory requirements, integration compatibility, hosting and feature eligibility, contracts, implementation capacity, and stakeholder priorities before committing to a target.

### Simplified customer details and compatibility

The customer-details page no longer collects integrations/dependencies, restrictions, proposed seats, unit prices, hours saved, or hourly rates. The business-case box, financial calculations, and associated report sections are removed entirely. The existing 30 maturity questions and scoring rules are unchanged, including questions about integrations, governance, and organizational constraints.

New JSON exports use **schema version 2**, with `githubPlan` and `otherPlatform`. Version 1 exports and existing local browser data are migrated when opened. Customers, dates, platform selections, ratings, and evidence are retained. The old Copilot subscription **is not inferred to be a GitHub subscription**: migrated records show the GitHub plan as not yet confirmed. Existing Other records need a platform name before continuing.

Removed fields are deliberately discarded during migration and are not included in new exports or reports. Keep an original exported file if those historical fields are needed elsewhere. In-memory local drafts can still be exported/imported with blank required details; the UI requires those details before entering questions or displaying results. The original browser storage key is retained so users' saved assessments are discovered; it may contain a version 2 snapshot after editing.

## Privacy and limitations

- No backend, sign-in, API tokens, analytics, external fonts, or automatic GitHub data collection.
- **Local consultant mode:** answers live in localStorage for this browser profile and origin. They are not encrypted by the app or synchronized. Anyone with access to the profile can read them.
- **Public demo mode:** answers live in memory only, not localStorage or sessionStorage. Refreshing discards them. Existing local-mode saved data is neither read nor overwritten by the demo.
- Do not enter credentials, secrets, or regulated personal data. Treat exports as customer-confidential files.
- In local mode, export a JSON backup before clearing site data. A different browser, host, or port has different storage.
- In local mode, storage errors are visible; export current work if the browser reaches its quota.
- In local mode, editing pauses if another tab changes storage, preventing silent cross-tab overwrites.
- Maximum 200 assessments and 5 MB per imported file in both modes. Actual browser storage limits may be lower in local mode.
- This first version is intended for facilitated sessions, not a hosted multi-tenant customer portal.
- Interface, questionnaire, recommendations, methodology, errors, and reports are available in English, Brazilian Portuguese, and Spanish. Server-backed customer collaboration remains outside scope.

## Languages and translation maintenance

Open the **user preferences menu** beside the avatar in the top bar and select **English**, **Português (Brasil)**, or **Español**. Language changes apply immediately without resetting answers, notes, or scores. Markdown exports and printed/PDF reports use the current language; JSON exports preserve the language-independent assessment schema and the customer's original input.

The locale is kept in the URL (`?lang=en`, `?lang=pt-BR`, `?lang=es`), not browser storage. Reloading preserves the language choice while **demo answers still disappear**. English is the default; dates and numeric report presentation use `Intl`.

- `src/i18n/en.ts` is the canonical copy catalog and defines the stable `MessageKey` union. Change wording there without renaming its key.
- `src/i18n/pt-BR.ts` and `src/i18n/es.ts` must implement every key with `satisfies Record<MessageKey, string>`; missing or misspelled keys fail the build.
- Use `useI18n().t(key, values)` for React copy and `translator(locale)` outside React. Keep whole messages with `{namedPlaceholders}` where ordering or counts matter; never concatenate translated fragments for new copy. Supply separate singular/plural messages.
- Question IDs, option indices, platform values, scoring rules, and JSON field names must never be translated. The model references canonical catalog copy; the display adapter localizes that copy without mutating customer records.
- Never send customer names, notes, or free text to a translation service. Only built-in synthetic sample text is localized; customer-authored content stays untouched.
- When adding a language, extend `locales`, `languageNames`, `catalogs`, and `resolveLocale` in `src/i18n/core.ts`, add its complete catalog, and extend the browser scenarios.
- `npm test` checks catalog parity, placeholders/whitespace, all question/answer/roadmap copy, and localized exports. `npm run test:e2e` and `npm run test:demo` exercise language switching and preservation on desktop/mobile.

## Project layout

`src/model.ts` contains the typed question bank and synthetic example. `src/scoring.ts` owns scoring, route selection, and roadmap generation. `src/storage.ts` validates persisted/imported data. `src/report.ts` generates portable reports. `src/App.tsx` provides the assessment workspace.

React + TypeScript + Vite. Vitest covers scoring, validation, and reports. Playwright covers the actual customer workflow, export/import, persistence, corrupt-storage handling, and responsive layouts on desktop and mobile.

`infra/` packages the demo using Node 24 and non-root Nginx on port 8080. Bicep defines a Consumption Container App (0.25 vCPU, 0.5 GiB, zero to one replica), a Basic private registry, and a user-assigned managed identity with registry-scoped AcrPull. No database or application telemetry is provisioned. The image build sets `VITE_DEMO_MODE=true`; normal local builds do not.

The runtime base in `infra/Dockerfile` is pinned by version and multi-platform digest to `nginx/nginx-unprivileged:1.30.7-alpine`, which includes the stable NGINX fix for [the Container Apps nginx2root advisory](https://github.com/microsoft/azure-container-apps/issues/1901). The [upstream unprivileged image](https://github.com/nginx/docker-nginx-unprivileged#supported-image-registries-and-platforms) now publishes to the `nginx` Docker Hub namespace. Keep the version and digest updated together; the image retains UID 101 and port 8080. This source update does not patch running revisions until an authorized operator rebuilds and deploys it.

## Azure deployment

The public demo runs in the Azure target configured through repository Actions Secrets. Do not commit the actual tenant, subscription, resource identifiers or endpoint to documentation. Images are built remotely in ACR; local Docker is not required. Registry admin credentials are disabled, and the app pulls images with managed identity.

Estimated cost is **US$5-6/month at low demo traffic**, not a spending cap. The Basic registry remains billable while compute scales to zero. Build compute, excess storage, egress, taxes, and unexpected traffic are excluded. Initial requests after idling may have a cold start.

### Continuous deployment

`.github/workflows/deploy.yml` gates the **latest successful `main` CI commit**, never a PR build. Only eligible runs enter a serialized release calling `deploy-azure.yml`; the lock covers both deployment and separate low-privilege live smoke checks. Failed or stale CI events cannot replace a pending eligible release. It uses OIDC, a separate managed identity, uniquely tagged ACR builds and immutable image digests, then checks the live build commit and all three language workflows on desktop/mobile. Main is rechecked before updating the Container App.

**Repository Actions Secrets must be configured before deployment.** The dedicated Azure deployment identity and scoped role were created on 2026-11-05. Follow [.azure/pipeline-setup.md](.azure/pipeline-setup.md) to enter the eight repository secrets manually. The optional `scripts/setup-azure-auth-for-pipeline.ps1` reconciles the identity/permissions and configures those secrets; it is not run by CI or CD. No client secret or password is required. Missing configuration fails explicitly.

The workflow explicitly passes repository Secrets to its reusable release workflow, rather than reading Actions Variables. `AZURE_APP_URL` goes directly to the smoke job instead of a secret-derived job output, preventing GitHub's output redaction from dropping the endpoint. The deployed endpoint must match that configured URL.

The current private personal repository is on GitHub Free: this enables automated deployment after CI but does **not** enforce PR/review or paid deployment-environment approvals. The setup documentation explains the main-ref federation and upgrade path.

To retry after setup or a failed deployment, dispatch **Deploy Azure demo** from `main`; successful CI for the latest main commit is still required. `npm run test:deployment` validates deployment gates and metadata handling. Set `$env:ASSESSMENT_URL = 'https://...'` in PowerShell, then run `npm run test:deployed` to exercise an already deployed site; it never starts a local fallback server.

### Manual operator deployment

After committing code changes, an authorized operator can still redeploy from the repository root in PowerShell:

Supply the intended target values through local environment variables; never save those values into this document. The manual path also needs `AZURE_LOCATION`. It reads the original creation tag from the existing resource group rather than overwriting it with a documented literal.

```powershell
$sub = $env:AZURE_SUBSCRIPTION_ID
$registry = $env:AZURE_CONTAINER_REGISTRY
$imageRepository = $env:AZURE_IMAGE_REPOSITORY
$tag = git rev-parse HEAD
$deployedBy = az account show --subscription $sub --query user.name -o tsv
$createdAt = az group show --subscription $sub --name $env:AZURE_RESOURCE_GROUP --query 'tags."created-at"' -o tsv
az acr build --subscription $sub --registry $registry --image "${imageRepository}:$tag" --file infra\Dockerfile --build-arg "SOURCE_SHA=$tag" . --no-logs
if ($LASTEXITCODE -ne 0) { throw 'Image build failed; deployment not started.' }
az deployment sub create --subscription $sub --location $env:AZURE_LOCATION --template-file infra\main.bicep --parameters '@infra\main.parameters.json' "containerImage=${registry}.azurecr.io/${imageRepository}:$tag" "deployedBy=$deployedBy" "createdAt=$createdAt" --name demo-code --query properties.provisioningState -o tsv
```

Keep the real image parameter on every deployment. `infra/main.parameters.json` is pinned to the initially deployed SHA image; the command above overrides it with the new commit. The generic Bicep default placeholder is only for first-time infrastructure bootstrapping.

The image publishes `build-info.json` with its source commit for live verification. Automated CD uses only `infra/deploy.bicep`, updating the existing Container App without reprovisioning the environment/registry or assigning roles. The operator command above reapplies the whole infrastructure and needs broader permissions; it is not the CD identity's deployment path. If Docker is built locally without `SOURCE_SHA`, the metadata is marked `unknown`, which automated smoke checks reject.

The CD wrapper deliberately supports only the existing unrestricted, HTTPS-only public-demo ingress. It rejects internal ingress, IP restrictions, client-certificate requirements and incompatible ingress customizations before applying the fixed template, and refreshes that check immediately before deployment. Supporting restricted hosting requires a reviewed template change that preserves those controls, not disabling them.

Delete the dedicated demo resource group when no longer needed; this permanently removes the app, environment, registry images, and managed identity:

```powershell
az group delete --subscription $env:AZURE_SUBSCRIPTION_ID --name $env:AZURE_RESOURCE_GROUP --yes --no-wait
```

## Reference material

- [GitHub Enterprise administration](https://docs.github.com/en/enterprise-cloud@latest/admin)
- [GitHub Copilot documentation](https://docs.github.com/en/copilot)
- The supplied modernization-assessment image informed the current-state → readiness → deliverables → journey structure.
