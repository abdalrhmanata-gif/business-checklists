# Free business checklists with an owner and proof on every step

Twelve practical checklists for small teams: onboarding, offboarding, month-end close, cleaning, inspections and more. Each step says **who owns it**, **when it is due** and **what proof to keep**, so anyone can check the work later.

Free to use, copy and adapt under [CC BY 4.0](LICENSE). Plain Markdown: paste them into Notion, Google Docs, a wiki or your own tool. Prefer a spreadsheet? Every checklist is also a ready-made **Excel file** that opens in Google Sheets too, with a status dropdown, late steps in red and a warning when a step is marked done without proof.

## Use them in your AI assistant

Two free skills in this repository work in Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and other agents that read `SKILL.md`:

```bash
npx skills add abdalrhmanata-gif/business-checklists
```

- **[plan-to-checklist](skills/plan-to-checklist/SKILL.md)** turns a plan, notes or an SOP into steps with an owner, a due date and proof, and can give you a link that opens the list.
- **[business-checklists](skills/business-checklists/SKILL.md)** starts from one of the twelve checklists below and fits it to your business.

In Claude Code: `/plugin marketplace add abdalrhmanata-gif/business-checklists`, then `/plugin install checklists@zavqera`. The plugin also adds the [ZAVQERA connector](https://zavqera.com/ai), which asks you to sign in only when you want to save or track a checklist.

No terminal? In any assistant, paste this under a plan:

> Turn this plan into a checklist link. Fill in this address with a short title and the steps, and give it to me as one link I can click: `https://zavqera.com/make?title=TITLE&steps=STEP|STEP|STEP`. Write + for spaces, separate the steps with |, and leave out &, # and brackets.

## The checklists

### People and HR

| Checklist | Steps | For | Excel |
|---|---|---|---|
| [Employee onboarding](checklists/employee-onboarding-checklist.md) | 10 | Owners and operations leads who hire a few people a year and want every new hire to get the same, complete start. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/employee-onboarding-checklist.xlsx) |
| [Employee offboarding](checklists/employee-offboarding-checklist.md) | 9 | Small business owners and managers when someone resigns, is let go or finishes a fixed-term contract. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/employee-offboarding-checklist.xlsx) |
| [Access review](checklists/quarterly-access-review-checklist.md) | 8 | Owners, office managers and IT providers responsible for who can log in to what. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/quarterly-access-review-checklist.xlsx) |

### Clients and projects

| Checklist | Steps | For | Excel |
|---|---|---|---|
| [Client onboarding](checklists/client-onboarding-checklist.md) | 9 | Agencies, consultants and freelancers starting work with a new client. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/client-onboarding-checklist.xlsx) |
| [Project handoff](checklists/project-handoff-checklist.md) | 10 | Agencies, studios, consultants and freelancers finishing a project for a client. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/project-handoff-checklist.xlsx) |
| [Website launch](checklists/website-launch-checklist.md) | 12 | Agencies, freelancers and in-house teams launching a new or rebuilt website. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/website-launch-checklist.xlsx) |

### Finance and admin

| Checklist | Steps | For | Excel |
|---|---|---|---|
| [Month-end close](checklists/month-end-close-checklist.md) | 11 | Bookkeepers, accountants and owners who close the books for one business or many clients. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/month-end-close-checklist.xlsx) |
| [Vendor onboarding](checklists/vendor-onboarding-checklist.md) | 8 | Owners, office managers and bookkeepers who set up new suppliers, contractors and software vendors. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/vendor-onboarding-checklist.xlsx) |

### Operations and cleaning

| Checklist | Steps | For | Excel |
|---|---|---|---|
| [Opening and closing](checklists/restaurant-opening-closing-checklist.md) | 10 | Owners, managers and shift leads of restaurants, cafés, bakeries and bars. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/restaurant-opening-closing-checklist.xlsx) |
| [Cleaning schedule](checklists/kitchen-cleaning-schedule.md) | 10 | Restaurant and café owners, kitchen managers, cleaning teams and office managers. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/kitchen-cleaning-schedule.xlsx) |
| [Turnover cleaning](checklists/short-stay-turnover-cleaning-checklist.md) | 10 | Hosts, co-hosts, cleaning teams and property managers of short-stay rentals. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/short-stay-turnover-cleaning-checklist.xlsx) |

### Property

| Checklist | Steps | For | Excel |
|---|---|---|---|
| [Move-in and move-out inspection](checklists/move-in-move-out-inspection-checklist.md) | 8 | Landlords and property managers handing a rental to a tenant or getting it back. | [Download](https://github.com/abdalrhmanata-gif/business-checklists/raw/main/excel/move-in-move-out-inspection-checklist.xlsx) |

## How to use them

1. Open a checklist and copy it.
2. Write an owner and a due date next to each step.
3. Tick a step only when its proof is saved. A step without proof is not done.

Steps that depend on the law (for example Form I-9 in the US or right-to-work checks in the UK) name their country. Remove the ones that do not apply to you. These are general checklists, not legal, tax or accounting advice.

## Run them with your team

Every checklist here also runs free on **[ZAVQERA](https://zavqera.com/checklists?utm_source=github&utm_medium=library)**, where:

- each step goes to a person on your team, with a due date and an email reminder;
- people outside your team (a cleaner, a contractor) can mark their step done from an email, with a photo taken on the spot, without an account;
- your client gets one link with proof of every step;
- a checklist can repeat itself every day, week or month.

ZAVQERA is listed in [Claude's connector directory](https://claude.ai/directory/connectors/zavqera) and [ChatGPT's app directory](https://chatgpt.com/plugins/plugin_asdk_app_6b06be9879a48191875b5f3a7dd41f1b), so you can turn any plan from a chat into one of these checklists. More: [zavqera.com/ai](https://zavqera.com/ai?utm_source=github&utm_medium=library).

## Contributing

Found a missing step or an outdated rule? Open an issue or a pull request. Please link an official source for anything legal or regulatory.

## License

Text: [Creative Commons Attribution 4.0 International](LICENSE). You may share and adapt it for any purpose, including commercially, as long as you credit "ZAVQERA (zavqera.com)".
