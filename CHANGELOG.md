# Changelog

All notable changes to nrth are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/).

## [0.1.52](https://github.com/mortolian/nrth/compare/v0.1.51...v0.1.52) (2026-11-30)


### Bug Fixes

* close the open wealth year on a later recorded valuation ([e88d5ba](https://github.com/mortolian/nrth/commit/e88d5ba7d37d0dc7f4a5aa1ac7a92cdb5c3335eb))

## [0.1.51](https://github.com/mortolian/nrth/compare/v0.1.50...v0.1.51) (2026-11-30)


### Bug Fixes

* include cash after the last valuation in wealth yearly closing ([68bd70b](https://github.com/mortolian/nrth/commit/68bd70b04c779792a3d68cd83e4afc6b986aab3a))

## [0.1.50](https://github.com/mortolian/nrth/compare/v0.1.49...v0.1.50) (2026-11-11)


### Features

* enhance backup integrity verification and restoration process ([db375d2](https://github.com/mortolian/nrth/commit/db375d2f2e42890795ab9ba164071c9020ce7fe1))
* enhance backup process with instance_backup and takeout_backup structure ([b6e0f6a](https://github.com/mortolian/nrth/commit/b6e0f6ae580da15b10b2dd9e22b253edbd394c77))

## [0.1.49](https://github.com/mortolian/nrth/compare/v0.1.48...v0.1.49) (2026-11-11)


### Features

* enhance backup process with integrity verification and improved restoration ([437c1df](https://github.com/mortolian/nrth/commit/437c1dfe5edeefe354ae31ec6516283f5a0e379d))

## [0.1.48](https://github.com/mortolian/nrth/compare/v0.1.47...v0.1.48) (2026-11-11)


### Features

* enhance takeout notifications with email support ([236057a](https://github.com/mortolian/nrth/commit/236057ab10a1affcac89d258cfae6d2e0c23f09f))

## [0.1.47](https://github.com/mortolian/nrth/compare/v0.1.46...v0.1.47) (2026-11-11)


### Documentation

* add sample business setup instructions for local development ([46d4b4f](https://github.com/mortolian/nrth/commit/46d4b4f363c5d998cc7b0bac5c389a8e05ed5b7d))

## [0.1.46](https://github.com/mortolian/nrth/compare/v0.1.45...v0.1.46) (2026-11-10)


### Features

* add statement filter reports functionality ([da8d767](https://github.com/mortolian/nrth/commit/da8d7678ecdb5cc2bf30896e4cef3dd3434c34fa))
* enhance statement filter reports with suggestions and preview functionality ([edd789c](https://github.com/mortolian/nrth/commit/edd789ca856704efaeafd16e6d0d65ae65f6ea70))


### Bug Fixes

* reorder columns in statement filter reports for consistency ([de8a9f5](https://github.com/mortolian/nrth/commit/de8a9f5c7456f7f069347a105edf1999059d78c4))

## [0.1.45](https://github.com/mortolian/nrth/compare/v0.1.44...v0.1.45) (2026-11-03)


### Bug Fixes

* tighten report PDF layout to use less paper ([0edf3cb](https://github.com/mortolian/nrth/commit/0edf3cbb60e6362e2cc3c87878c0eb47fdd7fff2))

## [0.1.44](https://github.com/mortolian/nrth/compare/v0.1.43...v0.1.44) (2026-10-14)


### Features

* add aged receivables and client statement reports with PDF export functionality ([594aed8](https://github.com/mortolian/nrth/commit/594aed8de5b10fa0662326d7c089fdf09e9de3fe))
* add income report feature and update reports navigation ([833bf39](https://github.com/mortolian/nrth/commit/833bf39ce5822f2b854a901dc9d6566227fb6868))
* enhance income report functionality with detailed and summary views ([a50b291](https://github.com/mortolian/nrth/commit/a50b2913223b64a21b24fa406b1bd34524e4b29a))

## [0.1.43](https://github.com/mortolian/nrth/compare/v0.1.42...v0.1.43) (2026-10-12)


### Features

* add email notifications for created recurring invoices and expenses ([0daf858](https://github.com/mortolian/nrth/commit/0daf858f01b3a73ce9d8990cba6f29135284dfb0))
* enhance estimate email template with markdown and total formatting ([bdde6cc](https://github.com/mortolian/nrth/commit/bdde6ccfb4b81b1d93d3a79af1c344caf48c59b5))
* implement dynamic pagination across various controllers and components ([57bd611](https://github.com/mortolian/nrth/commit/57bd6118f3f7c88a939b45d09c4f8a4412f8853b))
* implement sticky filters across various controllers ([002fb0f](https://github.com/mortolian/nrth/commit/002fb0f2a62be96ef5d0ef4f9e30a333aca90625))
* implement sticky filters functionality across various components ([336db93](https://github.com/mortolian/nrth/commit/336db93b4e3e3df1de546cabcb27fd9ccbaf7edd))

## [0.1.42](https://github.com/mortolian/nrth/compare/v0.1.41...v0.1.42) (2026-10-05)


### Features

* **backup:** show S3 and path copies in status email ([3d4486d](https://github.com/mortolian/nrth/commit/3d4486d3360ed92620a4abcd2a724d982bd1f326))


### Documentation

* enhance NFS mount instructions for backups ([783628c](https://github.com/mortolian/nrth/commit/783628c304837ccdc6c11629c5a7a140ab917c28))

## [0.1.41](https://github.com/mortolian/nrth/compare/v0.1.40...v0.1.41) (2026-10-05)


### Bug Fixes

* **backup:** keep NFS path on test and mirror without file locks ([2448407](https://github.com/mortolian/nrth/commit/2448407a39aec2fbc8e539357d7df38d6f43aedd))

## [0.1.40](https://github.com/mortolian/nrth/compare/v0.1.39...v0.1.40) (2026-09-29)


### Features

* **trips:** add purpose override functionality for trip imports ([5f5a839](https://github.com/mortolian/nrth/commit/5f5a83960690e48ced012bd12d5adb4b71e3aa1e))

## [0.1.39](https://github.com/mortolian/nrth/compare/v0.1.38...v0.1.39) (2026-09-16)


### Features

* **expenses:** add receipt not required feature for expenses ([80ab8d2](https://github.com/mortolian/nrth/commit/80ab8d26ea8722022cff91a141acbb5fcd0bce3d))

## [0.1.38](https://github.com/mortolian/nrth/compare/v0.1.37...v0.1.38) (2026-09-16)


### Features

* **dashboard:** enhance recent transactions to include supplier information ([c889bcd](https://github.com/mortolian/nrth/commit/c889bcd563068d0a37100aed1f5f64b2230d6c38))

## [0.1.37](https://github.com/mortolian/nrth/compare/v0.1.36...v0.1.37) (2026-09-15)


### Features

* **expenses:** show description on recurring expense list ([9d49919](https://github.com/mortolian/nrth/commit/9d4991900168571060207f3160ddea2cb570981c))
* **expenses:** update recurring expense form to include total amount with VAT ([103bed0](https://github.com/mortolian/nrth/commit/103bed0de1965d1c16031d24911c0a426c1982b4))

## [0.1.36](https://github.com/mortolian/nrth/compare/v0.1.35...v0.1.36) (2026-09-15)


### Features

* **expenses:** make recurring from expense or bank line ([6a7ae9a](https://github.com/mortolian/nrth/commit/6a7ae9a029f87be8d035d73b95d53bf3cf99f497))

## [0.1.35](https://github.com/mortolian/nrth/compare/v0.1.34...v0.1.35) (2026-09-15)


### Features

* **expenses:** improve recurring expense supplier UX and supplier entry points ([fe1f833](https://github.com/mortolian/nrth/commit/fe1f8335f7f5ee92c52d5bad6fcb0f06b24e637a))

## [0.1.34](https://github.com/mortolian/nrth/compare/v0.1.33...v0.1.34) (2026-09-15)


### Bug Fixes

* **dashboard:** show recent transaction amounts including tax ([267bb8a](https://github.com/mortolian/nrth/commit/267bb8a0944a65a7340ea53084df0df3de64d0a9))

## [0.1.33](https://github.com/mortolian/nrth/compare/v0.1.32...v0.1.33) (2026-09-15)


### Features

* **expenses:** add recurring expenses ([e1c0463](https://github.com/mortolian/nrth/commit/e1c0463e21a6478cb963d504333d018ba35f9d7d))

## [0.1.32](https://github.com/mortolian/nrth/compare/v0.1.31...v0.1.32) (2026-09-15)


### Features

* **expenses:** add description filter to expense index and enhance receipt handling ([dd8988c](https://github.com/mortolian/nrth/commit/dd8988cded0c134d1f454615fa323c33c2d7d6c5))
* **expenses:** enable expense creation from unmatched bank debits and enhance prefill functionality ([a4bd3c0](https://github.com/mortolian/nrth/commit/a4bd3c015d0842b9b67e35cac5e6eb7fb200bda4))
* **invoicing:** add totalBusinessCurrencyCents method and update invoice exports ([6e4a255](https://github.com/mortolian/nrth/commit/6e4a2551cfe8577b6e361d5617d4054cd49bbf17))

## [0.1.31](https://github.com/mortolian/nrth/compare/v0.1.30...v0.1.31) (2026-09-14)


### Features

* **portfolio:** add last valued date to asset overview and update UI ([4d801ea](https://github.com/mortolian/nrth/commit/4d801eab623b8922fd922b9b8ebb975603496d33))

## [0.1.30](https://github.com/mortolian/nrth/compare/v0.1.29...v0.1.30) (2026-09-13)


### Features

* **expenses:** implement remembered filters for expense index and enhance expense deletion functionality ([e114b5d](https://github.com/mortolian/nrth/commit/e114b5d36d734cf289a31fde59e04084f07aff64))

## [0.1.29](https://github.com/mortolian/nrth/compare/v0.1.28...v0.1.29) (2026-09-03)


### Features

* **banking:** improve multi-file import functionality and enhance user experience ([a38d1b9](https://github.com/mortolian/nrth/commit/a38d1b9c48aab31a565bb8c2a82273064601381e))
* **upload:** enhance file upload functionality with drag-and-drop support and file validation ([2f339c9](https://github.com/mortolian/nrth/commit/2f339c9d8f5d22c84bec9edf2279842ef2e403c2))

## [0.1.28](https://github.com/mortolian/nrth/compare/v0.1.27...v0.1.28) (2026-09-03)


### Features

* **banking:** enhance import history management and transaction handling ([438f44e](https://github.com/mortolian/nrth/commit/438f44ee10529687fd3164cd8bdeb211ca85b352))
* **invoicing:** add financial year paid income summary and sorting functionality ([6ba2bbd](https://github.com/mortolian/nrth/commit/6ba2bbd5f6cf21c3556f5688f2bffd06c09ce6a6))
* **migration:** add migration to drop unused `envelope_cents` column and update allowlist ([bf593cc](https://github.com/mortolian/nrth/commit/bf593cc5153cfe1a3ab711e70ea078bc64222f3c))

## [0.1.27](https://github.com/mortolian/nrth/compare/v0.1.26...v0.1.27) (2026-08-23)


### Bug Fixes

* tighten card chrome and remove nested table borders ([bf8fec6](https://github.com/mortolian/nrth/commit/bf8fec622a3619bcc31aab81fb0ad1700d58f77a))

## [0.1.26](https://github.com/mortolian/nrth/compare/v0.1.25...v0.1.26) (2026-08-23)


### Features

* **budgeting:** add category and item reordering functionality ([c8a1d95](https://github.com/mortolian/nrth/commit/c8a1d95cfc10036822cb98bd59095da28e2d63f6))
* **budgeting:** add footer slot to AppTable and enhance item display in Budgeting page ([bfad314](https://github.com/mortolian/nrth/commit/bfad3149aa32d14b23477296f438fe4506605afa))
* **page-header:** enhance PageHeader component to include status slot for dynamic status display ([3748e01](https://github.com/mortolian/nrth/commit/3748e01133e63b037d536eac01b9a4cecc889f92))


### Bug Fixes

* **config:** update paths in jsconfig.json and tsconfig.json to use relative paths ([56983bf](https://github.com/mortolian/nrth/commit/56983bf27424a60526c86e19332fdb2c57653bb0))

## [0.1.25](https://github.com/mortolian/nrth/compare/v0.1.24...v0.1.25) (2026-08-22)


### Features

* **budgeting:** plan-first budgets with optional period and annual cadence ([5b83f31](https://github.com/mortolian/nrth/commit/5b83f31aaf4b93d4bf072e2b9062765c8c109d7f))

## [0.1.24](https://github.com/mortolian/nrth/compare/v0.1.23...v0.1.24) (2026-08-22)


### Features

* **dashboard:** format revenue chart currency and show FY period ([77ed43e](https://github.com/mortolian/nrth/commit/77ed43ec6c217a95186066944ac72e9db6267954))

## [0.1.23](https://github.com/mortolian/nrth/compare/v0.1.22...v0.1.23) (2026-08-22)


### Bug Fixes

* **accounting:** exclude void reversals from period revenue totals ([ee81ab7](https://github.com/mortolian/nrth/commit/ee81ab7ce43525ae5181cec4e88df97c2563cbdd))

## [0.1.22](https://github.com/mortolian/nrth/compare/v0.1.21...v0.1.22) (2026-08-22)


### Features

* **invoicing:** include bank amount for foreign currency payments in invoice details ([0293ca4](https://github.com/mortolian/nrth/commit/0293ca456e23d5067223279ce1792132992360c8))

## [0.1.21](https://github.com/mortolian/nrth/compare/v0.1.20...v0.1.21) (2026-08-22)


### Bug Fixes

* **invoicing:** post foreign-currency ledger in book currency ([3660d13](https://github.com/mortolian/nrth/commit/3660d13a38772119e9e0f003204de493d5eead79))

## [0.1.20](https://github.com/mortolian/nrth/compare/v0.1.19...v0.1.20) (2026-08-21)


### Bug Fixes

* **invoicing:** keep bank received stable when payment date changes ([6ca47a0](https://github.com/mortolian/nrth/commit/6ca47a08241b66763c25eaaedc34e2cf32b1c744))

## [0.1.19](https://github.com/mortolian/nrth/compare/v0.1.18...v0.1.19) (2026-08-21)


### Bug Fixes

* **invoicing:** recalculate FX from payment-date exchange rate ([4eca9b6](https://github.com/mortolian/nrth/commit/4eca9b651e14df8b62d8a365490960c5cb7dc8eb))

## [0.1.18](https://github.com/mortolian/nrth/compare/v0.1.17...v0.1.18) (2026-08-21)


### Bug Fixes

* **invoicing:** use header select-all for invoice bulk actions ([14a3d8a](https://github.com/mortolian/nrth/commit/14a3d8a6366e69be6d46914018e0b6fcb7e40e60))

## [0.1.17](https://github.com/mortolian/nrth/compare/v0.1.16...v0.1.17) (2026-08-21)


### Features

* **invoicing:** add bulk actions and configurable FX accounts ([feb4d26](https://github.com/mortolian/nrth/commit/feb4d262b7c4bc81d96071dfa6e33cafd65d084c))

## [0.1.16](https://github.com/mortolian/nrth/compare/v0.1.15...v0.1.16) (2026-08-21)


### Features

* **invoicing:** add clone action to all invoice menus ([cbc9cf5](https://github.com/mortolian/nrth/commit/cbc9cf50b01f2b9bf8383b1aa7f3a3e2531bb7da))


### Bug Fixes

* include required client fields in note template test ([4d56b98](https://github.com/mortolian/nrth/commit/4d56b98ade3372409cc41e19a121edb87aa6c573))

## [0.1.15](https://github.com/mortolian/nrth/compare/v0.1.14...v0.1.15) (2026-08-21)


### Features

* tighten client required fields and relocate note templates ([b8e049d](https://github.com/mortolian/nrth/commit/b8e049d577031ea884b02f772910ea8ae961341f))

## [0.1.14](https://github.com/mortolian/nrth/compare/v0.1.13...v0.1.14) (2026-08-21)


### Features

* **clients:** polish list UI and simplify phone/country fields ([67d67df](https://github.com/mortolian/nrth/commit/67d67df69d8934d536176ad2d1f2407a1066bd5a))

## [0.1.13](https://github.com/mortolian/nrth/compare/v0.1.12...v0.1.13) (2026-08-21)


### Features

* **wealth:** add asset row actions and collapsible overview sections ([433e1a2](https://github.com/mortolian/nrth/commit/433e1a25506dee6fac3ad86bfa953bf3915b73a4))

## [0.1.12](https://github.com/mortolian/nrth/compare/v0.1.11...v0.1.12) (2026-08-21)


### Features

* **wealth:** remove redundant History page ([507257b](https://github.com/mortolian/nrth/commit/507257b105b35ebc88caa9045fd954095600231e))

## [0.1.11](https://github.com/mortolian/nrth/compare/v0.1.10...v0.1.11) (2026-08-21)


### Features

* **wealth:** archive/delete flows, editable opening, and year-end value table ([c3c8ba2](https://github.com/mortolian/nrth/commit/c3c8ba2af9acbef9a9e3b1253678e265d4334ae6))

## [0.1.10](https://github.com/mortolian/nrth/compare/v0.1.9...v0.1.10) (2026-08-21)


### Bug Fixes

* **wealth:** compact chart axis labels for large balances ([b16f769](https://github.com/mortolian/nrth/commit/b16f769a6786c119a9655c28f8d547509a6c73de))

## [0.1.9](https://github.com/mortolian/nrth/compare/v0.1.8...v0.1.9) (2026-08-21)


### Features

* **wealth:** improve charts with scaled axes, ranges, and collapsible sections ([35d59f6](https://github.com/mortolian/nrth/commit/35d59f6848e743fb529254a6e99a90d6add916c3))

## [0.1.8](https://github.com/mortolian/nrth/compare/v0.1.7...v0.1.8) (2026-08-21)


### Bug Fixes

* **wealth:** scope FY movement to prior-year opening only ([6654e51](https://github.com/mortolian/nrth/commit/6654e512390456a239810585b77764a193e6514b))

## [0.1.7](https://github.com/mortolian/nrth/compare/v0.1.6...v0.1.7) (2026-08-21)


### Features

* **wealth:** compact valuation and transaction row actions ([0de27e3](https://github.com/mortolian/nrth/commit/0de27e30a997086c60282f9e941a771378cd7325))

## [0.1.6](https://github.com/mortolian/nrth/compare/v0.1.5...v0.1.6) (2026-08-21)


### Features

* add update functionality for asset valuations and transactions ([733eb8a](https://github.com/mortolian/nrth/commit/733eb8abf904518a4abc75e1925b955f67a9c126))

## [0.1.5](https://github.com/mortolian/nrth/compare/v0.1.4...v0.1.5) (2026-08-19)


### Features

* implement GitHub release check and version display in UI ([584f5fb](https://github.com/mortolian/nrth/commit/584f5fb6bbd96b2c23976d31cb16cf3727d411d6))

## [0.1.4](https://github.com/mortolian/nrth/compare/v0.1.3...v0.1.4) (2026-08-19)


### Features

* add payment validation to prevent overpayment ([c0ff31b](https://github.com/mortolian/nrth/commit/c0ff31be52818b245b17446a70cd5f467a6271f1))
* enhance media relocation command and banking reconciliation logic ([ea3982e](https://github.com/mortolian/nrth/commit/ea3982e2e1ecb93c5344429cb69abc95f5d6ec8d))
* enhance upgrade process and backup commands ([aa46467](https://github.com/mortolian/nrth/commit/aa464673ff15976436e20fb4ddefdbba2e0ec9ae))
* implement banking reconciliation features ([2307314](https://github.com/mortolian/nrth/commit/230731488bd66bfe08f78f14b516a852fa12f488))


### Bug Fixes

* close invitation theft, public media, and webhook TeamScope gaps ([0f8b939](https://github.com/mortolian/nrth/commit/0f8b9394ebc4f2648383ea136463f61a3fdc83a2))
* enhance email change logic and payment session handling ([ce2012c](https://github.com/mortolian/nrth/commit/ce2012c7b19c5c68bfcf500f23d0b59ca73c5810))


### Documentation

* add ARCHITECTURE.md for domains, actions, and team scoping ([b7c68c0](https://github.com/mortolian/nrth/commit/b7c68c057f2b4a64d1b25425cf2420105d6902f4))
* add multi-tenant hardening guide and README screenshots ([f15b229](https://github.com/mortolian/nrth/commit/f15b22992cd6b8004c6417273bdbd3e1f2b5b90c))
* update project status to beta and document remaining work ([ca08517](https://github.com/mortolian/nrth/commit/ca0851735ac248481bead7f4ef27b02ac835a8b1))
* update TEAM_ACCESS.md to include cross-business isolation details ([905d2f4](https://github.com/mortolian/nrth/commit/905d2f4497f7f43543fea54d485f20b267dbce2e))

## [0.1.3](https://github.com/mortolian/nrth/compare/v0.1.2...v0.1.3) (2026-08-12)


### Features

* add bulk delete and import history functionality for trips ([ee69136](https://github.com/mortolian/nrth/commit/ee691369f28fd65c224fc6350682cdd1050bb15b))
* add instance timezone management and settings ([bbc42bf](https://github.com/mortolian/nrth/commit/bbc42bf8ba90f40d95fbff5007cbf7b991736ce9))
* add PDF export functionality for trip logs and enhance odometer estimation ([658f9ba](https://github.com/mortolian/nrth/commit/658f9ba613e854eedd4ceabfeb329ce845f170c9))
* enhance file upload functionality in trip log import ([5c27062](https://github.com/mortolian/nrth/commit/5c27062eb37574029788f55a8414ece9d258ee41))
* enhance module management and backup features ([a481efb](https://github.com/mortolian/nrth/commit/a481efbe44030241033b15fe9e8cd51fd52e32e7))
* enhance trip log parsing with purpose inference and inline string support ([cfc8eea](https://github.com/mortolian/nrth/commit/cfc8eea2957e99b0beb52dca3c410e68370e4a32))
* enhance Wealth module with new features and improvements ([cfabdd5](https://github.com/mortolian/nrth/commit/cfabdd53e1fd29662f07b0b67f95883b16ec9c5d))
* introduce Wealth module and enhance team module management ([fb7cf37](https://github.com/mortolian/nrth/commit/fb7cf375e00a845a44df1d36c7973f3cc213bec4))

## [0.1.2](https://github.com/mortolian/nrth/compare/v0.1.1...v0.1.2) (2026-08-10)


### Features

* add AI document parsing for supplier details in SupplierController and UI ([9059f2c](https://github.com/mortolian/nrth/commit/9059f2c560c1574be0fbea052bff5be756b278e2))
* add attachment management to expense transactions ([febcd4a](https://github.com/mortolian/nrth/commit/febcd4a55d0120dab363ac8d1554df4cf86446d7))
* add bank address field to business settings and invoice details ([ace3f44](https://github.com/mortolian/nrth/commit/ace3f44b4f9d7fbf0e1341f4f61727321a9cac64))
* add company logo support in app layout and settings ([f389e6b](https://github.com/mortolian/nrth/commit/f389e6b6b05c12866167c36ef055ab4a30612fc9))
* add confirmation prompts for receipt and attachment removal in expense form ([56708fd](https://github.com/mortolian/nrth/commit/56708fddfa40e6a28df2e5131e9b09c69ca4a69c))
* add CSV export functionality for selected expenses ([557a8e6](https://github.com/mortolian/nrth/commit/557a8e669a91b5b1c20e2efdb34f5714fdf7d56b))
* add CSV export functionality for selected transactions ([c61db4d](https://github.com/mortolian/nrth/commit/c61db4dcb4f88f5ce769c2c6e96b002fa280d102))
* add current team role functionality and enhance AppLayout display ([7cc9705](https://github.com/mortolian/nrth/commit/7cc970570c0bd460821931104bc3f2406fe8aa72))
* add default invoice notes to client model and forms ([be4205c](https://github.com/mortolian/nrth/commit/be4205cfa80675b88dd492ba52e498fb131277e9))
* add description input field to invoicing forms ([3d0efee](https://github.com/mortolian/nrth/commit/3d0efeed85c89f13ff1fa68b67e31f1511070f31))
* add embedded prop to AppTable for improved styling flexibility ([3d45c15](https://github.com/mortolian/nrth/commit/3d45c158ebb110f158a93cc54ef04524d414d723))
* add guidance for handling orphan containers in repair and update scripts ([4fee83d](https://github.com/mortolian/nrth/commit/4fee83d9025b969811519bf7c8f9948e92962eca))
* add help functionality to scripts for improved usability ([8f066f9](https://github.com/mortolian/nrth/commit/8f066f9a9033971c6003ceac276befd0afeb3533))
* add HelpTip component for transaction type descriptions ([528c37c](https://github.com/mortolian/nrth/commit/528c37c73e4662fb9b712d9b77bd6fbdbcbbf792))
* add instance restore guide functionality for backup management ([8cf7a51](https://github.com/mortolian/nrth/commit/8cf7a5126f71f62a555b7a90295f9c27328c369c))
* add loading state to AppButton component and update usages across the application ([e304682](https://github.com/mortolian/nrth/commit/e304682bd93ddc3af77bd01a4f47076fae9df78b))
* add payment receipt management and preview functionality ([e5fd840](https://github.com/mortolian/nrth/commit/e5fd8408268c8b363a18353f7c709e9248a8cf30))
* add PDF preview functionality for invoices ([f2f6619](https://github.com/mortolian/nrth/commit/f2f6619008ee23b054ea14a63e8c01128b9750bc))
* add travel management features including vehicles and trip log ([2a2d87d](https://github.com/mortolian/nrth/commit/2a2d87db5c65fc2dc8e81408df3d11d77c5d89de))
* add vehicle license disk expiry reminders and related functionality ([0412e9e](https://github.com/mortolian/nrth/commit/0412e9e25910630c20913bcc99409805e0516d9c))
* allow sending and resending of paid invoices ([25c011b](https://github.com/mortolian/nrth/commit/25c011b3023114afa5c23a979607863970d8eec0))
* enhance account creation and editing with suggested codes ([ecbeac6](https://github.com/mortolian/nrth/commit/ecbeac627b0debbbe21fc5e5a531b9194be7d810))
* enhance account management with type change functionality ([9329987](https://github.com/mortolian/nrth/commit/932998791470b062a89737d2d769e47e81b4644b))
* enhance account statement and navigation with source parameter ([0d21063](https://github.com/mortolian/nrth/commit/0d210639ffce448663b9e24afe89089e2aa40d70))
* enhance AI settings management in Business settings ([a420be7](https://github.com/mortolian/nrth/commit/a420be76cfa1a98c9219a4450e6fb2ec37f580b1))
* enhance AppBadge and AppSelect components with new variants and size options ([6e8be73](https://github.com/mortolian/nrth/commit/6e8be73a157f66f7e3665f87d2322e10747999f0))
* enhance AppCard component with forwarded attributes ([3062b38](https://github.com/mortolian/nrth/commit/3062b38e97b138c0176f280210790709df503d75))
* enhance AppSelect and banking account management with new features ([b1fbe8b](https://github.com/mortolian/nrth/commit/b1fbe8b4ef5f37652400d8c31fec3d7a00bc72c1))
* enhance AppTable and Trips components with improved class handling and trip display ([3ff03c3](https://github.com/mortolian/nrth/commit/3ff03c30926931a994f529b1e85b98835b16e900))
* enhance asset management and update scripts for frontend builds ([4e2fff9](https://github.com/mortolian/nrth/commit/4e2fff9f785820c6b2f0e93f5f3907b3acf4628b))
* enhance backup and takeout job handling with error management ([21a46f0](https://github.com/mortolian/nrth/commit/21a46f00543a94fbf855577f8466369828ee659a))
* enhance backup download functionality and improve backup listing ([0afb9dc](https://github.com/mortolian/nrth/commit/0afb9dc5bc081f654f67c7d00dede0444e276ee1))
* enhance backup functionality with offsite destination management ([97c9c58](https://github.com/mortolian/nrth/commit/97c9c58b0993538af5d32102ae5d72ee96fc896f))
* enhance backup job management and UI integration ([84b070a](https://github.com/mortolian/nrth/commit/84b070ab095178b2eb8bd9c9714c3a647b27e676))
* enhance backup management with retention bands and actions ([d69ca33](https://github.com/mortolian/nrth/commit/d69ca3301407c68ca4e13695f2bc0783b3d48836))
* enhance backup management with type-based retention and scheduling ([634db3c](https://github.com/mortolian/nrth/commit/634db3c60c1614d8762a1c9574ff2519ec8ddaf8))
* enhance backup notification handling and mail settings integration ([6b66511](https://github.com/mortolian/nrth/commit/6b665111a813392e8b4e36b6063197bc1343ee32))
* enhance banking account management with is_active field and validation updates ([d63abbe](https://github.com/mortolian/nrth/commit/d63abbe336888a875a11b6c70c57165c3eaad499))
* enhance banking statement import functionality ([2b57a3e](https://github.com/mortolian/nrth/commit/2b57a3e7475be8cc459c33daa9ec2b97399f8ec3))
* enhance budgeting functionality with cadence and category management ([754bb83](https://github.com/mortolian/nrth/commit/754bb8333657f39ae8ad6ee4c90dc21f9a092429))
* enhance command palette with dynamic navigation and quick actions ([6d5483b](https://github.com/mortolian/nrth/commit/6d5483b7a8938aed7fd0f5afd6ac8f6643a40eef))
* enhance CreateTeamForm and AppLayout for improved user experience ([fc71801](https://github.com/mortolian/nrth/commit/fc71801e02d2c78dcb1903e36d545ce231ff2b79))
* enhance database safety measures and improve test environment setup ([0dd46bd](https://github.com/mortolian/nrth/commit/0dd46bdac46697277cdc27886c7d019665f71565))
* enhance Docker entrypoint for Laravel storage management ([9864967](https://github.com/mortolian/nrth/commit/98649673ee23e70c0322d8585864ffb26075d8bb))
* enhance Dropdown and AppLayout components for improved functionality and styling ([bb77b99](https://github.com/mortolian/nrth/commit/bb77b9957d6b64966e2c6ee5cb9148e51b7097e4))
* enhance expense and supplier management with team-specific chart accounts ([beafb8f](https://github.com/mortolian/nrth/commit/beafb8f2ad13bbb0debf4093088d12e3129f0be6))
* enhance expense management with VAT calculations and total amounts ([66fe2c5](https://github.com/mortolian/nrth/commit/66fe2c54cf07f83b3617f896d90a395f6170376e))
* enhance expense receipt parsing and form handling for VAT calculations ([2c90e35](https://github.com/mortolian/nrth/commit/2c90e35046b2654e4c514749d1d949573439c4eb))
* enhance expense row interaction with accessibility improvements ([98b6360](https://github.com/mortolian/nrth/commit/98b6360607fbcf5e4fd000539700fbdfe8d587aa))
* enhance form validation and error handling across multiple components ([f00c2c8](https://github.com/mortolian/nrth/commit/f00c2c87e58448942f46b304475e687984f18e41))
* enhance instance settings with mail configuration and operator management ([4a03b2a](https://github.com/mortolian/nrth/commit/4a03b2ad2e73329a5f3049a1b30ed1bf06575349))
* enhance invoice display and action handling in Show.vue ([abc0457](https://github.com/mortolian/nrth/commit/abc045784c87a67d784bd1a7f1a501902a934e86))
* enhance invoice sending functionality with reminders and improved validation ([43278bd](https://github.com/mortolian/nrth/commit/43278bd3658bfa6c7498d9e556f7f847e49ee764))
* enhance invoicing address handling with address lines support ([a2a3494](https://github.com/mortolian/nrth/commit/a2a349464c1b1f44316f4647a09adac5e0c7e006))
* enhance invoicing forms with improved discount handling and layout adjustments ([4ee7064](https://github.com/mortolian/nrth/commit/4ee70647e32fd911d4fe7e05770b884c34af32ff))
* enhance invoicing functionality with improved status handling and item unit management ([f55f3d2](https://github.com/mortolian/nrth/commit/f55f3d2f9e065a175b0f023542366c17c754ea9b))
* enhance note templates management with create and edit functionality ([fcfa17f](https://github.com/mortolian/nrth/commit/fcfa17fc019c3b79d743c99b18cfb3647e5854d2))
* enhance payment gateway settings and validation in Business settings ([b318179](https://github.com/mortolian/nrth/commit/b318179d6ceb8b253e800068d69305e1e9fe38e2))
* enhance payment receipt PDF with payment history and styling updates ([938f23a](https://github.com/mortolian/nrth/commit/938f23a1bd2c0e0c77393aba4d80d35551244c81))
* enhance receipt and document upload handling in Expenses and Suppliers forms ([8a09fec](https://github.com/mortolian/nrth/commit/8a09fecc72b62ab4fb942e6618de803985901dfd))
* enhance receipt preview functionality in expense form ([7ade5d1](https://github.com/mortolian/nrth/commit/7ade5d166de0b421272bb85284b2f4007c6301db))
* enhance recurring invoice functionality with discount and income account support ([4953797](https://github.com/mortolian/nrth/commit/4953797677fab75c78af765f587b1742b084c55f))
* enhance supplier expense management with delete functionality ([fa8d629](https://github.com/mortolian/nrth/commit/fa8d629898fc673071d6515a7b8e8efd43362375))
* enhance team invitation and onboarding process ([7b95183](https://github.com/mortolian/nrth/commit/7b95183829b180ddfe29095e8914f37e6bb3faa6))
* enhance team role management and authorization checks ([e9a0e89](https://github.com/mortolian/nrth/commit/e9a0e895727d2af7bfbc0a81ade90545a1f4f9bb))
* enhance transaction handling with display methods and supplier integration ([676b406](https://github.com/mortolian/nrth/commit/676b406089bddfedbdddf1592a1ab6c7ee244de2))
* enhance transaction type handling with labels and descriptions ([619c7dc](https://github.com/mortolian/nrth/commit/619c7dc039304e8fb8908e51290e43670fccd98c))
* enhance travel features with improved trip logging and AI integration ([3e56210](https://github.com/mortolian/nrth/commit/3e5621079775cb9dadf673de930bccdf4c3b63ce))
* enhance trip search functionality with case-insensitive matching and route parsing ([452f17f](https://github.com/mortolian/nrth/commit/452f17f9c205a99e2363a8e91edb0b03448b39f0))
* expand invoicing with items, recurring, discounts, and notes ([4e970df](https://github.com/mortolian/nrth/commit/4e970df4b10856e16533cf31f6b3947fb4959be3))
* implement attachment deletion and management in expense transactions ([1039eed](https://github.com/mortolian/nrth/commit/1039eed34612628ee0ac87871dbc2f6904c0a835))
* implement attachment removal functionality in expense management ([54ebcc5](https://github.com/mortolian/nrth/commit/54ebcc50ca4b3321f25b4985414bfd78543044a8))
* implement backup retention settings management ([7d440f1](https://github.com/mortolian/nrth/commit/7d440f13dca81a0d63bc858d3ae5e0bfbec1fed9))
* implement CSV export for account statement entries ([745354a](https://github.com/mortolian/nrth/commit/745354a1ff260ca53dd356545e137e4a46f183a0))
* implement custom error handling for Inertia responses ([4b2b3ca](https://github.com/mortolian/nrth/commit/4b2b3ca63f7cf56b9426b2fbda6cb679931f6817))
* implement runtime settings reapplication for instance configurations ([3101028](https://github.com/mortolian/nrth/commit/3101028f07095cb75a6e4a37c7d68fc5982eab76))
* implement safety guard for destructive database reset commands ([25651cd](https://github.com/mortolian/nrth/commit/25651cd04a38c5a717dba72830a18ec1368862d2))
* implement session idle timeout feature in settings ([5f8bd4a](https://github.com/mortolian/nrth/commit/5f8bd4a92e0a816e666b075d65c95e4ff149565a))
* implement session idle timeout settings for team management ([5b31ace](https://github.com/mortolian/nrth/commit/5b31acee76e8ff1c98c85e9fdc05c10261daf43e))
* implement team member leaving functionality and enhance user experience ([3aec4fd](https://github.com/mortolian/nrth/commit/3aec4fd618353eac92e3ab1e3392c26ec4b3b845))
* improve banking account management and receipt handling ([1cdab20](https://github.com/mortolian/nrth/commit/1cdab20a8c838c897476942f0ac42d1346eac42e))
* improve currency handling in invoicing forms ([4f8a25f](https://github.com/mortolian/nrth/commit/4f8a25f643814038392ba0dfdfc105b67ab25d42))
* improve invoicing features with itemized details and enhanced user interface ([8357fe7](https://github.com/mortolian/nrth/commit/8357fe78dadb3f225cca616f5187fe7dda317449))
* integrate AI features for expense management ([f7e9984](https://github.com/mortolian/nrth/commit/f7e9984ce66dbae7f2f7f7e442e19b6e84a0a559))
* integrate banking account selection in invoicing and expense management ([8b5eb7a](https://github.com/mortolian/nrth/commit/8b5eb7aa9149a93fbda8c5b968d9b08e87d6502e))
* integrate FormActions component for consistent action handling across forms ([9808e3b](https://github.com/mortolian/nrth/commit/9808e3b87945686e0e0faa9ec56358712ac975ad))
* integrate note templates and markdown support in invoicing ([47a1cf3](https://github.com/mortolian/nrth/commit/47a1cf3175ec0029cca53e2d7ec3a5685e585d42))
* introduce default VAT rate handling across invoicing components ([e930c9b](https://github.com/mortolian/nrth/commit/e930c9b9e82abf26e3950bdb70a29886752124fd))
* migrate to Tiptap for markdown editing in invoices and estimates ([53d6e43](https://github.com/mortolian/nrth/commit/53d6e43a00202247e062c9e64801ab9c79d1de0a))
* redesign TwoFactorChallenge component for improved user experience ([bb3c34a](https://github.com/mortolian/nrth/commit/bb3c34aff982daf0d94561b9326f55a8f499c59d))
* refactor expense management to use paid from account selection ([3b180ca](https://github.com/mortolian/nrth/commit/3b180ca030d765dd1c2aaaae98597ec08210cd9d))
* refactor PDF document metadata presentation in estimates and invoices ([84a5d98](https://github.com/mortolian/nrth/commit/84a5d98159c08e0d5deb842b2f71d7252f8022b8))
* rename company to business and clarify team members ([44bb943](https://github.com/mortolian/nrth/commit/44bb9434e427055f38c200a78537d9b528926d99))
* support multiple file uploads for receipt parsing ([c64a618](https://github.com/mortolian/nrth/commit/c64a618335ec54218f772cf6962d1c0a7ed8ff94))
* support multiple receipt uploads in expense management ([e6b980c](https://github.com/mortolian/nrth/commit/e6b980c77b0cb3334c9a261700c6badc9dca3876))
* update AI configuration in expense receipt parsing tests ([bebaecb](https://github.com/mortolian/nrth/commit/bebaecbd73306a0bc907dd3aa5f8b09abd19ce95))
* update AppButton component and enhance invoice activity log display ([b413a72](https://github.com/mortolian/nrth/commit/b413a725d6c8df4d45531b8e3277c58f12861f4a))
* update chart visualization in Dashboard component ([87ced62](https://github.com/mortolian/nrth/commit/87ced621e5b50648cdc08f53b4010c1c38514f32))
* update color palette and component styles for improved UI consistency ([9ef530d](https://github.com/mortolian/nrth/commit/9ef530d7a26db93c7eb6a788260dd3938aa2b3a4))
* update color palette and component styles for improved UI consistency ([80e9345](https://github.com/mortolian/nrth/commit/80e934563c4336fe55790c621b81f637a5bba725))
* update Docker Compose configuration and documentation for Vite and Horizon services ([f845a58](https://github.com/mortolian/nrth/commit/f845a580346cdca4892cebbd0e5386a106690c78))
* update environment configuration and documentation for self-hosting improvements ([1f6b017](https://github.com/mortolian/nrth/commit/1f6b0178ac60d998c38aa24960418279d2a28cda))
* update expense form with new supplier button and icon ([45f6e1f](https://github.com/mortolian/nrth/commit/45f6e1ffa435d2dc2d0c2717a8d588be1f4cbcae))
* update onboarding setup UI and component integration ([aec5e80](https://github.com/mortolian/nrth/commit/aec5e80b5a007942081e2c9fd66c46bdb058e6b4))
* update scanning terminology in Expenses form for AI consistency ([67a7dfc](https://github.com/mortolian/nrth/commit/67a7dfce886b56f8349c60fc20ae3700cd5dafea))
* update vehicle odometer management and enhance trip logging features ([44c6ad3](https://github.com/mortolian/nrth/commit/44c6ad37096937d8e08084a311df3708c083d1bb))
* update Vite service configuration and documentation for improved development workflow ([2b69995](https://github.com/mortolian/nrth/commit/2b69995d4344fe7ac2b9c7bf33f8655f0958aa8f))


### Bug Fixes

* enhance AppLayout navigation and path matching logic ([ca0ef7f](https://github.com/mortolian/nrth/commit/ca0ef7f36381f92e5fa843f7a019c15983e90dc0))
* fall back when Ziggy lacks expenses.parse-receipt ([1c53d3c](https://github.com/mortolian/nrth/commit/1c53d3c526f1f26932312a0ff0af88bf19486811))
* handle backup job failure correctly when run is deleted ([5a419d9](https://github.com/mortolian/nrth/commit/5a419d96b972759100bcb30d8b18ef1016ceccd1))
* improve AppBadge component styling for better text handling ([f63c27b](https://github.com/mortolian/nrth/commit/f63c27b1cdae65c8af036b75d5b75dfe707c5382))
* improve handling of dev-only services in repair and update scripts ([fb05429](https://github.com/mortolian/nrth/commit/fb054297a6bb7fd640edba84eaccb78c965025ee))
* improve logo handling in company settings ([3fabf95](https://github.com/mortolian/nrth/commit/3fabf957f668efffa9921fa1a954ab05f8fbe593))
* make ./scripts/update always rebuild caches and assets ([3986b7c](https://github.com/mortolian/nrth/commit/3986b7cc5fd485e87377e5d47ea11feb82069b59))
* surface receipt scan errors and add AI diagnose script ([28bc37a](https://github.com/mortolian/nrth/commit/28bc37a2788049c05ea238796df0cdd5fa3fc9ff))
* update expense form validation and layout for improved user experience ([9f5e497](https://github.com/mortolian/nrth/commit/9f5e497025ec592c6fe6f5ea85efc8e0abdf96da))
* update VAT registration and payment page settings defaults ([a0a060a](https://github.com/mortolian/nrth/commit/a0a060aead0662fbf5380de7e843c6b672f0f0df))


### Documentation

* clarify that --lan HTTP is trusted-network only ([2638fdc](https://github.com/mortolian/nrth/commit/2638fdc390818f48b996b81fdd6f7a0ac063a1d9))
* clarify that --lan HTTP is trusted-network only ([#5](https://github.com/mortolian/nrth/issues/5)) ([547183e](https://github.com/mortolian/nrth/commit/547183e41ecb2cd2bced6b14d6e788a5817b0116))
* document Release Please Actions PR permission setting ([0f587eb](https://github.com/mortolian/nrth/commit/0f587eb02de04f5a3b5014fd54beb4bdc6cb6137))
* document Release Please Actions PR permission setting ([#7](https://github.com/mortolian/nrth/issues/7)) ([3ed8430](https://github.com/mortolian/nrth/commit/3ed843059eb63be48008f3f1fa44f5ccf6297163))

## [0.1.1](https://github.com/mortolian/nrth/compare/v0.1.0...v0.1.1) (2026-08-10)


### Features

* add AI document parsing for supplier details in SupplierController and UI ([9059f2c](https://github.com/mortolian/nrth/commit/9059f2c560c1574be0fbea052bff5be756b278e2))
* add attachment management to expense transactions ([febcd4a](https://github.com/mortolian/nrth/commit/febcd4a55d0120dab363ac8d1554df4cf86446d7))
* add bank address field to business settings and invoice details ([ace3f44](https://github.com/mortolian/nrth/commit/ace3f44b4f9d7fbf0e1341f4f61727321a9cac64))
* add company logo support in app layout and settings ([f389e6b](https://github.com/mortolian/nrth/commit/f389e6b6b05c12866167c36ef055ab4a30612fc9))
* add confirmation prompts for receipt and attachment removal in expense form ([56708fd](https://github.com/mortolian/nrth/commit/56708fddfa40e6a28df2e5131e9b09c69ca4a69c))
* add CSV export functionality for selected expenses ([557a8e6](https://github.com/mortolian/nrth/commit/557a8e669a91b5b1c20e2efdb34f5714fdf7d56b))
* add CSV export functionality for selected transactions ([c61db4d](https://github.com/mortolian/nrth/commit/c61db4dcb4f88f5ce769c2c6e96b002fa280d102))
* add current team role functionality and enhance AppLayout display ([7cc9705](https://github.com/mortolian/nrth/commit/7cc970570c0bd460821931104bc3f2406fe8aa72))
* add default invoice notes to client model and forms ([be4205c](https://github.com/mortolian/nrth/commit/be4205cfa80675b88dd492ba52e498fb131277e9))
* add description input field to invoicing forms ([3d0efee](https://github.com/mortolian/nrth/commit/3d0efeed85c89f13ff1fa68b67e31f1511070f31))
* add embedded prop to AppTable for improved styling flexibility ([3d45c15](https://github.com/mortolian/nrth/commit/3d45c158ebb110f158a93cc54ef04524d414d723))
* add guidance for handling orphan containers in repair and update scripts ([4fee83d](https://github.com/mortolian/nrth/commit/4fee83d9025b969811519bf7c8f9948e92962eca))
* add help functionality to scripts for improved usability ([8f066f9](https://github.com/mortolian/nrth/commit/8f066f9a9033971c6003ceac276befd0afeb3533))
* add HelpTip component for transaction type descriptions ([528c37c](https://github.com/mortolian/nrth/commit/528c37c73e4662fb9b712d9b77bd6fbdbcbbf792))
* add instance restore guide functionality for backup management ([8cf7a51](https://github.com/mortolian/nrth/commit/8cf7a5126f71f62a555b7a90295f9c27328c369c))
* add loading state to AppButton component and update usages across the application ([e304682](https://github.com/mortolian/nrth/commit/e304682bd93ddc3af77bd01a4f47076fae9df78b))
* add payment receipt management and preview functionality ([e5fd840](https://github.com/mortolian/nrth/commit/e5fd8408268c8b363a18353f7c709e9248a8cf30))
* add PDF preview functionality for invoices ([f2f6619](https://github.com/mortolian/nrth/commit/f2f6619008ee23b054ea14a63e8c01128b9750bc))
* add travel management features including vehicles and trip log ([2a2d87d](https://github.com/mortolian/nrth/commit/2a2d87db5c65fc2dc8e81408df3d11d77c5d89de))
* add vehicle license disk expiry reminders and related functionality ([0412e9e](https://github.com/mortolian/nrth/commit/0412e9e25910630c20913bcc99409805e0516d9c))
* allow sending and resending of paid invoices ([25c011b](https://github.com/mortolian/nrth/commit/25c011b3023114afa5c23a979607863970d8eec0))
* enhance account creation and editing with suggested codes ([ecbeac6](https://github.com/mortolian/nrth/commit/ecbeac627b0debbbe21fc5e5a531b9194be7d810))
* enhance account management with type change functionality ([9329987](https://github.com/mortolian/nrth/commit/932998791470b062a89737d2d769e47e81b4644b))
* enhance account statement and navigation with source parameter ([0d21063](https://github.com/mortolian/nrth/commit/0d210639ffce448663b9e24afe89089e2aa40d70))
* enhance AI settings management in Business settings ([a420be7](https://github.com/mortolian/nrth/commit/a420be76cfa1a98c9219a4450e6fb2ec37f580b1))
* enhance AppBadge and AppSelect components with new variants and size options ([6e8be73](https://github.com/mortolian/nrth/commit/6e8be73a157f66f7e3665f87d2322e10747999f0))
* enhance AppCard component with forwarded attributes ([3062b38](https://github.com/mortolian/nrth/commit/3062b38e97b138c0176f280210790709df503d75))
* enhance AppSelect and banking account management with new features ([b1fbe8b](https://github.com/mortolian/nrth/commit/b1fbe8b4ef5f37652400d8c31fec3d7a00bc72c1))
* enhance AppTable and Trips components with improved class handling and trip display ([3ff03c3](https://github.com/mortolian/nrth/commit/3ff03c30926931a994f529b1e85b98835b16e900))
* enhance asset management and update scripts for frontend builds ([4e2fff9](https://github.com/mortolian/nrth/commit/4e2fff9f785820c6b2f0e93f5f3907b3acf4628b))
* enhance backup and takeout job handling with error management ([21a46f0](https://github.com/mortolian/nrth/commit/21a46f00543a94fbf855577f8466369828ee659a))
* enhance backup download functionality and improve backup listing ([0afb9dc](https://github.com/mortolian/nrth/commit/0afb9dc5bc081f654f67c7d00dede0444e276ee1))
* enhance backup functionality with offsite destination management ([97c9c58](https://github.com/mortolian/nrth/commit/97c9c58b0993538af5d32102ae5d72ee96fc896f))
* enhance backup job management and UI integration ([84b070a](https://github.com/mortolian/nrth/commit/84b070ab095178b2eb8bd9c9714c3a647b27e676))
* enhance backup management with retention bands and actions ([d69ca33](https://github.com/mortolian/nrth/commit/d69ca3301407c68ca4e13695f2bc0783b3d48836))
* enhance backup management with type-based retention and scheduling ([634db3c](https://github.com/mortolian/nrth/commit/634db3c60c1614d8762a1c9574ff2519ec8ddaf8))
* enhance backup notification handling and mail settings integration ([6b66511](https://github.com/mortolian/nrth/commit/6b665111a813392e8b4e36b6063197bc1343ee32))
* enhance banking account management with is_active field and validation updates ([d63abbe](https://github.com/mortolian/nrth/commit/d63abbe336888a875a11b6c70c57165c3eaad499))
* enhance banking statement import functionality ([2b57a3e](https://github.com/mortolian/nrth/commit/2b57a3e7475be8cc459c33daa9ec2b97399f8ec3))
* enhance budgeting functionality with cadence and category management ([754bb83](https://github.com/mortolian/nrth/commit/754bb8333657f39ae8ad6ee4c90dc21f9a092429))
* enhance command palette with dynamic navigation and quick actions ([6d5483b](https://github.com/mortolian/nrth/commit/6d5483b7a8938aed7fd0f5afd6ac8f6643a40eef))
* enhance CreateTeamForm and AppLayout for improved user experience ([fc71801](https://github.com/mortolian/nrth/commit/fc71801e02d2c78dcb1903e36d545ce231ff2b79))
* enhance database safety measures and improve test environment setup ([0dd46bd](https://github.com/mortolian/nrth/commit/0dd46bdac46697277cdc27886c7d019665f71565))
* enhance Docker entrypoint for Laravel storage management ([9864967](https://github.com/mortolian/nrth/commit/98649673ee23e70c0322d8585864ffb26075d8bb))
* enhance Dropdown and AppLayout components for improved functionality and styling ([bb77b99](https://github.com/mortolian/nrth/commit/bb77b9957d6b64966e2c6ee5cb9148e51b7097e4))
* enhance expense and supplier management with team-specific chart accounts ([beafb8f](https://github.com/mortolian/nrth/commit/beafb8f2ad13bbb0debf4093088d12e3129f0be6))
* enhance expense management with VAT calculations and total amounts ([66fe2c5](https://github.com/mortolian/nrth/commit/66fe2c54cf07f83b3617f896d90a395f6170376e))
* enhance expense receipt parsing and form handling for VAT calculations ([2c90e35](https://github.com/mortolian/nrth/commit/2c90e35046b2654e4c514749d1d949573439c4eb))
* enhance expense row interaction with accessibility improvements ([98b6360](https://github.com/mortolian/nrth/commit/98b6360607fbcf5e4fd000539700fbdfe8d587aa))
* enhance form validation and error handling across multiple components ([f00c2c8](https://github.com/mortolian/nrth/commit/f00c2c87e58448942f46b304475e687984f18e41))
* enhance instance settings with mail configuration and operator management ([4a03b2a](https://github.com/mortolian/nrth/commit/4a03b2ad2e73329a5f3049a1b30ed1bf06575349))
* enhance invoice display and action handling in Show.vue ([abc0457](https://github.com/mortolian/nrth/commit/abc045784c87a67d784bd1a7f1a501902a934e86))
* enhance invoice sending functionality with reminders and improved validation ([43278bd](https://github.com/mortolian/nrth/commit/43278bd3658bfa6c7498d9e556f7f847e49ee764))
* enhance invoicing address handling with address lines support ([a2a3494](https://github.com/mortolian/nrth/commit/a2a349464c1b1f44316f4647a09adac5e0c7e006))
* enhance invoicing forms with improved discount handling and layout adjustments ([4ee7064](https://github.com/mortolian/nrth/commit/4ee70647e32fd911d4fe7e05770b884c34af32ff))
* enhance invoicing functionality with improved status handling and item unit management ([f55f3d2](https://github.com/mortolian/nrth/commit/f55f3d2f9e065a175b0f023542366c17c754ea9b))
* enhance note templates management with create and edit functionality ([fcfa17f](https://github.com/mortolian/nrth/commit/fcfa17fc019c3b79d743c99b18cfb3647e5854d2))
* enhance payment gateway settings and validation in Business settings ([b318179](https://github.com/mortolian/nrth/commit/b318179d6ceb8b253e800068d69305e1e9fe38e2))
* enhance payment receipt PDF with payment history and styling updates ([938f23a](https://github.com/mortolian/nrth/commit/938f23a1bd2c0e0c77393aba4d80d35551244c81))
* enhance receipt and document upload handling in Expenses and Suppliers forms ([8a09fec](https://github.com/mortolian/nrth/commit/8a09fecc72b62ab4fb942e6618de803985901dfd))
* enhance receipt preview functionality in expense form ([7ade5d1](https://github.com/mortolian/nrth/commit/7ade5d166de0b421272bb85284b2f4007c6301db))
* enhance recurring invoice functionality with discount and income account support ([4953797](https://github.com/mortolian/nrth/commit/4953797677fab75c78af765f587b1742b084c55f))
* enhance supplier expense management with delete functionality ([fa8d629](https://github.com/mortolian/nrth/commit/fa8d629898fc673071d6515a7b8e8efd43362375))
* enhance team invitation and onboarding process ([7b95183](https://github.com/mortolian/nrth/commit/7b95183829b180ddfe29095e8914f37e6bb3faa6))
* enhance team role management and authorization checks ([e9a0e89](https://github.com/mortolian/nrth/commit/e9a0e895727d2af7bfbc0a81ade90545a1f4f9bb))
* enhance transaction handling with display methods and supplier integration ([676b406](https://github.com/mortolian/nrth/commit/676b406089bddfedbdddf1592a1ab6c7ee244de2))
* enhance transaction type handling with labels and descriptions ([619c7dc](https://github.com/mortolian/nrth/commit/619c7dc039304e8fb8908e51290e43670fccd98c))
* enhance travel features with improved trip logging and AI integration ([3e56210](https://github.com/mortolian/nrth/commit/3e5621079775cb9dadf673de930bccdf4c3b63ce))
* enhance trip search functionality with case-insensitive matching and route parsing ([452f17f](https://github.com/mortolian/nrth/commit/452f17f9c205a99e2363a8e91edb0b03448b39f0))
* expand invoicing with items, recurring, discounts, and notes ([4e970df](https://github.com/mortolian/nrth/commit/4e970df4b10856e16533cf31f6b3947fb4959be3))
* implement attachment deletion and management in expense transactions ([1039eed](https://github.com/mortolian/nrth/commit/1039eed34612628ee0ac87871dbc2f6904c0a835))
* implement attachment removal functionality in expense management ([54ebcc5](https://github.com/mortolian/nrth/commit/54ebcc50ca4b3321f25b4985414bfd78543044a8))
* implement backup retention settings management ([7d440f1](https://github.com/mortolian/nrth/commit/7d440f13dca81a0d63bc858d3ae5e0bfbec1fed9))
* implement CSV export for account statement entries ([745354a](https://github.com/mortolian/nrth/commit/745354a1ff260ca53dd356545e137e4a46f183a0))
* implement custom error handling for Inertia responses ([4b2b3ca](https://github.com/mortolian/nrth/commit/4b2b3ca63f7cf56b9426b2fbda6cb679931f6817))
* implement runtime settings reapplication for instance configurations ([3101028](https://github.com/mortolian/nrth/commit/3101028f07095cb75a6e4a37c7d68fc5982eab76))
* implement safety guard for destructive database reset commands ([25651cd](https://github.com/mortolian/nrth/commit/25651cd04a38c5a717dba72830a18ec1368862d2))
* implement session idle timeout feature in settings ([5f8bd4a](https://github.com/mortolian/nrth/commit/5f8bd4a92e0a816e666b075d65c95e4ff149565a))
* implement session idle timeout settings for team management ([5b31ace](https://github.com/mortolian/nrth/commit/5b31acee76e8ff1c98c85e9fdc05c10261daf43e))
* implement team member leaving functionality and enhance user experience ([3aec4fd](https://github.com/mortolian/nrth/commit/3aec4fd618353eac92e3ab1e3392c26ec4b3b845))
* improve banking account management and receipt handling ([1cdab20](https://github.com/mortolian/nrth/commit/1cdab20a8c838c897476942f0ac42d1346eac42e))
* improve currency handling in invoicing forms ([4f8a25f](https://github.com/mortolian/nrth/commit/4f8a25f643814038392ba0dfdfc105b67ab25d42))
* improve invoicing features with itemized details and enhanced user interface ([8357fe7](https://github.com/mortolian/nrth/commit/8357fe78dadb3f225cca616f5187fe7dda317449))
* integrate AI features for expense management ([f7e9984](https://github.com/mortolian/nrth/commit/f7e9984ce66dbae7f2f7f7e442e19b6e84a0a559))
* integrate banking account selection in invoicing and expense management ([8b5eb7a](https://github.com/mortolian/nrth/commit/8b5eb7aa9149a93fbda8c5b968d9b08e87d6502e))
* integrate FormActions component for consistent action handling across forms ([9808e3b](https://github.com/mortolian/nrth/commit/9808e3b87945686e0e0faa9ec56358712ac975ad))
* integrate note templates and markdown support in invoicing ([47a1cf3](https://github.com/mortolian/nrth/commit/47a1cf3175ec0029cca53e2d7ec3a5685e585d42))
* introduce default VAT rate handling across invoicing components ([e930c9b](https://github.com/mortolian/nrth/commit/e930c9b9e82abf26e3950bdb70a29886752124fd))
* migrate to Tiptap for markdown editing in invoices and estimates ([53d6e43](https://github.com/mortolian/nrth/commit/53d6e43a00202247e062c9e64801ab9c79d1de0a))
* redesign TwoFactorChallenge component for improved user experience ([bb3c34a](https://github.com/mortolian/nrth/commit/bb3c34aff982daf0d94561b9326f55a8f499c59d))
* refactor expense management to use paid from account selection ([3b180ca](https://github.com/mortolian/nrth/commit/3b180ca030d765dd1c2aaaae98597ec08210cd9d))
* refactor PDF document metadata presentation in estimates and invoices ([84a5d98](https://github.com/mortolian/nrth/commit/84a5d98159c08e0d5deb842b2f71d7252f8022b8))
* rename company to business and clarify team members ([44bb943](https://github.com/mortolian/nrth/commit/44bb9434e427055f38c200a78537d9b528926d99))
* support multiple file uploads for receipt parsing ([c64a618](https://github.com/mortolian/nrth/commit/c64a618335ec54218f772cf6962d1c0a7ed8ff94))
* support multiple receipt uploads in expense management ([e6b980c](https://github.com/mortolian/nrth/commit/e6b980c77b0cb3334c9a261700c6badc9dca3876))
* update AI configuration in expense receipt parsing tests ([bebaecb](https://github.com/mortolian/nrth/commit/bebaecbd73306a0bc907dd3aa5f8b09abd19ce95))
* update AppButton component and enhance invoice activity log display ([b413a72](https://github.com/mortolian/nrth/commit/b413a725d6c8df4d45531b8e3277c58f12861f4a))
* update chart visualization in Dashboard component ([87ced62](https://github.com/mortolian/nrth/commit/87ced621e5b50648cdc08f53b4010c1c38514f32))
* update color palette and component styles for improved UI consistency ([9ef530d](https://github.com/mortolian/nrth/commit/9ef530d7a26db93c7eb6a788260dd3938aa2b3a4))
* update color palette and component styles for improved UI consistency ([80e9345](https://github.com/mortolian/nrth/commit/80e934563c4336fe55790c621b81f637a5bba725))
* update Docker Compose configuration and documentation for Vite and Horizon services ([f845a58](https://github.com/mortolian/nrth/commit/f845a580346cdca4892cebbd0e5386a106690c78))
* update environment configuration and documentation for self-hosting improvements ([1f6b017](https://github.com/mortolian/nrth/commit/1f6b0178ac60d998c38aa24960418279d2a28cda))
* update expense form with new supplier button and icon ([45f6e1f](https://github.com/mortolian/nrth/commit/45f6e1ffa435d2dc2d0c2717a8d588be1f4cbcae))
* update onboarding setup UI and component integration ([aec5e80](https://github.com/mortolian/nrth/commit/aec5e80b5a007942081e2c9fd66c46bdb058e6b4))
* update scanning terminology in Expenses form for AI consistency ([67a7dfc](https://github.com/mortolian/nrth/commit/67a7dfce886b56f8349c60fc20ae3700cd5dafea))
* update vehicle odometer management and enhance trip logging features ([44c6ad3](https://github.com/mortolian/nrth/commit/44c6ad37096937d8e08084a311df3708c083d1bb))
* update Vite service configuration and documentation for improved development workflow ([2b69995](https://github.com/mortolian/nrth/commit/2b69995d4344fe7ac2b9c7bf33f8655f0958aa8f))


### Bug Fixes

* enhance AppLayout navigation and path matching logic ([ca0ef7f](https://github.com/mortolian/nrth/commit/ca0ef7f36381f92e5fa843f7a019c15983e90dc0))
* fall back when Ziggy lacks expenses.parse-receipt ([1c53d3c](https://github.com/mortolian/nrth/commit/1c53d3c526f1f26932312a0ff0af88bf19486811))
* handle backup job failure correctly when run is deleted ([5a419d9](https://github.com/mortolian/nrth/commit/5a419d96b972759100bcb30d8b18ef1016ceccd1))
* improve AppBadge component styling for better text handling ([f63c27b](https://github.com/mortolian/nrth/commit/f63c27b1cdae65c8af036b75d5b75dfe707c5382))
* improve handling of dev-only services in repair and update scripts ([fb05429](https://github.com/mortolian/nrth/commit/fb054297a6bb7fd640edba84eaccb78c965025ee))
* improve logo handling in company settings ([3fabf95](https://github.com/mortolian/nrth/commit/3fabf957f668efffa9921fa1a954ab05f8fbe593))
* make ./scripts/update always rebuild caches and assets ([3986b7c](https://github.com/mortolian/nrth/commit/3986b7cc5fd485e87377e5d47ea11feb82069b59))
* surface receipt scan errors and add AI diagnose script ([28bc37a](https://github.com/mortolian/nrth/commit/28bc37a2788049c05ea238796df0cdd5fa3fc9ff))
* update expense form validation and layout for improved user experience ([9f5e497](https://github.com/mortolian/nrth/commit/9f5e497025ec592c6fe6f5ea85efc8e0abdf96da))
* update VAT registration and payment page settings defaults ([a0a060a](https://github.com/mortolian/nrth/commit/a0a060aead0662fbf5380de7e843c6b672f0f0df))


### Documentation

* clarify that --lan HTTP is trusted-network only ([2638fdc](https://github.com/mortolian/nrth/commit/2638fdc390818f48b996b81fdd6f7a0ac063a1d9))
* clarify that --lan HTTP is trusted-network only ([#5](https://github.com/mortolian/nrth/issues/5)) ([547183e](https://github.com/mortolian/nrth/commit/547183e41ecb2cd2bced6b14d6e788a5817b0116))
* document Release Please Actions PR permission setting ([0f587eb](https://github.com/mortolian/nrth/commit/0f587eb02de04f5a3b5014fd54beb4bdc6cb6137))
* document Release Please Actions PR permission setting ([#7](https://github.com/mortolian/nrth/issues/7)) ([3ed8430](https://github.com/mortolian/nrth/commit/3ed843059eb63be48008f3f1fa44f5ccf6297163))

## [0.1.0] - 2026-06-28

Initial public release. nrth is open-source accounting and finance software for contractors and small businesses, with a South Africa focus (VAT, invoicing, ledger, bank imports). **Not production-ready** — data models and features are still changing.

### Invoicing & estimates

- Clients, contacts, and company settings (logo, issuer details, invoice numbering).
- Invoices with line items, drag-and-drop ordering, multi-currency support (ISO 4217), and VAT-aware totals.
- Estimates (formerly quotes) with PDF generation, send/mark-sent, and conversion to invoices.
- Invoice PDF export (single and bulk ZIP), email sending, payment recording, void/unvoid, and delete (when no payments).
- Online payment sessions with Stripe and PayFast webhooks.
- Dashboard KPIs, overdue tracking, and invoice status filters.

### Expenses & suppliers

- Expense entry with categories (chart of accounts), VAT treatment, receipt uploads, and supplier linking.
- Supplier management (CRUD, expense history).
- Travel and home-office expense helpers (km rate, office percentage).

### Accounting

- Chart of accounts with parent/child structure and system account protection.
- Journal entries, general ledger, account statements, and transaction posting/voiding.
- Team-scoped ledger using `brick/money` (amounts stored in cents).

### Banking

- Bank accounts and transaction list.
- Statement import pipeline for CSV and OFX with column mapping, preview, duplicate detection, and confirm step.

### Tax

- VAT rates and company VAT registration settings.
- VAT returns and tax periods with Excel export (PhpSpreadsheet).
- Provisional tax service scaffold.

### Budgeting

- Budgets by category with monthly variance, expandable rows, and soft delete/restore.

### Teams & onboarding

- Laravel Jetstream with Inertia, Vue 3, and multi-user teams.
- Setup wizard for company profile, VAT, chart of accounts, and invoice defaults.

### Self-hosting

- Docker Compose stack: Octane (Swoole), Horizon worker, scheduler, PostgreSQL, Redis, MinIO, optional Caddy TLS proxy.
- One-command install script (`scripts/install.sh`) for Ubuntu 22.04/24.04 with production, dev, LAN, repair, and non-interactive modes.
- `app:install` and `app:update` Artisan commands; `./scripts/reset.sh` for full reset.
- HTTPS enforcement in production; pragmatic HTTP/LAN access for local dev via `APP_ALLOW_HTTP`.
- Data-risk acknowledgment for non-interactive installs and resets.

### Open source & community

- MIT license, contributing guide, code of conduct, and security policy.
- GitHub issue/PR templates, CI test workflow (PHP 8.3–8.5), and documentation hub (`docs/INSTALL.md`, `docs/SELF_HOST.md`, `docs/DEVELOPMENT.md`).

### Known limitations

- No semver stability guarantee — expect breaking migrations and API changes on `master`.
- Not audited accounting or tax advice — evaluate carefully before relying on outputs.
- Some domains (e.g. contracting, provisional tax) are early or incomplete.
- Self-hosters must harden their own deployments (HTTPS, secrets, backups) — see [SECURITY.md](SECURITY.md) and [docs/SELF_HOST.md](docs/SELF_HOST.md).

[0.1.0]: https://github.com/mortolian/nrth/releases/tag/v0.1.0
