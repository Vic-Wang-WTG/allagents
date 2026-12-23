# Changelog

## [2.0.0](https://github.com/Vic-Wang-WTG/allagents/compare/v1.30.1...v2.0.0) (2026-12-23)


### ⚠ BREAKING CHANGES

* **sync:** skill selection is now configured inline on each plugin entry instead of top-level disabledSkills/enabledSkills arrays.
* skill selection is now configured inline on each plugin entry instead of top-level disabledSkills/enabledSkills arrays.

### Added

* add --force flag to marketplace and plugin add commands ([#227](https://github.com/Vic-Wang-WTG/allagents/issues/227)) ([bb253cb](https://github.com/Vic-Wang-WTG/allagents/commit/bb253cb2ee37f452f93963fc43996685d3afb6ea))
* add scoped MCP destinations and composable CLI help ([#490](https://github.com/Vic-Wang-WTG/allagents/issues/490)) ([097beee](https://github.com/Vic-Wang-WTG/allagents/commit/097beee843f7dce46fdce102f6d168ea1fc7588d))
* auto-create .allagents/.gitignore to exclude sync-state.json ([#336](https://github.com/Vic-Wang-WTG/allagents/issues/336)) ([99ed76d](https://github.com/Vic-Wang-WTG/allagents/commit/99ed76d0c200d49981623a6c273a227721bf84fe))
* auto-wrap flat SKILL.md repos as skills ([#232](https://github.com/Vic-Wang-WTG/allagents/issues/232)) ([#234](https://github.com/Vic-Wang-WTG/allagents/issues/234)) ([8a4fecc](https://github.com/Vic-Wang-WTG/allagents/commit/8a4feccd3dc47256b5d67e25f4439b142672449e))
* **ci:** add OIDC trusted publishing and release workflows ([#359](https://github.com/Vic-Wang-WTG/allagents/issues/359)) ([1880818](https://github.com/Vic-Wang-WTG/allagents/commit/1880818e08a229399b9f7a26c1622877c5de5f69))
* **cli:** add 'update' alias for 'workspace sync' command ([#285](https://github.com/Vic-Wang-WTG/allagents/issues/285)) ([7752a8e](https://github.com/Vic-Wang-WTG/allagents/commit/7752a8effe47509a3b973be1bae348662d4e22b1))
* **cli:** add interactive install targeting ([#498](https://github.com/Vic-Wang-WTG/allagents/issues/498)) ([95e249f](https://github.com/Vic-Wang-WTG/allagents/commit/95e249fe630f9bf57437d747026b8da3b6d4e7f6))
* **cli:** add mcp subcommand for managing MCP servers ([#361](https://github.com/Vic-Wang-WTG/allagents/issues/361)) ([0b25391](https://github.com/Vic-Wang-WTG/allagents/commit/0b25391824a2e97b6fcb4183f73afa35777125ac))
* **clients:** add Pi and OMP support ([#474](https://github.com/Vic-Wang-WTG/allagents/issues/474)) ([effe2cc](https://github.com/Vic-Wang-WTG/allagents/commit/effe2cc449233d4ac302949df32f3b887db43aae))
* **cli:** improve plugin install UX to match claude CLI style ([#273](https://github.com/Vic-Wang-WTG/allagents/issues/273)) ([ef84a5b](https://github.com/Vic-Wang-WTG/allagents/commit/ef84a5bcbaf9dbdb733ea075033838519c7a2723))
* **cli:** inspect untracked resources and reinstall selected skills ([#644](https://github.com/Vic-Wang-WTG/allagents/issues/644)) ([acc1bfd](https://github.com/Vic-Wang-WTG/allagents/commit/acc1bfdef45624b246b017dcbb475ea8278df616))
* **cli:** interactively choose client if no workspace.yaml yet ([#203](https://github.com/Vic-Wang-WTG/allagents/issues/203)) ([b93f3d3](https://github.com/Vic-Wang-WTG/allagents/commit/b93f3d34b00212b1cdbd4a7213a92d1b6949d8cb))
* **cli:** preview upstream skill changes and report unchanged skills ([#663](https://github.com/Vic-Wang-WTG/allagents/issues/663)) ([9eb9308](https://github.com/Vic-Wang-WTG/allagents/commit/9eb9308967a2a30e5b107f599c43a3c127f46093))
* **cli:** promote init to top-level command ([#398](https://github.com/Vic-Wang-WTG/allagents/issues/398)) ([0b32ca4](https://github.com/Vic-Wang-WTG/allagents/commit/0b32ca4e753f1451cd903b5071aad8b9585212f5))
* **cli:** promote workspace sync to top-level sync command ([#331](https://github.com/Vic-Wang-WTG/allagents/issues/331)) ([967bcba](https://github.com/Vic-Wang-WTG/allagents/commit/967bcbab58de244604569c1c9b0edf9adcafca59))
* **cli:** remove duplicate client grouping and show plugin scope ([#275](https://github.com/Vic-Wang-WTG/allagents/issues/275)) ([a599033](https://github.com/Vic-Wang-WTG/allagents/commit/a599033b8b9defaaae5eb37a76d5dd7fd79a0821))
* **cli:** rename `skills` group to canonical singular `skill` (plural alias kept) ([#380](https://github.com/Vic-Wang-WTG/allagents/issues/380)) ([4f5b597](https://github.com/Vic-Wang-WTG/allagents/commit/4f5b597cc5af58f196a44909ca6e24d7481cc5dd)), refs [#373](https://github.com/Vic-Wang-WTG/allagents/issues/373)
* **cli:** rename declared and installed profiles safely ([#640](https://github.com/Vic-Wang-WTG/allagents/issues/640)) ([c62fc05](https://github.com/Vic-Wang-WTG/allagents/commit/c62fc0536306470d9f3b894cef66b6ae3d4c3d50))
* **cli:** ship optional scheduled-update guidance ([#617](https://github.com/Vic-Wang-WTG/allagents/issues/617)) ([d61b3ca](https://github.com/Vic-Wang-WTG/allagents/commit/d61b3ca88962ae5d6b206e577f6f42af70b9e0eb))
* **cli:** show artifact type counts instead of file counts after sync ([#211](https://github.com/Vic-Wang-WTG/allagents/issues/211)) ([6dcf30f](https://github.com/Vic-Wang-WTG/allagents/commit/6dcf30f2fecac11d698eca310c9b566b95d11cfa))
* **cli:** show read-only skill lock hints in resource inventory ([#661](https://github.com/Vic-Wang-WTG/allagents/issues/661)) ([85911c2](https://github.com/Vic-Wang-WTG/allagents/commit/85911c2d2b90267db4100592e2f950f6fa03e56a))
* **cli:** stream plugin and skill update progress ([#504](https://github.com/Vic-Wang-WTG/allagents/issues/504)) ([0751948](https://github.com/Vic-Wang-WTG/allagents/commit/0751948b43583df99357a9b4182e3394e7f2b2b0))
* **cli:** support install mode in workspace init --client flag ([#194](https://github.com/Vic-Wang-WTG/allagents/issues/194)) ([2709f0d](https://github.com/Vic-Wang-WTG/allagents/commit/2709f0dc00c7bdd40cf162dfa099980c7066cb6e))
* **cli:** support installing specific skills ([#200](https://github.com/Vic-Wang-WTG/allagents/issues/200)) ([b0b064a](https://github.com/Vic-Wang-WTG/allagents/commit/b0b064a8de7ba13142ce761a53812ee58da2b436))
* **cli:** update skills safely ([#450](https://github.com/Vic-Wang-WTG/allagents/issues/450)) ([33c6895](https://github.com/Vic-Wang-WTG/allagents/commit/33c68953aea4ffa779067a19ff2ff0422e73e10d))
* **codex-mcp:** add MCP server sync for codex CLI ([#201](https://github.com/Vic-Wang-WTG/allagents/issues/201)) ([537dc30](https://github.com/Vic-Wang-WTG/allagents/commit/537dc30699b5e9fbd7eaccc4e5076075346ecb86))
* **codex:** sync project plugin hooks ([#429](https://github.com/Vic-Wang-WTG/allagents/issues/429)) ([ac2aaf4](https://github.com/Vic-Wang-WTG/allagents/commit/ac2aaf4d81960625c99c0aef783d84e94c889dbc))
* **config:** rename plugin pin to ref ([#457](https://github.com/Vic-Wang-WTG/allagents/issues/457)) ([eacb016](https://github.com/Vic-Wang-WTG/allagents/commit/eacb0169f87db89f7d06da9938a9f9f0226c912e))
* **copilot:** support all github prompt artifacts ([#199](https://github.com/Vic-Wang-WTG/allagents/issues/199)) ([7dba8ec](https://github.com/Vic-Wang-WTG/allagents/commit/7dba8ec1e1a65b1f6a009729f712a9410f3a9c4f))
* **docs:** add custom 404 page with navigation links ([#352](https://github.com/Vic-Wang-WTG/allagents/issues/352)) ([682fd10](https://github.com/Vic-Wang-WTG/allagents/commit/682fd10be41baff32506b56b563529a3cf694cfb))
* **engineering:** add interactive PR review skill ([#461](https://github.com/Vic-Wang-WTG/allagents/issues/461)) ([c7895e3](https://github.com/Vic-Wang-WTG/allagents/commit/c7895e3d13ea4a32ea5e8a2eebb9c51e22a30cca))
* **format-sync:** display vscode as copilot in CLI output ([#213](https://github.com/Vic-Wang-WTG/allagents/issues/213)) ([97204b2](https://github.com/Vic-Wang-WTG/allagents/commit/97204b2292b2d829a9baca0e8b8de623d70dea58))
* inline plugin skills config, workspace schema v2 ([#233](https://github.com/Vic-Wang-WTG/allagents/issues/233)) ([#236](https://github.com/Vic-Wang-WTG/allagents/issues/236)) ([787b18f](https://github.com/Vic-Wang-WTG/allagents/commit/787b18f8519ce7d9925e2b921f5b2def3e5ae93f))
* **json:** per-command field allowlist + --jq filter ([#384](https://github.com/Vic-Wang-WTG/allagents/issues/384)) ([cf827ba](https://github.com/Vic-Wang-WTG/allagents/commit/cf827ba9ae7b62824588ce33aa8f8bfd9a147955)), refs [#376](https://github.com/Vic-Wang-WTG/allagents/issues/376)
* **marketplace:** improve list output with arrows, git source type, and version info ([#212](https://github.com/Vic-Wang-WTG/allagents/issues/212)) ([03f92d3](https://github.com/Vic-Wang-WTG/allagents/commit/03f92d3ea66eee9204ace22d8a885ef99301f442))
* **marketplace:** support project-level marketplaces with override warning ([#224](https://github.com/Vic-Wang-WTG/allagents/issues/224)) ([9060586](https://github.com/Vic-Wang-WTG/allagents/commit/90605866e0cc43fff219e24dd5826a9a8f7a6cbb))
* **mcp:** add runtime tool discovery and calls ([#499](https://github.com/Vic-Wang-WTG/allagents/issues/499)) ([864c6d5](https://github.com/Vic-Wang-WTG/allagents/commit/864c6d54280df043fd5cf54ca953193cfadc9a7f))
* **mcp:** expand managed remote server compatibility ([#609](https://github.com/Vic-Wang-WTG/allagents/issues/609)) ([9823539](https://github.com/Vic-Wang-WTG/allagents/commit/982353986e659585b831e185a5907d6d50eec368))
* **mcp:** list user and project declarations by default ([#620](https://github.com/Vic-Wang-WTG/allagents/issues/620)) ([c307e90](https://github.com/Vic-Wang-WTG/allagents/commit/c307e90ebb8e893d0e6ab291d83b39e467b49008))
* **mcp:** select plugin servers for file installs ([#533](https://github.com/Vic-Wang-WTG/allagents/issues/533)) ([e7b27b2](https://github.com/Vic-Wang-WTG/allagents/commit/e7b27b2397d69822896d78b1f1e8639046c931b8))
* **mcp:** support compatible OAuth client names ([#607](https://github.com/Vic-Wang-WTG/allagents/issues/607)) ([a4cc40b](https://github.com/Vic-Wang-WTG/allagents/commit/a4cc40b267754c860c02d6f5fd1ec171497a5488))
* **plugin:** add finance financial-modeling skill ([#550](https://github.com/Vic-Wang-WTG/allagents/issues/550)) ([0326dc1](https://github.com/Vic-Wang-WTG/allagents/commit/0326dc1122927e81b749701fed2671474badce9c))
* **plugin:** add plugin.json manifest for deepwiki ([#423](https://github.com/Vic-Wang-WTG/allagents/issues/423)) ([af0130c](https://github.com/Vic-Wang-WTG/allagents/commit/af0130c34277b428437113d6026c6e245a759bd4))
* **plugin:** add worktree skill ([#458](https://github.com/Vic-Wang-WTG/allagents/issues/458)) ([67d929b](https://github.com/Vic-Wang-WTG/allagents/commit/67d929b0e381ca4b7ec16bda6b1e0854f34161c5))
* **plugin:** align legacy marketplace component discovery with Copilot ([#604](https://github.com/Vic-Wang-WTG/allagents/issues/604)) ([fb9b016](https://github.com/Vic-Wang-WTG/allagents/commit/fb9b016de36117d061bf41e6c816e3f60115de72))
* **plugin:** implement read-only local plugin validation ([#599](https://github.com/Vic-Wang-WTG/allagents/issues/599)) ([80fec49](https://github.com/Vic-Wang-WTG/allagents/commit/80fec492353285f09101ca5fcf61420220f006aa))
* **plugin:** install portable Agent Plugins skills and tools ([#626](https://github.com/Vic-Wang-WTG/allagents/issues/626)) ([4329c44](https://github.com/Vic-Wang-WTG/allagents/commit/4329c44cb1427e0d82dafff36a1a9909d2121e7a))
* **plugin:** prompt for client selection on user-scope install ([#300](https://github.com/Vic-Wang-WTG/allagents/issues/300)) ([adf91a7](https://github.com/Vic-Wang-WTG/allagents/commit/adf91a7399d242442e0ad00af90cf4a73a1a3fac))
* **plugins:** show installed contents and check for updates ([#665](https://github.com/Vic-Wang-WTG/allagents/issues/665)) ([de33220](https://github.com/Vic-Wang-WTG/allagents/commit/de332201c235fbe70eaa237835f4a5451ab39d2a))
* **plugin:** support arbitrary Git remotes for file sources ([#558](https://github.com/Vic-Wang-WTG/allagents/issues/558)) ([7d3b784](https://github.com/Vic-Wang-WTG/allagents/commit/7d3b7846082eb09ff81beb3ac41ae0345ce6a467))
* **plugin:** support file exclusion patterns in workspace.yaml ([#179](https://github.com/Vic-Wang-WTG/allagents/issues/179)) ([4c11f4d](https://github.com/Vic-Wang-WTG/allagents/commit/4c11f4da95da505abfb11e26c6da87029f5f8b53))
* **plugins:** version pinning for skills and plugins ([@ref](https://github.com/ref) + --pin) ([#381](https://github.com/Vic-Wang-WTG/allagents/issues/381)) ([d823294](https://github.com/Vic-Wang-WTG/allagents/commit/d823294038d1381e5d5ac72f02734f1720c1fcd8)), refs [#372](https://github.com/Vic-Wang-WTG/allagents/issues/372)
* **profile:** add OpenCode profile adapter ([#477](https://github.com/Vic-Wang-WTG/allagents/issues/477)) ([9bf820a](https://github.com/Vic-Wang-WTG/allagents/commit/9bf820ae91dca941ec995ee4934335e0e3dbfb8b))
* **profile:** add read-only profile inventory ([#484](https://github.com/Vic-Wang-WTG/allagents/issues/484)) ([7c3cdd1](https://github.com/Vic-Wang-WTG/allagents/commit/7c3cdd10cd1253e7825a4c5ec482ea89b7f51c50))
* **profile:** materialize global Pi and OMP profiles ([#475](https://github.com/Vic-Wang-WTG/allagents/issues/475)) ([3a2b80b](https://github.com/Vic-Wang-WTG/allagents/commit/3a2b80b5f9402eba6b91186abe5893a8d60f103c))
* **repos:** add managed repository clone/pull support ([#356](https://github.com/Vic-Wang-WTG/allagents/issues/356)) ([d17a5b8](https://github.com/Vic-Wang-WTG/allagents/commit/d17a5b8a8aaab020229cc003e6b7271e5de38da9))
* **review:** make interactive PR design reproducible ([#464](https://github.com/Vic-Wang-WTG/allagents/issues/464)) ([8cf4c78](https://github.com/Vic-Wang-WTG/allagents/commit/8cf4c78752f0266c7ccacaaf3823fb356b19071f))
* show deleted artifacts in workspace sync output ([#235](https://github.com/Vic-Wang-WTG/allagents/issues/235)) ([86848c6](https://github.com/Vic-Wang-WTG/allagents/commit/86848c620ce0137ba04a411d594210ca4c1c8fda)), refs [#229](https://github.com/Vic-Wang-WTG/allagents/issues/229)
* show skills and other artifacts deleted by workspace sync ([27a3889](https://github.com/Vic-Wang-WTG/allagents/commit/27a3889bb91e10852ca7bc7556bcfc7950fc40f2)), refs [#229](https://github.com/Vic-Wang-WTG/allagents/issues/229)
* **skill-search:** gh parity — stars, interactive install, sort, limit fix ([#400](https://github.com/Vic-Wang-WTG/allagents/issues/400)) ([7d11c3a](https://github.com/Vic-Wang-WTG/allagents/commit/7d11c3a48c46821f6380e321d45440874e0c425b))
* **skill-search:** multi-query merge matching upstream gh skill ([#393](https://github.com/Vic-Wang-WTG/allagents/issues/393)) ([8ab5987](https://github.com/Vic-Wang-WTG/allagents/commit/8ab59870d96155c4b69f8b4883b4cd306d7ad57b))
* **skill-search:** namespace-aware parsing, ranking, and dedup ([#391](https://github.com/Vic-Wang-WTG/allagents/issues/391)) ([5d51ccb](https://github.com/Vic-Wang-WTG/allagents/commit/5d51ccb1ebed69b74f3cc75f991f03258062031e)), refs [#390](https://github.com/Vic-Wang-WTG/allagents/issues/390)
* **skill:** `allagents skills search` via GitHub Code Search ([#386](https://github.com/Vic-Wang-WTG/allagents/issues/386)) ([9834e70](https://github.com/Vic-Wang-WTG/allagents/commit/9834e704e7bad1f176132fa415eb6ee1fa4d475c)), refs [#378](https://github.com/Vic-Wang-WTG/allagents/issues/378)
* **skill:** `allagents skills update` per-skill refresh command ([#383](https://github.com/Vic-Wang-WTG/allagents/issues/383)) ([08afda2](https://github.com/Vic-Wang-WTG/allagents/commit/08afda21c872626f8f7c42f490255a7af51f24b7)), refs [#375](https://github.com/Vic-Wang-WTG/allagents/issues/375)
* **skill:** grouped picker for marketplace sources in skill add source-auto ([#420](https://github.com/Vic-Wang-WTG/allagents/issues/420)) ([9e362e4](https://github.com/Vic-Wang-WTG/allagents/commit/9e362e4ce45ff75f169242b387f3b2c0dd68355b))
* **skills:** add --list and --all flags to skills add ([#370](https://github.com/Vic-Wang-WTG/allagents/issues/370)) ([b548722](https://github.com/Vic-Wang-WTG/allagents/commit/b548722abe5c5bb4f7a1e0a8387c3c017b938c41))
* **skills:** support root-level SKILL.md single-skill repos ([#249](https://github.com/Vic-Wang-WTG/allagents/issues/249)) ([f757de2](https://github.com/Vic-Wang-WTG/allagents/commit/f757de2e9fc323cbe63cff6432106f2614d189f4)), refs [#243](https://github.com/Vic-Wang-WTG/allagents/issues/243)
* **skill:** support source-positional + nested skill discovery ([#413](https://github.com/Vic-Wang-WTG/allagents/issues/413)) ([ca084df](https://github.com/Vic-Wang-WTG/allagents/commit/ca084dff1b3e17320409f58c65a17e2f22cfd9a0))
* **skill:** treat bare owner/repo as skill-first install ([#419](https://github.com/Vic-Wang-WTG/allagents/issues/419)) ([40c34cd](https://github.com/Vic-Wang-WTG/allagents/commit/40c34cd2ce8bb158b1e4db13b7f48d077b159d38))
* **status:** distinguish skills vs plugins, hoist `status` to root ([#415](https://github.com/Vic-Wang-WTG/allagents/issues/415)) ([fb83922](https://github.com/Vic-Wang-WTG/allagents/commit/fb83922e425ed06c9c6673878c9129df21c5316c))
* support installing skills individually ([#228](https://github.com/Vic-Wang-WTG/allagents/issues/228)) ([#231](https://github.com/Vic-Wang-WTG/allagents/issues/231)) ([a36d9d9](https://github.com/Vic-Wang-WTG/allagents/commit/a36d9d95e57756543f2e5164d24db206a6a5eced))
* **sync-state:** record per-skill content hashes for drift detection ([#382](https://github.com/Vic-Wang-WTG/allagents/issues/382)) ([8411e42](https://github.com/Vic-Wang-WTG/allagents/commit/8411e4204eb2933b0bacf406eeb4501c734d49ea)), refs [#374](https://github.com/Vic-Wang-WTG/allagents/issues/374)
* **sync:** add MCP server sync support for Copilot CLI ([#287](https://github.com/Vic-Wang-WTG/allagents/issues/287)) ([18d3393](https://github.com/Vic-Wang-WTG/allagents/commit/18d3393d9e8f82bd10133ca105e9336c9dbdfbd1))
* **sync:** add timing instrumentation and deduplicate fetchPlugin across scopes ([#323](https://github.com/Vic-Wang-WTG/allagents/issues/323)) ([ddbb16e](https://github.com/Vic-Wang-WTG/allagents/commit/ddbb16ec2c42c15e20762081b8d8abb32273a546))
* **sync:** curate skills client destinations ([#501](https://github.com/Vic-Wang-WTG/allagents/issues/501)) ([ab3ece5](https://github.com/Vic-Wang-WTG/allagents/commit/ab3ece5225fda0568813dec3c1235416777edab1))
* **sync:** embed workspace repo skills index in AGENTS.md rules ([#337](https://github.com/Vic-Wang-WTG/allagents/issues/337)) ([7889a81](https://github.com/Vic-Wang-WTG/allagents/commit/7889a818ec19b3846531b627f0ec31d17ac20166))
* **sync:** show client name in MCP results and warn for unsupported clients ([#284](https://github.com/Vic-Wang-WTG/allagents/issues/284)) ([5072c1e](https://github.com/Vic-Wang-WTG/allagents/commit/5072c1e6193b40bb63be1061b089ea821d5860f4))
* **sync:** sync MCP servers to project-scoped .vscode/mcp.json ([#272](https://github.com/Vic-Wang-WTG/allagents/issues/272)) ([4bf34bd](https://github.com/Vic-Wang-WTG/allagents/commit/4bf34bd98c0f7919a1a2909b79380e202d3fcd14)), refs [#271](https://github.com/Vic-Wang-WTG/allagents/issues/271)
* **tui:** add 'Search online' to Skills menu ([#395](https://github.com/Vic-Wang-WTG/allagents/issues/395)) ([137c13f](https://github.com/Vic-Wang-WTG/allagents/commit/137c13fe333cf2b8d958c4cfd990dc3e334f8909))
* **tui:** add search to client multiselect ([#294](https://github.com/Vic-Wang-WTG/allagents/issues/294)) ([341498d](https://github.com/Vic-Wang-WTG/allagents/commit/341498dd3d2a38290abd7f929c966dfacada0421))
* **tui:** add search to skills browse and plugin install lists ([#296](https://github.com/Vic-Wang-WTG/allagents/issues/296)) ([4c77400](https://github.com/Vic-Wang-WTG/allagents/commit/4c774001ff42e5e90cab86d2786e3449a01a3ee1))
* **tui:** per-plugin auto-enable new skills toggle ([#253](https://github.com/Vic-Wang-WTG/allagents/issues/253)) ([c45a13f](https://github.com/Vic-Wang-WTG/allagents/commit/c45a13f12016e10bd7222042b2e69a02e100d2d6))
* **tui:** pre-select universal, copilot, vscode in client prompt ([56c5f8a](https://github.com/Vic-Wang-WTG/allagents/commit/56c5f8a9f4022ba2eff69f1adfd14004a461dbbe))
* **tui:** reduce visual noise and simplify navigation ([#289](https://github.com/Vic-Wang-WTG/allagents/issues/289)) ([a6904ec](https://github.com/Vic-Wang-WTG/allagents/commit/a6904ec97764ae7737d6cbb70d2df2190c52ef05))
* **tui:** show marketplace skills before installing, add browse option ([#250](https://github.com/Vic-Wang-WTG/allagents/issues/250)) ([d99269f](https://github.com/Vic-Wang-WTG/allagents/commit/d99269fb687f748c1ab6fda27e7a7d5ba2f869b4)), refs [#245](https://github.com/Vic-Wang-WTG/allagents/issues/245)
* **tui:** show verbose sync output matching headless commands ([#320](https://github.com/Vic-Wang-WTG/allagents/issues/320)) ([6308ea9](https://github.com/Vic-Wang-WTG/allagents/commit/6308ea99a15ba2a6f63ca03c135cc9cac4747016)), refs [#307](https://github.com/Vic-Wang-WTG/allagents/issues/307)
* **tui:** use hint field for plugin and skill metadata ([#295](https://github.com/Vic-Wang-WTG/allagents/issues/295)) ([3366592](https://github.com/Vic-Wang-WTG/allagents/commit/336659228a9abdf4958dede7e875aea737a35150))
* vscode client dynamically resolves artifact placement ([#185](https://github.com/Vic-Wang-WTG/allagents/issues/185)) ([874a65c](https://github.com/Vic-Wang-WTG/allagents/commit/874a65cb3de5bf5000ba58e51ef9f8cd987d4ca0))
* **vscode:** sync .code-workspace folder changes back to workspace.yaml ([#189](https://github.com/Vic-Wang-WTG/allagents/issues/189)) ([6029ece](https://github.com/Vic-Wang-WTG/allagents/commit/6029ece747f242ec4f732cc4a0fb3939b3b24ad2))
* **workspace:** accept .allagents folder URL in workspace init --from ([#221](https://github.com/Vic-Wang-WTG/allagents/issues/221)) ([acc3817](https://github.com/Vic-Wang-WTG/allagents/commit/acc3817a3e49beb238007ea9b314ea65815aac5e))
* **workspace:** add --force flag to workspace init ([#218](https://github.com/Vic-Wang-WTG/allagents/issues/218)) ([355c192](https://github.com/Vic-Wang-WTG/allagents/commit/355c192cb0217c8a4d9f60547fb5f58f41446ca6))
* **workspace:** add an opt-in pi engineering template ([9403b02](https://github.com/Vic-Wang-WTG/allagents/commit/9403b02f04048318cdc6417def3ec5092c8cac10))
* **workspace:** add explicit setup commands ([#467](https://github.com/Vic-Wang-WTG/allagents/issues/467)) ([5fa68c7](https://github.com/Vic-Wang-WTG/allagents/commit/5fa68c7b028156b742b378b5d715a30cde018d79))
* **workspace:** discover nested workspace templates ([#536](https://github.com/Vic-Wang-WTG/allagents/issues/536)) ([c1acd58](https://github.com/Vic-Wang-WTG/allagents/commit/c1acd584670fab0dff735b9ac8e71a9b981bf306))
* **workspace:** support name field in workspace.yaml repositories ([#318](https://github.com/Vic-Wang-WTG/allagents/issues/318)) ([47a7fbe](https://github.com/Vic-Wang-WTG/allagents/commit/47a7fbeed04c58f47db1c2be6939ae51cdcc810e))
* **workspace:** support per-plugin client install modes ([#566](https://github.com/Vic-Wang-WTG/allagents/issues/566)) ([862a5e1](https://github.com/Vic-Wang-WTG/allagents/commit/862a5e14b093781aa114f7711796c54b3e5f1dcd))
* **workspace:** support project-only declaration reconciliation ([#559](https://github.com/Vic-Wang-WTG/allagents/issues/559)) ([481ddef](https://github.com/Vic-Wang-WTG/allagents/commit/481ddef8e67ab414605ef1a159ce0bc1d1816862))


### Fixed

* add missing @types/micromatch dev dependency ([6523dd8](https://github.com/Vic-Wang-WTG/allagents/commit/6523dd8740af092a8cbef2bcd9bd5a1baa7a4a91))
* **ci:** rename publish script to publish:latest to avoid npm lifecycle collision ([193878a](https://github.com/Vic-Wang-WTG/allagents/commit/193878a4cbbac3c322a81f73719952c636f3dcb2))
* **claude:** scope project-scope plugin inventory to the selected project ([#531](https://github.com/Vic-Wang-WTG/allagents/issues/531)) ([1d63045](https://github.com/Vic-Wang-WTG/allagents/commit/1d630455846bae5ee0fd800703623f9aa72de2e8))
* **cli:** accept Claude synced plugin inventory scope ([#527](https://github.com/Vic-Wang-WTG/allagents/issues/527)) ([13ff391](https://github.com/Vic-Wang-WTG/allagents/commit/13ff39123ff307f27bfcc0daa8b207303588ff31))
* **cli:** align skill search UX with gh ([#401](https://github.com/Vic-Wang-WTG/allagents/issues/401)) ([cb9f2b3](https://github.com/Vic-Wang-WTG/allagents/commit/cb9f2b316fee7b7aa39735a22e4c400ec5686efe))
* **cli:** check plugin sources before applying updates ([#516](https://github.com/Vic-Wang-WTG/allagents/issues/516)) ([b1bcc45](https://github.com/Vic-Wang-WTG/allagents/commit/b1bcc4509a72933d6f1397b8ba9a5af810a56dd0))
* **cli:** hide plugin sync implementation details ([#439](https://github.com/Vic-Wang-WTG/allagents/issues/439)) ([68245b5](https://github.com/Vic-Wang-WTG/allagents/commit/68245b5f6bc537cf68a32a5325917c2aa5248be3))
* **cli:** install skills from SKILL.md URLs ([#452](https://github.com/Vic-Wang-WTG/allagents/issues/452)) ([a4a3a4d](https://github.com/Vic-Wang-WTG/allagents/commit/a4a3a4dab010cb59c083730272b6f36638043065))
* **cli:** make yes installs non-interactive ([#505](https://github.com/Vic-Wang-WTG/allagents/issues/505)) ([ef3dae7](https://github.com/Vic-Wang-WTG/allagents/commit/ef3dae72dbf9310361c19fbb58d0e3504431bba1))
* **cli:** move update notice to top of output and highlight in yellow ([#220](https://github.com/Vic-Wang-WTG/allagents/issues/220)) ([399eedd](https://github.com/Vic-Wang-WTG/allagents/commit/399eedd4d9e3710de3d1fd4d32a992c6d0e12250))
* **cli:** preserve Windows command arguments ([#469](https://github.com/Vic-Wang-WTG/allagents/issues/469)) ([5daffc7](https://github.com/Vic-Wang-WTG/allagents/commit/5daffc7503e0950fdaac7b37c634f13d1b080954))
* **cli:** report workspace update failures and use its canonical name ([#528](https://github.com/Vic-Wang-WTG/allagents/issues/528)) ([5326497](https://github.com/Vic-Wang-WTG/allagents/commit/5326497d77217c858f0beadb774d99e7c1419c42))
* **cli:** resolve deprecated 'workspace status' alias in agent-help ([#416](https://github.com/Vic-Wang-WTG/allagents/issues/416)) ([de8dedc](https://github.com/Vic-Wang-WTG/allagents/commit/de8dedc2fe479129f0c65cc8f04c01bb4337800b))
* **cli:** retain session data when removing profiles ([#639](https://github.com/Vic-Wang-WTG/allagents/issues/639)) ([1273e51](https://github.com/Vic-Wang-WTG/allagents/commit/1273e510b7adc9b6f5f51f4d973c9c0d9872bc6f))
* **cli:** revert plugin list heading to 'Installed plugins:' ([#417](https://github.com/Vic-Wang-WTG/allagents/issues/417)) ([dc6d1b3](https://github.com/Vic-Wang-WTG/allagents/commit/dc6d1b34c18f3aefed8dceb866cb8f8be1df6466))
* **cli:** separate skill check and apply progress ([#515](https://github.com/Vic-Wang-WTG/allagents/issues/515)) ([b4af16b](https://github.com/Vic-Wang-WTG/allagents/commit/b4af16b258f3843945aa16b03baefadbb41f2890))
* **cli:** show client name in native plugin install output ([#358](https://github.com/Vic-Wang-WTG/allagents/issues/358)) ([90ebd02](https://github.com/Vic-Wang-WTG/allagents/commit/90ebd024d336ddf415987be95526f9da93c9e743))
* **cli:** show short skill names in interactive menus ([#615](https://github.com/Vic-Wang-WTG/allagents/issues/615)) ([7eadf23](https://github.com/Vic-Wang-WTG/allagents/commit/7eadf238a1a48eba8455c65cfce1d4a4d1227336))
* **cli:** simplify interactive plugin update label ([#435](https://github.com/Vic-Wang-WTG/allagents/issues/435)) ([dd481d1](https://github.com/Vic-Wang-WTG/allagents/commit/dd481d1a4093c08e2fc921db4356575a27024b8b))
* **cli:** skip interactive client prompt when --from is used ([#206](https://github.com/Vic-Wang-WTG/allagents/issues/206)) ([035acf8](https://github.com/Vic-Wang-WTG/allagents/commit/035acf8ab7a3916c2bcc95620b9024a2cdf8a887))
* **cli:** support multi-skill search installs ([#404](https://github.com/Vic-Wang-WTG/allagents/issues/404)) ([e68523f](https://github.com/Vic-Wang-WTG/allagents/commit/e68523f44256ca7e35efc22f7871a32d4d413c7c))
* **cli:** support skill search shorthand queries ([#405](https://github.com/Vic-Wang-WTG/allagents/issues/405)) ([44a83d7](https://github.com/Vic-Wang-WTG/allagents/commit/44a83d703b800dcc502c92d4044b86f0526b0c0c))
* **cli:** update stale error message about flat SKILL.md repos ([#247](https://github.com/Vic-Wang-WTG/allagents/issues/247)) ([49d10fe](https://github.com/Vic-Wang-WTG/allagents/commit/49d10feafcc17227e5d8f176aa0793872591c25e)), refs [#241](https://github.com/Vic-Wang-WTG/allagents/issues/241)
* **cli:** update standalone GitHub skills ([#459](https://github.com/Vic-Wang-WTG/allagents/issues/459)) ([94e79a4](https://github.com/Vic-Wang-WTG/allagents/commit/94e79a4916700fe482467c095d35f129ab32ce30))
* **cli:** use skill frontmatter descriptions in search ([#402](https://github.com/Vic-Wang-WTG/allagents/issues/402)) ([2b5de91](https://github.com/Vic-Wang-WTG/allagents/commit/2b5de915a50f89c70724cc4dc594b934ba83f4ed))
* **codex:** skip codex CLI call when no MCP servers to sync and fix Windows ENOENT ([#207](https://github.com/Vic-Wang-WTG/allagents/issues/207)) ([f70145e](https://github.com/Vic-Wang-WTG/allagents/commit/f70145e40ea4849b266e87af209c129ff04e00cc))
* **copilot:** activate project plugin hooks ([#445](https://github.com/Vic-Wang-WTG/allagents/issues/445)) ([5c5734f](https://github.com/Vic-Wang-WTG/allagents/commit/5c5734f88b1498706101614eeeb09c983dbeb1b0))
* **copilot:** keep repository hooks project-scoped ([#442](https://github.com/Vic-Wang-WTG/allagents/issues/442)) ([7e4fade](https://github.com/Vic-Wang-WTG/allagents/commit/7e4fade9283864036a70c812af6f292b3769190f))
* **core:** use os.homedir() instead of trusting HOME env var ([#434](https://github.com/Vic-Wang-WTG/allagents/issues/434)) ([2afa965](https://github.com/Vic-Wang-WTG/allagents/commit/2afa965b61a69853a1529f7b9ea38aff2cd7aac6)), refs [#433](https://github.com/Vic-Wang-WTG/allagents/issues/433)
* decouple repo skills from AGENTS.md to prevent double-loading ([#348](https://github.com/Vic-Wang-WTG/allagents/issues/348)) ([9b2eafe](https://github.com/Vic-Wang-WTG/allagents/commit/9b2eafe6dbbbccc02261cb5e6410643d69f7fa52))
* **deps-dev:** bump @biomejs/biome ([#546](https://github.com/Vic-Wang-WTG/allagents/issues/546)) ([4536ce3](https://github.com/Vic-Wang-WTG/allagents/commit/4536ce340435c8f4ce395cad383047a5fbd48083))
* **deps-dev:** bump @biomejs/biome ([#610](https://github.com/Vic-Wang-WTG/allagents/issues/610)) ([3ca3efc](https://github.com/Vic-Wang-WTG/allagents/commit/3ca3efc83f82f4eb7fbe97bf200e869f13362c1c))
* **deps-dev:** bump @biomejs/biome ([#627](https://github.com/Vic-Wang-WTG/allagents/issues/627)) ([4c3b60c](https://github.com/Vic-Wang-WTG/allagents/commit/4c3b60c58629cae802f1a31b82fe492d2163d1ea))
* **deps-dev:** bump eventsource-parser from 3.1.1 to 4.1.3 ([#629](https://github.com/Vic-Wang-WTG/allagents/issues/629)) ([26f58d9](https://github.com/Vic-Wang-WTG/allagents/commit/26f58d989e3646d52262586b1c1d04b0bde85bbb))
* **deps-dev:** bump execa from 10.1.0 to 10.2.0 in the routine-updates group ([#596](https://github.com/Vic-Wang-WTG/allagents/issues/596)) ([4c14d5b](https://github.com/Vic-Wang-WTG/allagents/commit/4c14d5b795185ee865917edcc7a43b50e462c6dd))
* **deps-dev:** bump the routine-updates group with 2 updates ([#635](https://github.com/Vic-Wang-WTG/allagents/issues/635)) ([61cf656](https://github.com/Vic-Wang-WTG/allagents/commit/61cf65611344a9197bffe682ab9e1a4ef0c3a629))
* **deps-dev:** bump the routine-updates group with 3 updates ([#563](https://github.com/Vic-Wang-WTG/allagents/issues/563)) ([be4f7c9](https://github.com/Vic-Wang-WTG/allagents/commit/be4f7c9c8331630bcea3ab7015036ad9fd340d7c))
* **deps-dev:** bump the routine-updates group with 3 updates ([#571](https://github.com/Vic-Wang-WTG/allagents/issues/571)) ([5ab6109](https://github.com/Vic-Wang-WTG/allagents/commit/5ab610934113e1a8e528a1783953844175273f19))
* **deps-dev:** bump the routine-updates group with 3 updates ([#653](https://github.com/Vic-Wang-WTG/allagents/issues/653)) ([38d71bf](https://github.com/Vic-Wang-WTG/allagents/commit/38d71bffc4259b96bf7786070df6649b3ddcf8b2))
* **deps-dev:** bump the routine-updates group with 3 updates ([#657](https://github.com/Vic-Wang-WTG/allagents/issues/657)) ([e19c625](https://github.com/Vic-Wang-WTG/allagents/commit/e19c625fd0300328c733613cb2e00f87befd7591))
* **deps-dev:** bump the routine-updates group with 3 updates ([#666](https://github.com/Vic-Wang-WTG/allagents/issues/666)) ([e71277c](https://github.com/Vic-Wang-WTG/allagents/commit/e71277c329298977ddaccee880649dc221b609ee))
* **deps-dev:** bump the routine-updates group with 4 updates ([#605](https://github.com/Vic-Wang-WTG/allagents/issues/605)) ([e574442](https://github.com/Vic-Wang-WTG/allagents/commit/e574442dce986ae6281603dc57df0aeedb644042))
* **deps:** patch transitive Hono audit vulnerability ([#583](https://github.com/Vic-Wang-WTG/allagents/issues/583)) ([bb6e803](https://github.com/Vic-Wang-WTG/allagents/commit/bb6e803be5eb98c03e5a950b842a9a62da3b22f4))
* **deps:** release root dependency updates as patches ([#542](https://github.com/Vic-Wang-WTG/allagents/issues/542)) ([66ad792](https://github.com/Vic-Wang-WTG/allagents/commit/66ad792906787abe101ad22f54e2df47e4d9e11d))
* **deps:** update qs to resolve release audit failure ([#602](https://github.com/Vic-Wang-WTG/allagents/issues/602)) ([9824c0c](https://github.com/Vic-Wang-WTG/allagents/commit/9824c0cc56115c09cb99768026fd960f48318dc2))
* **deps:** update simple-git, undici, Bun types and cross-spawn ([#642](https://github.com/Vic-Wang-WTG/allagents/issues/642)) ([6bc8391](https://github.com/Vic-Wang-WTG/allagents/commit/6bc8391da659e26ad0ddd60d8ec4e7760d987105))
* **deps:** update vulnerable Hono dependencies ([#631](https://github.com/Vic-Wang-WTG/allagents/issues/631)) ([639d15a](https://github.com/Vic-Wang-WTG/allagents/commit/639d15a1657d104b1336e659d390921a477fe716))
* **deps:** update vulnerable transitive dependencies ([#593](https://github.com/Vic-Wang-WTG/allagents/issues/593)) ([884ddf0](https://github.com/Vic-Wang-WTG/allagents/commit/884ddf0556416dee34e1a363f7158dc6c312d243))
* **deps:** upgrade undici and require Node.js 22.19 ([#628](https://github.com/Vic-Wang-WTG/allagents/issues/628)) ([0bb5078](https://github.com/Vic-Wang-WTG/allagents/commit/0bb507882885097bc46946bfe0e7941359d4f4fc))
* **docs:** add floating nav bar to landing page ([cd95536](https://github.com/Vic-Wang-WTG/allagents/commit/cd955364b7e8ee228dceb7dfbf17044dea4897a1))
* **docs:** add noop image service to prevent sharp errors ([#357](https://github.com/Vic-Wang-WTG/allagents/issues/357)) ([754798d](https://github.com/Vic-Wang-WTG/allagents/commit/754798d8c897201af7ae4aef7341ff1de7c09de7))
* **docs:** align nav links and GitHub icon vertically ([2fb4188](https://github.com/Vic-Wang-WTG/allagents/commit/2fb4188510e60c3143e350fbbd701a58282ce3ca))
* **docs:** serve documentation under /docs/ URL prefix ([#351](https://github.com/Vic-Wang-WTG/allagents/issues/351)) ([568cb5d](https://github.com/Vic-Wang-WTG/allagents/commit/568cb5d418dbbe200a30b769455a40f074657509))
* **docs:** standardize builds on Bun ([#456](https://github.com/Vic-Wang-WTG/allagents/issues/456)) ([2b43d4b](https://github.com/Vic-Wang-WTG/allagents/commit/2b43d4b8d75b1d8d181308e41c4e9dd8291e8900))
* flatten docs structure, add /docs/ entry point ([7895914](https://github.com/Vic-Wang-WTG/allagents/commit/78959145ef819a42e42f4cf2a6c856f01179e681))
* **format-sync:** deduplicate by source to fix copilot alias double-counting ([#270](https://github.com/Vic-Wang-WTG/allagents/issues/270)) ([582a820](https://github.com/Vic-Wang-WTG/allagents/commit/582a820e425ff7a97be4685d1c552fd321c7f5a6))
* **format-sync:** deduplicate deleted artifacts within display groups ([#254](https://github.com/Vic-Wang-WTG/allagents/issues/254)) ([cb90ea4](https://github.com/Vic-Wang-WTG/allagents/commit/cb90ea42764b4d7744bb7bd982e4d66f9ea70076))
* **format-sync:** deduplicate destinations to prevent double-counting artifacts ([#265](https://github.com/Vic-Wang-WTG/allagents/issues/265)) ([01926a1](https://github.com/Vic-Wang-WTG/allagents/commit/01926a100629d74b3b6906147227276c36532a52))
* **init:** parse /blob/ GitHub URLs the same as /tree/ ([#312](https://github.com/Vic-Wang-WTG/allagents/issues/312)) ([15cb2fc](https://github.com/Vic-Wang-WTG/allagents/commit/15cb2fc7eba53fd8a31d086c37855c69e766c4d3))
* **marketplace:** don't log auto-register when marketplace already exists ([#210](https://github.com/Vic-Wang-WTG/allagents/issues/210)) ([45e0a2e](https://github.com/Vic-Wang-WTG/allagents/commit/45e0a2efeded65912970aec4ca26fa14a893e944))
* **marketplace:** handle invalid registrations safely ([#451](https://github.com/Vic-Wang-WTG/allagents/issues/451)) ([f0716e5](https://github.com/Vic-Wang-WTG/allagents/commit/f0716e58543aceef0e7c85f75c6923a94b164458))
* **marketplace:** make `marketplace add` replace existing entries by default ([#334](https://github.com/Vic-Wang-WTG/allagents/issues/334)) ([e5e247d](https://github.com/Vic-Wang-WTG/allagents/commit/e5e247d369f9259c75840c9ec16c680496d89e5a)), refs [#333](https://github.com/Vic-Wang-WTG/allagents/issues/333)
* **marketplace:** preserve remote cache ownership ([#482](https://github.com/Vic-Wang-WTG/allagents/issues/482)) ([2af576c](https://github.com/Vic-Wang-WTG/allagents/commit/2af576cd5ecf68a3f5c7c3e37588266577607c5b))
* **marketplace:** prevent corrupt registry data loss ([#468](https://github.com/Vic-Wang-WTG/allagents/issues/468)) ([4eeb664](https://github.com/Vic-Wang-WTG/allagents/commit/4eeb664b0042ab48bcfd6b63ca81e5bfab1bc86a))
* **marketplace:** serialize registry writes to prevent lost updates ([#473](https://github.com/Vic-Wang-WTG/allagents/issues/473)) ([dc172f8](https://github.com/Vic-Wang-WTG/allagents/commit/dc172f87779d0e2bb0219d08d2f9511483dbf6f5))
* **marketplace:** show correct scope when user and project registry paths overlap ([#302](https://github.com/Vic-Wang-WTG/allagents/issues/302)) ([eaa395e](https://github.com/Vic-Wang-WTG/allagents/commit/eaa395eb4e491d5469ceae244b0408a4dc992064)), refs [#301](https://github.com/Vic-Wang-WTG/allagents/issues/301)
* **marketplace:** show correct scope when user and project registry paths overlap ([#302](https://github.com/Vic-Wang-WTG/allagents/issues/302)) ([#304](https://github.com/Vic-Wang-WTG/allagents/issues/304)) ([8484401](https://github.com/Vic-Wang-WTG/allagents/commit/848440103084215c1b96d77ab82f1d55156df273)), refs [#301](https://github.com/Vic-Wang-WTG/allagents/issues/301)
* **marketplace:** treat each branch as a separate marketplace ([#209](https://github.com/Vic-Wang-WTG/allagents/issues/209)) ([db0dfce](https://github.com/Vic-Wang-WTG/allagents/commit/db0dfcec6a0607abc78b3b6f016f6dc19895c182))
* **mcp:** fall back to user servers for runtime commands ([#621](https://github.com/Vic-Wang-WTG/allagents/issues/621)) ([2025902](https://github.com/Vic-Wang-WTG/allagents/commit/20259022d239ba60803cfe3e525452c555c5279d))
* **mcp:** offer project destination before workspace setup ([#535](https://github.com/Vic-Wang-WTG/allagents/issues/535)) ([fd51a9c](https://github.com/Vic-Wang-WTG/allagents/commit/fd51a9cbdf65758c693dba68c0987cf830cb3a58))
* **mcp:** rename proxy-stdio command ([#403](https://github.com/Vic-Wang-WTG/allagents/issues/403)) ([696d0ec](https://github.com/Vic-Wang-WTG/allagents/commit/696d0ece75c8f05e66e0b0e569dc9bdbf9f0694a))
* **mcp:** report incomplete profile installs during reconciliation ([#655](https://github.com/Vic-Wang-WTG/allagents/issues/655)) ([6a7f7e2](https://github.com/Vic-Wang-WTG/allagents/commit/6a7f7e211dd55a7dca9b5dd5a5c0c134fed6c56f))
* **mcp:** stop syncing deprecated VS Code user configuration ([#591](https://github.com/Vic-Wang-WTG/allagents/issues/591)) ([d831a28](https://github.com/Vic-Wang-WTG/allagents/commit/d831a282bf98cc62b9cbe4e0f0b2aba10ce3a44b))
* **mcp:** sync VS Code user servers to the Copilot configuration ([#649](https://github.com/Vic-Wang-WTG/allagents/issues/649)) ([37fd819](https://github.com/Vic-Wang-WTG/allagents/commit/37fd819bbf1152694c584f08a34244fd8399cc91))
* **mcp:** use native Windows browser opener ([#397](https://github.com/Vic-Wang-WTG/allagents/issues/397)) ([35d0c84](https://github.com/Vic-Wang-WTG/allagents/commit/35d0c8491d39fdb8ee1c9c869766da2e061f2fa4))
* nest all docs content under /docs/ URL path ([9471a4d](https://github.com/Vic-Wang-WTG/allagents/commit/9471a4dcf19a0b453d839633d27c3b75402755b4))
* normalize double slashes in skills index paths ([#350](https://github.com/Vic-Wang-WTG/allagents/issues/350)) ([60717cd](https://github.com/Vic-Wang-WTG/allagents/commit/60717cd4914742edfe700d2451cb6fcfaeda02a5)), refs [#349](https://github.com/Vic-Wang-WTG/allagents/issues/349)
* **package:** correct bin path and repository URL per npm pkg fix ([26e14e8](https://github.com/Vic-Wang-WTG/allagents/commit/26e14e877d2784ab98e4a963372259c57230b905))
* **plugin:** add semantic deduplication for project-scope plugin install ([#215](https://github.com/Vic-Wang-WTG/allagents/issues/215)) ([2d4d471](https://github.com/Vic-Wang-WTG/allagents/commit/2d4d4719f71b1cdbe8904ffc42297533887d1c5d))
* **plugin:** allow native manifests alongside portable schemas ([#624](https://github.com/Vic-Wang-WTG/allagents/issues/624)) ([5fb08ff](https://github.com/Vic-Wang-WTG/allagents/commit/5fb08ffe03a108ba5fb7d3d4b6205f053db41cd0))
* **plugin:** apply skill selection before syncing ([#613](https://github.com/Vic-Wang-WTG/allagents/issues/613)) ([1045f7e](https://github.com/Vic-Wang-WTG/allagents/commit/1045f7e93e3f920c7ae9b700d447fa6ecfe1a227))
* **plugin:** deduplicate plugin list when cwd is user home directory ([#316](https://github.com/Vic-Wang-WTG/allagents/issues/316)) ([10a19d2](https://github.com/Vic-Wang-WTG/allagents/commit/10a19d2fc2b485ca6b318469769870df5c538aaa)), refs [#315](https://github.com/Vic-Wang-WTG/allagents/issues/315)
* **plugin:** distinguish and target native package installations ([d83a352](https://github.com/Vic-Wang-WTG/allagents/commit/d83a35235721c3d5c6fabec054bb465f3aa3ac79))
* **plugin:** improve plugin list identity ([#470](https://github.com/Vic-Wang-WTG/allagents/issues/470)) ([ffbf6dd](https://github.com/Vic-Wang-WTG/allagents/commit/ffbf6dd8cc620e1920758b4ff019f6bee3e7e362))
* **plugin:** list plugins installed without marketplace.json ([#205](https://github.com/Vic-Wang-WTG/allagents/issues/205)) ([eca9599](https://github.com/Vic-Wang-WTG/allagents/commit/eca9599ad028450614cc3c9df93bda8f006e07d4))
* **plugin:** refresh copied artifacts from local sources ([#555](https://github.com/Vic-Wang-WTG/allagents/issues/555)) ([38354b8](https://github.com/Vic-Wang-WTG/allagents/commit/38354b8deb3299a74f8764d08fb1c5a03ccfa8ac))
* **plugin:** reinstall over existing plugin instead of erroring ([#298](https://github.com/Vic-Wang-WTG/allagents/issues/298)) ([6247754](https://github.com/Vic-Wang-WTG/allagents/commit/62477546bed719c9019848f6a84c10a41d78c436))
* **plugin:** reject skill filters for native installs ([#532](https://github.com/Vic-Wang-WTG/allagents/issues/532)) ([26de7e7](https://github.com/Vic-Wang-WTG/allagents/commit/26de7e78a5a2fd0049fda8c1a4829e69af5ad192))
* **plugin:** remove the unused --force flag from marketplace add ([#518](https://github.com/Vic-Wang-WTG/allagents/issues/518)) ([e9f4c52](https://github.com/Vic-Wang-WTG/allagents/commit/e9f4c52f0d85b0465fdbdbea43250aa1bc656100))
* **plugin:** respect marketplace component boundaries ([#443](https://github.com/Vic-Wang-WTG/allagents/issues/443)) ([fa26133](https://github.com/Vic-Wang-WTG/allagents/commit/fa26133d2637067eaf8cb9a698032803f4e09ad7))
* **plugin:** restore project remote marketplace updates ([#557](https://github.com/Vic-Wang-WTG/allagents/issues/557)) ([4d5fca0](https://github.com/Vic-Wang-WTG/allagents/commit/4d5fca0f4f11d6ec5f812ef9df33cd330605a33c))
* **plugin:** simplify finance formulas and add an editable example ([#560](https://github.com/Vic-Wang-WTG/allagents/issues/560)) ([f40533b](https://github.com/Vic-Wang-WTG/allagents/commit/f40533bfc2a63d7686dc67831b87eae9afd8de06))
* **plugin:** update project-scoped marketplaces ([#446](https://github.com/Vic-Wang-WTG/allagents/issues/446)) ([e509233](https://github.com/Vic-Wang-WTG/allagents/commit/e509233a910525a181d9bbcc3a7543883c5379ec))
* **plugin:** use canonical key for plugin list deduplication ([#216](https://github.com/Vic-Wang-WTG/allagents/issues/216)) ([cabf04a](https://github.com/Vic-Wang-WTG/allagents/commit/cabf04a96d1e8dbec02106f44a8f56396c895404))
* preserve MCP configuration and correct repository detection ([#590](https://github.com/Vic-Wang-WTG/allagents/issues/590)) ([36f42de](https://github.com/Vic-Wang-WTG/allagents/commit/36f42de184a3ada7001c2918280fdca50e2b4f1c))
* preserve vscode workspace folder names on sync ([#328](https://github.com/Vic-Wang-WTG/allagents/issues/328)) ([a72ae45](https://github.com/Vic-Wang-WTG/allagents/commit/a72ae45a0cb57981fc59c4bb3bb122032150a8b6))
* propagate marketplace source for native CLI registration ([#192](https://github.com/Vic-Wang-WTG/allagents/issues/192)) ([cc8e44b](https://github.com/Vic-Wang-WTG/allagents/commit/cc8e44b852a72cfe0979334cde443b400164a4cd))
* pull latest marketplace before resolving plugins ([#176](https://github.com/Vic-Wang-WTG/allagents/issues/176)) ([83718c2](https://github.com/Vic-Wang-WTG/allagents/commit/83718c25f13ccbebd29a4b6f1bb068a0d222b012))
* **release:** avoid unsupported OIDC tag mutation ([#489](https://github.com/Vic-Wang-WTG/allagents/issues/489)) ([0310a14](https://github.com/Vic-Wang-WTG/allagents/commit/0310a146df6e6463606dc3d6aff7e74adc9e33dd))
* **release:** keep finalize versions on main ([#437](https://github.com/Vic-Wang-WTG/allagents/issues/437)) ([7f8860c](https://github.com/Vic-Wang-WTG/allagents/commit/7f8860cad10103e9742c066819314d86f6e54ede))
* **release:** make npm publish retries idempotent ([#426](https://github.com/Vic-Wang-WTG/allagents/issues/426)) ([d60dae9](https://github.com/Vic-Wang-WTG/allagents/commit/d60dae9a6808254085a264dff7355b14214e0e7a))
* **release:** skip already published npm versions ([#427](https://github.com/Vic-Wang-WTG/allagents/issues/427)) ([d55441b](https://github.com/Vic-Wang-WTG/allagents/commit/d55441be0c5fc343a1cf06851d1479b5a0759b1b))
* **release:** support npm 12 publish output ([#503](https://github.com/Vic-Wang-WTG/allagents/issues/503)) ([d794a74](https://github.com/Vic-Wang-WTG/allagents/commit/d794a743d8f0efb7b892d3d0fd8e2c88cb2a4d60))
* remove duplicate introduction (now served from /docs/) ([ad214bb](https://github.com/Vic-Wang-WTG/allagents/commit/ad214bbae1cdcdef282a08f1f9326d72eacc4074))
* remove warning when Claude/Copilot CLI is missing ([#174](https://github.com/Vic-Wang-WTG/allagents/issues/174)) ([c45a042](https://github.com/Vic-Wang-WTG/allagents/commit/c45a0421562ea40c9e55fbc19b5d1242edce05cf))
* **review:** recalibrate interactive findings ([#463](https://github.com/Vic-Wang-WTG/allagents/issues/463)) ([0f57b75](https://github.com/Vic-Wang-WTG/allagents/commit/0f57b75a83acdd309d8185364831086371b2f663))
* **schema:** restore defaults zod 4 drops from the generated schemas ([#514](https://github.com/Vic-Wang-WTG/allagents/issues/514)) ([e058c67](https://github.com/Vic-Wang-WTG/allagents/commit/e058c67b1f3baf93491cca60c5ad4ea821722a12))
* **skill-search:** resolve token from gh credential store ([#399](https://github.com/Vic-Wang-WTG/allagents/issues/399)) ([e687969](https://github.com/Vic-Wang-WTG/allagents/commit/e6879696fac1c14128dc8a52b9927500e6c22eb2))
* **skill:** default an absent plugins key to an empty list ([#513](https://github.com/Vic-Wang-WTG/allagents/issues/513)) ([c3fd4b6](https://github.com/Vic-Wang-WTG/allagents/commit/c3fd4b68ce1cb8e5ff2b84fff6b99900c06dffa7))
* **skills:** auto-detect GitHub URL in skills add command ([#257](https://github.com/Vic-Wang-WTG/allagents/issues/257)) ([cf0a2c7](https://github.com/Vic-Wang-WTG/allagents/commit/cf0a2c75f3e769550e2cb458eb1eae9866d291dc))
* **skills:** canonicalize standalone skill sources ([#408](https://github.com/Vic-Wang-WTG/allagents/issues/408)) ([34df5dd](https://github.com/Vic-Wang-WTG/allagents/commit/34df5ddb51d97bea83e28fbc5052a06756ecd58a))
* **skills:** default to project scope and fix plugin name resolution ([#262](https://github.com/Vic-Wang-WTG/allagents/issues/262)) ([5d4a511](https://github.com/Vic-Wang-WTG/allagents/commit/5d4a511a7df49622e328089243328deb35679716))
* **skills:** handle standalone GitHub skill URLs ([#409](https://github.com/Vic-Wang-WTG/allagents/issues/409)) ([4b8954b](https://github.com/Vic-Wang-WTG/allagents/commit/4b8954b118744054f143db41707cc2b0894940e8))
* **skills:** marketplace-aware skill installation via --from ([#260](https://github.com/Vic-Wang-WTG/allagents/issues/260)) ([085f4cf](https://github.com/Vic-Wang-WTG/allagents/commit/085f4cff54804f0a8887dc372de343f6894aee91))
* **skills:** preserve empty allowlist when removing last skill ([#264](https://github.com/Vic-Wang-WTG/allagents/issues/264)) ([391570d](https://github.com/Vic-Wang-WTG/allagents/commit/391570d5c255530ed9435d6e233ed61452240ae0))
* **skills:** remove empty plugins on skill removal ([#410](https://github.com/Vic-Wang-WTG/allagents/issues/410)) ([f83f5e6](https://github.com/Vic-Wang-WTG/allagents/commit/f83f5e6df3407cd252162855f2f1ac1a0534f6e1))
* **skills:** reuse existing marketplace and clean up --from output ([#263](https://github.com/Vic-Wang-WTG/allagents/issues/263)) ([9d58133](https://github.com/Vic-Wang-WTG/allagents/commit/9d5813397bc3894e9cc583289bb4cd055a58dba7))
* **skill:** support standalone skill URLs ([#406](https://github.com/Vic-Wang-WTG/allagents/issues/406)) ([bc5276c](https://github.com/Vic-Wang-WTG/allagents/commit/bc5276c4d95a0b8c3e3a68fbaedc5c6c25a36542))
* **skills:** use manifest skill paths for correct plugin-skill mapping ([#261](https://github.com/Vic-Wang-WTG/allagents/issues/261)) ([b5d3c24](https://github.com/Vic-Wang-WTG/allagents/commit/b5d3c2464b7733a445bc16769cddce429825d4ac))
* **status:** match branch-qualified cache for GitHub plugins ([#412](https://github.com/Vic-Wang-WTG/allagents/issues/412)) ([6449647](https://github.com/Vic-Wang-WTG/allagents/commit/64496473868ab56678d6836164468d756d013b20))
* symlinks not deleted after removing client from project scope ([#187](https://github.com/Vic-Wang-WTG/allagents/issues/187)) ([89861f5](https://github.com/Vic-Wang-WTG/allagents/commit/89861f5e740deec01a614518a797e97e1d4eac5a))
* **sync-state:** drop per-skill content hash, use git ref for identity ([#389](https://github.com/Vic-Wang-WTG/allagents/issues/389)) ([c9fb7ee](https://github.com/Vic-Wang-WTG/allagents/commit/c9fb7ee368119c66bc28c66a338269104c7ea965)), refs [#388](https://github.com/Vic-Wang-WTG/allagents/issues/388)
* **sync:** accept pi releases above the minimum version ([d00f234](https://github.com/Vic-Wang-WTG/allagents/commit/d00f234b212d1bce7d0845d036f1942db1823784))
* **sync:** copy skill directories even without SKILL.md ([#171](https://github.com/Vic-Wang-WTG/allagents/issues/171)) ([cb76983](https://github.com/Vic-Wang-WTG/allagents/commit/cb769836c5975d86a56d44e6323e3f4499820485))
* **sync:** dedupe agent files sharing a name across .md and .agent.md ([#471](https://github.com/Vic-Wang-WTG/allagents/issues/471)) ([a28e1e6](https://github.com/Vic-Wang-WTG/allagents/commit/a28e1e6f0afb8403dd49428832137e4608cb0331))
* **sync:** deduplicate repo skills and rename heading ([#339](https://github.com/Vic-Wang-WTG/allagents/issues/339)) ([70e3222](https://github.com/Vic-Wang-WTG/allagents/commit/70e322252d6bc0617e5de83facf2e39baa41c608))
* **sync:** display vscode instead of copilot for MCP server output ([#286](https://github.com/Vic-Wang-WTG/allagents/issues/286)) ([7abfbba](https://github.com/Vic-Wang-WTG/allagents/commit/7abfbba17211f63603d4e4b0ecb4429fda612344))
* **sync:** exclude disabled skills from 'Deleted' output ([#255](https://github.com/Vic-Wang-WTG/allagents/issues/255)) ([e783214](https://github.com/Vic-Wang-WTG/allagents/commit/e783214059e3796e6ad0460f0dd3f0b5591cdf26))
* **sync:** harden skill scanning against bad paths, reject filesystem-root plugin sources ([#440](https://github.com/Vic-Wang-WTG/allagents/issues/440)) ([1fdd768](https://github.com/Vic-Wang-WTG/allagents/commit/1fdd768ed48756f75c8c9650bf9e4f5f706ea81d))
* **sync:** preserve supporting files in root skills ([#589](https://github.com/Vic-Wang-WTG/allagents/issues/589)) ([a7d856f](https://github.com/Vic-Wang-WTG/allagents/commit/a7d856f09d14a365ab9b0dfd1e1ff3a1b7988b7e))
* **sync:** preserve VS Code repository edits safely ([#582](https://github.com/Vic-Wang-WTG/allagents/issues/582)) ([69d14dc](https://github.com/Vic-Wang-WTG/allagents/commit/69d14dc49fa33e2886801ee561c2db1bf8ac1f0a))
* **sync:** private repo workspace.source failure no longer blocks plugin sync ([#305](https://github.com/Vic-Wang-WTG/allagents/issues/305)) ([a7623ac](https://github.com/Vic-Wang-WTG/allagents/commit/a7623ac777a28c6e34b7b19f92624930a51db5b5))
* **sync:** remove validation gate from copySkills ([#172](https://github.com/Vic-Wang-WTG/allagents/issues/172)) ([746b844](https://github.com/Vic-Wang-WTG/allagents/commit/746b844b160d760f9f8be67937972468f388ec9c))
* **sync:** reuse deep URL branch cache ([#453](https://github.com/Vic-Wang-WTG/allagents/issues/453)) ([addd441](https://github.com/Vic-Wang-WTG/allagents/commit/addd4410a22e0ef399be37bae3808d38fd7916d0))
* **sync:** skip stale skill directories without SKILL.md ([#170](https://github.com/Vic-Wang-WTG/allagents/issues/170)) ([f465cc7](https://github.com/Vic-Wang-WTG/allagents/commit/f465cc7a5ee14cebecbf9179cc5f7f7d548a8ca5))
* **sync:** sync MCP servers to .mcp.json for claude client ([#279](https://github.com/Vic-Wang-WTG/allagents/issues/279)) ([41bfcb8](https://github.com/Vic-Wang-WTG/allagents/commit/41bfcb8ab3523f86e2e43af9203c7000f6f88f8b))
* **sync:** sync MCP servers to project-scoped .codex/config.toml ([#282](https://github.com/Vic-Wang-WTG/allagents/issues/282)) ([770c235](https://github.com/Vic-Wang-WTG/allagents/commit/770c2353dfa76cbe160aca666387223a285a7728))
* **sync:** warn when no clients configured in workspace.yaml ([#238](https://github.com/Vic-Wang-WTG/allagents/issues/238)) ([eb57609](https://github.com/Vic-Wang-WTG/allagents/commit/eb576096d153f3616673e187cf6adcd08045ad93))
* **sync:** warn when plugin has no effective clients and is skipped ([#240](https://github.com/Vic-Wang-WTG/allagents/issues/240)) ([832e94b](https://github.com/Vic-Wang-WTG/allagents/commit/832e94b9681bef6ad0bd1ba9dec3159cd94805c6))
* **terminology:** change "syncing plugins" to "updating plugins" for consistency ([#414](https://github.com/Vic-Wang-WTG/allagents/issues/414)) ([6d6e84f](https://github.com/Vic-Wang-WTG/allagents/commit/6d6e84f08ed1f29632e760d0a1bf42fbbfc2a2b6))
* **test:** isolate home state under CI quality gates ([#436](https://github.com/Vic-Wang-WTG/allagents/issues/436)) ([174a599](https://github.com/Vic-Wang-WTG/allagents/commit/174a5997d05849f09148566c5ef77cb722bf4e6c))
* **tui:** add search to marketplace browse plugins list ([#297](https://github.com/Vic-Wang-WTG/allagents/issues/297)) ([715944b](https://github.com/Vic-Wang-WTG/allagents/commit/715944bb51f031bda4f03cc8ac1198a3693d92cc))
* **tui:** stop spinner before showing error in workspace init ([#319](https://github.com/Vic-Wang-WTG/allagents/issues/319)) ([6c64ae8](https://github.com/Vic-Wang-WTG/allagents/commit/6c64ae8df9731f2e9c4c593d7b01ab8088b80d17)), refs [#313](https://github.com/Vic-Wang-WTG/allagents/issues/313)
* **workspace:** detect unregistered Codex checkouts before profile apply ([#648](https://github.com/Vic-Wang-WTG/allagents/issues/648)) ([041506e](https://github.com/Vic-Wang-WTG/allagents/commit/041506e8ff1d5640df04949512615ded8172f23b))
* **workspace:** preserve git env for remote clones ([#411](https://github.com/Vic-Wang-WTG/allagents/issues/411)) ([806ed5f](https://github.com/Vic-Wang-WTG/allagents/commit/806ed5fb2b88f46f84402b4892f38b22720c3835))
* **workspace:** preserve untouched YAML formatting during edits ([#580](https://github.com/Vic-Wang-WTG/allagents/issues/580)) ([188034d](https://github.com/Vic-Wang-WTG/allagents/commit/188034d925d4939a9972a031aac99f2a98dadfbd))
* **workspace:** preserve YAML comments when editing configuration ([#575](https://github.com/Vic-Wang-WTG/allagents/issues/575)) ([e0c3702](https://github.com/Vic-Wang-WTG/allagents/commit/e0c3702d69256ff7a6f467d6477fc71d185b2a3f))
* **workspace:** validate profile checkpoints incrementally and filter Pi file skills ([#646](https://github.com/Vic-Wang-WTG/allagents/issues/646)) ([0c197f6](https://github.com/Vic-Wang-WTG/allagents/commit/0c197f665e08bd75087c6a99a92f8143cd51f398))


### Performance

* **package:** cut published package size ([#500](https://github.com/Vic-Wang-WTG/allagents/issues/500)) ([5046577](https://github.com/Vic-Wang-WTG/allagents/commit/50465777ddcc5e60ec23af35ae3428c4c3e49fcc))
* **plugin:** skip unchanged pulls and report refresh progress ([#594](https://github.com/Vic-Wang-WTG/allagents/issues/594)) ([5173182](https://github.com/Vic-Wang-WTG/allagents/commit/5173182baa8426a468a0a1312c7949a2598bdcd0))
* **sync:** reduce repeated parent cleanup during updates ([#600](https://github.com/Vic-Wang-WTG/allagents/issues/600)) ([3c29ad4](https://github.com/Vic-Wang-WTG/allagents/commit/3c29ad49ceaa03ce9b714a117595ce682e9738bf))
* **sync:** seed fetchCache from marketplace registry paths ([#325](https://github.com/Vic-Wang-WTG/allagents/issues/325)) ([610106a](https://github.com/Vic-Wang-WTG/allagents/commit/610106a27642f16dfcc04d09de92a9bfc56d108b))
* **update:** skip unchanged plugin and skill work ([#486](https://github.com/Vic-Wang-WTG/allagents/issues/486)) ([4781541](https://github.com/Vic-Wang-WTG/allagents/commit/4781541bfa5f4e6b3ed4fb762879bcae3afd5a39))
* **workspace:** reuse parsed YAML during writes ([#578](https://github.com/Vic-Wang-WTG/allagents/issues/578)) ([593fd37](https://github.com/Vic-Wang-WTG/allagents/commit/593fd371caa85289317b3486ca8782f586c2ad77))

## [1.30.1](https://github.com/allagentsdev/allagents/compare/v1.30.0...v1.30.1) (2026-12-23)


### Fixed

* **deps-dev:** bump the routine-updates group with 3 updates ([#666](https://github.com/allagentsdev/allagents/issues/666)) ([e71277c](https://github.com/allagentsdev/allagents/commit/e71277c329298977ddaccee880649dc221b609ee))

## [1.30.0](https://github.com/allagentsdev/allagents/compare/v1.29.4...v1.30.0) (2026-12-20)


### Added

* **cli:** preview upstream skill changes and report unchanged skills ([#663](https://github.com/allagentsdev/allagents/issues/663)) ([9eb9308](https://github.com/allagentsdev/allagents/commit/9eb9308967a2a30e5b107f599c43a3c127f46093))
* **cli:** show read-only skill lock hints in resource inventory ([#661](https://github.com/allagentsdev/allagents/issues/661)) ([85911c2](https://github.com/allagentsdev/allagents/commit/85911c2d2b90267db4100592e2f950f6fa03e56a))
* **plugins:** show installed contents and check for updates ([#665](https://github.com/allagentsdev/allagents/issues/665)) ([de33220](https://github.com/allagentsdev/allagents/commit/de332201c235fbe70eaa237835f4a5451ab39d2a))

## [1.29.4](https://github.com/allagentsdev/allagents/compare/v1.29.3...v1.29.4) (2026-12-15)


### Fixed

* **deps-dev:** bump the routine-updates group with 3 updates ([#657](https://github.com/allagentsdev/allagents/issues/657)) ([e19c625](https://github.com/allagentsdev/allagents/commit/e19c625fd0300328c733613cb2e00f87befd7591))

## [1.29.3](https://github.com/allagentsdev/allagents/compare/v1.29.2...v1.29.3) (2026-12-09)


### Fixed

* **deps-dev:** bump the routine-updates group with 3 updates ([#653](https://github.com/allagentsdev/allagents/issues/653)) ([38d71bf](https://github.com/allagentsdev/allagents/commit/38d71bffc4259b96bf7786070df6649b3ddcf8b2))
* **mcp:** report incomplete profile installs during reconciliation ([#655](https://github.com/allagentsdev/allagents/issues/655)) ([6a7f7e2](https://github.com/allagentsdev/allagents/commit/6a7f7e211dd55a7dca9b5dd5a5c0c134fed6c56f))

## [1.29.2](https://github.com/allagentsdev/allagents/compare/v1.29.1...v1.29.2) (2026-12-04)


### Fixed

* **mcp:** sync VS Code user servers to the Copilot configuration ([#649](https://github.com/allagentsdev/allagents/issues/649)) ([37fd819](https://github.com/allagentsdev/allagents/commit/37fd819bbf1152694c584f08a34244fd8399cc91))

## [1.29.1](https://github.com/allagentsdev/allagents/compare/v1.29.0...v1.29.1) (2026-12-03)


### Fixed

* **workspace:** detect unregistered Codex checkouts before profile apply ([#648](https://github.com/allagentsdev/allagents/issues/648)) ([041506e](https://github.com/allagentsdev/allagents/commit/041506e8ff1d5640df04949512615ded8172f23b))
* **workspace:** validate profile checkpoints incrementally and filter Pi file skills ([#646](https://github.com/allagentsdev/allagents/issues/646)) ([0c197f6](https://github.com/allagentsdev/allagents/commit/0c197f665e08bd75087c6a99a92f8143cd51f398))

## [1.29.0](https://github.com/allagentsdev/allagents/compare/v1.28.0...v1.29.0) (2026-12-03)


### Added

* **cli:** inspect untracked resources and reinstall selected skills ([#644](https://github.com/allagentsdev/allagents/issues/644)) ([acc1bfd](https://github.com/allagentsdev/allagents/commit/acc1bfdef45624b246b017dcbb475ea8278df616))


### Fixed

* **deps:** update simple-git, undici, Bun types and cross-spawn ([#642](https://github.com/allagentsdev/allagents/issues/642)) ([6bc8391](https://github.com/allagentsdev/allagents/commit/6bc8391da659e26ad0ddd60d8ec4e7760d987105))

## [1.28.0](https://github.com/allagentsdev/allagents/compare/v1.27.2...v1.28.0) (2026-11-27)


### Added

* **cli:** rename declared and installed profiles safely ([#640](https://github.com/allagentsdev/allagents/issues/640)) ([c62fc05](https://github.com/allagentsdev/allagents/commit/c62fc0536306470d9f3b894cef66b6ae3d4c3d50))


### Fixed

* **cli:** retain session data when removing profiles ([#639](https://github.com/allagentsdev/allagents/issues/639)) ([1273e51](https://github.com/allagentsdev/allagents/commit/1273e510b7adc9b6f5f51f4d973c9c0d9872bc6f))
* **deps-dev:** bump the routine-updates group with 2 updates ([#635](https://github.com/allagentsdev/allagents/issues/635)) ([61cf656](https://github.com/allagentsdev/allagents/commit/61cf65611344a9197bffe682ab9e1a4ef0c3a629))

## [1.27.2](https://github.com/allagentsdev/allagents/compare/v1.27.1...v1.27.2) (2026-11-16)


### Fixed

* **deps:** upgrade undici and require Node.js 22.19 ([#628](https://github.com/allagentsdev/allagents/issues/628)) ([0bb5078](https://github.com/allagentsdev/allagents/commit/0bb507882885097bc46946bfe0e7941359d4f4fc))

## [1.27.1](https://github.com/allagentsdev/allagents/compare/v1.27.0...v1.27.1) (2026-11-16)


### Fixed

* **deps-dev:** bump @biomejs/biome ([#627](https://github.com/allagentsdev/allagents/issues/627)) ([4c3b60c](https://github.com/allagentsdev/allagents/commit/4c3b60c58629cae802f1a31b82fe492d2163d1ea))
* **deps-dev:** bump eventsource-parser from 3.1.1 to 4.1.3 ([#629](https://github.com/allagentsdev/allagents/issues/629)) ([26f58d9](https://github.com/allagentsdev/allagents/commit/26f58d989e3646d52262586b1c1d04b0bde85bbb))
* **deps:** update vulnerable Hono dependencies ([#631](https://github.com/allagentsdev/allagents/issues/631)) ([639d15a](https://github.com/allagentsdev/allagents/commit/639d15a1657d104b1336e659d390921a477fe716))

## [1.27.0](https://github.com/allagentsdev/allagents/compare/v1.26.0...v1.27.0) (2026-11-16)


### Added

* **plugin:** install portable Agent Plugins skills and tools ([#626](https://github.com/allagentsdev/allagents/issues/626)) ([4329c44](https://github.com/allagentsdev/allagents/commit/4329c44cb1427e0d82dafff36a1a9909d2121e7a))


### Fixed

* **plugin:** allow native manifests alongside portable schemas ([#624](https://github.com/allagentsdev/allagents/issues/624)) ([5fb08ff](https://github.com/allagentsdev/allagents/commit/5fb08ffe03a108ba5fb7d3d4b6205f053db41cd0))

## [1.26.0](https://github.com/allagentsdev/allagents/compare/v1.25.0...v1.26.0) (2026-11-13)


### Added

* **mcp:** list user and project declarations by default ([#620](https://github.com/allagentsdev/allagents/issues/620)) ([c307e90](https://github.com/allagentsdev/allagents/commit/c307e90ebb8e893d0e6ab291d83b39e467b49008))


### Fixed

* **mcp:** fall back to user servers for runtime commands ([#621](https://github.com/allagentsdev/allagents/issues/621)) ([2025902](https://github.com/allagentsdev/allagents/commit/20259022d239ba60803cfe3e525452c555c5279d))

## [1.25.0](https://github.com/allagentsdev/allagents/compare/v1.24.2...v1.25.0) (2026-11-12)


### Added

* **cli:** ship optional scheduled-update guidance ([#617](https://github.com/allagentsdev/allagents/issues/617)) ([d61b3ca](https://github.com/allagentsdev/allagents/commit/d61b3ca88962ae5d6b206e577f6f42af70b9e0eb))

## [1.24.2](https://github.com/allagentsdev/allagents/compare/v1.24.1...v1.24.2) (2026-11-11)


### Fixed

* **cli:** show short skill names in interactive menus ([#615](https://github.com/allagentsdev/allagents/issues/615)) ([7eadf23](https://github.com/allagentsdev/allagents/commit/7eadf238a1a48eba8455c65cfce1d4a4d1227336))

## [1.24.1](https://github.com/allagentsdev/allagents/compare/v1.24.0...v1.24.1) (2026-11-10)


### Fixed

* **plugin:** apply skill selection before syncing ([#613](https://github.com/allagentsdev/allagents/issues/613)) ([1045f7e](https://github.com/allagentsdev/allagents/commit/1045f7e93e3f920c7ae9b700d447fa6ecfe1a227))

## [1.24.0](https://github.com/allagentsdev/allagents/compare/v1.23.0...v1.24.0) (2026-11-10)


### Added

* **mcp:** expand managed remote server compatibility ([#609](https://github.com/allagentsdev/allagents/issues/609)) ([9823539](https://github.com/allagentsdev/allagents/commit/982353986e659585b831e185a5907d6d50eec368))


### Fixed

* **deps-dev:** bump @biomejs/biome ([#610](https://github.com/allagentsdev/allagents/issues/610)) ([3ca3efc](https://github.com/allagentsdev/allagents/commit/3ca3efc83f82f4eb7fbe97bf200e869f13362c1c))

## [1.23.0](https://github.com/allagentsdev/allagents/compare/v1.22.0...v1.23.0) (2026-11-04)


### Added

* **mcp:** support compatible OAuth client names ([#607](https://github.com/allagentsdev/allagents/issues/607)) ([a4cc40b](https://github.com/allagentsdev/allagents/commit/a4cc40b267754c860c02d6f5fd1ec171497a5488))
* **plugin:** align legacy marketplace component discovery with Copilot ([#604](https://github.com/allagentsdev/allagents/issues/604)) ([fb9b016](https://github.com/allagentsdev/allagents/commit/fb9b016de36117d061bf41e6c816e3f60115de72))


### Fixed

* **deps-dev:** bump the routine-updates group with 4 updates ([#605](https://github.com/allagentsdev/allagents/issues/605)) ([e574442](https://github.com/allagentsdev/allagents/commit/e574442dce986ae6281603dc57df0aeedb644042))

## [1.22.0](https://github.com/allagentsdev/allagents/compare/v1.21.4...v1.22.0) (2026-10-28)


### Added

* **plugin:** implement read-only local plugin validation ([#599](https://github.com/allagentsdev/allagents/issues/599)) ([80fec49](https://github.com/allagentsdev/allagents/commit/80fec492353285f09101ca5fcf61420220f006aa))


### Fixed

* **deps:** update qs to resolve release audit failure ([#602](https://github.com/allagentsdev/allagents/issues/602)) ([9824c0c](https://github.com/allagentsdev/allagents/commit/9824c0cc56115c09cb99768026fd960f48318dc2))


### Performance

* **sync:** reduce repeated parent cleanup during updates ([#600](https://github.com/allagentsdev/allagents/issues/600)) ([3c29ad4](https://github.com/allagentsdev/allagents/commit/3c29ad49ceaa03ce9b714a117595ce682e9738bf))

## [1.21.4](https://github.com/allagentsdev/allagents/compare/v1.21.3...v1.21.4) (2026-10-26)


### Fixed

* **deps-dev:** bump execa from 10.1.0 to 10.2.0 in the routine-updates group ([#596](https://github.com/allagentsdev/allagents/issues/596)) ([4c14d5b](https://github.com/allagentsdev/allagents/commit/4c14d5b795185ee865917edcc7a43b50e462c6dd))


### Performance

* **plugin:** skip unchanged pulls and report refresh progress ([#594](https://github.com/allagentsdev/allagents/issues/594)) ([5173182](https://github.com/allagentsdev/allagents/commit/5173182baa8426a468a0a1312c7949a2598bdcd0))

## [1.21.3](https://github.com/allagentsdev/allagents/compare/v1.21.2...v1.21.3) (2026-10-26)


### Fixed

* **deps:** update vulnerable transitive dependencies ([#593](https://github.com/allagentsdev/allagents/issues/593)) ([884ddf0](https://github.com/allagentsdev/allagents/commit/884ddf0556416dee34e1a363f7158dc6c312d243))
* **mcp:** stop syncing deprecated VS Code user configuration ([#591](https://github.com/allagentsdev/allagents/issues/591)) ([d831a28](https://github.com/allagentsdev/allagents/commit/d831a282bf98cc62b9cbe4e0f0b2aba10ce3a44b))
* preserve MCP configuration and correct repository detection ([#590](https://github.com/allagentsdev/allagents/issues/590)) ([36f42de](https://github.com/allagentsdev/allagents/commit/36f42de184a3ada7001c2918280fdca50e2b4f1c))
* **sync:** preserve supporting files in root skills ([#589](https://github.com/allagentsdev/allagents/issues/589)) ([a7d856f](https://github.com/allagentsdev/allagents/commit/a7d856f09d14a365ab9b0dfd1e1ff3a1b7988b7e))

## [1.21.2](https://github.com/allagentsdev/allagents/compare/v1.21.1...v1.21.2) (2026-10-21)


### Fixed

* **deps:** patch transitive Hono audit vulnerability ([#583](https://github.com/allagentsdev/allagents/issues/583)) ([bb6e803](https://github.com/allagentsdev/allagents/commit/bb6e803be5eb98c03e5a950b842a9a62da3b22f4))
* **sync:** preserve VS Code repository edits safely ([#582](https://github.com/allagentsdev/allagents/issues/582)) ([69d14dc](https://github.com/allagentsdev/allagents/commit/69d14dc49fa33e2886801ee561c2db1bf8ac1f0a))
* **workspace:** preserve untouched YAML formatting during edits ([#580](https://github.com/allagentsdev/allagents/issues/580)) ([188034d](https://github.com/allagentsdev/allagents/commit/188034d925d4939a9972a031aac99f2a98dadfbd))
* **workspace:** preserve YAML comments when editing configuration ([#575](https://github.com/allagentsdev/allagents/issues/575)) ([e0c3702](https://github.com/allagentsdev/allagents/commit/e0c3702d69256ff7a6f467d6477fc71d185b2a3f))


### Performance

* **workspace:** reuse parsed YAML during writes ([#578](https://github.com/allagentsdev/allagents/issues/578)) ([593fd37](https://github.com/allagentsdev/allagents/commit/593fd371caa85289317b3486ca8782f586c2ad77))

## [1.21.1](https://github.com/allagentsdev/allagents/compare/v1.21.0...v1.21.1) (2026-10-20)


### Fixed

* **deps-dev:** bump the routine-updates group with 3 updates ([#571](https://github.com/allagentsdev/allagents/issues/571)) ([5ab6109](https://github.com/allagentsdev/allagents/commit/5ab610934113e1a8e528a1783953844175273f19))

## [1.21.0](https://github.com/allagentsdev/allagents/compare/v1.20.0...v1.21.0) (2026-10-14)


### Added

* **plugin:** support arbitrary Git remotes for file sources ([#558](https://github.com/allagentsdev/allagents/issues/558)) ([7d3b784](https://github.com/allagentsdev/allagents/commit/7d3b7846082eb09ff81beb3ac41ae0345ce6a467))
* **workspace:** support per-plugin client install modes ([#566](https://github.com/allagentsdev/allagents/issues/566)) ([862a5e1](https://github.com/allagentsdev/allagents/commit/862a5e14b093781aa114f7711796c54b3e5f1dcd))
* **workspace:** support project-only declaration reconciliation ([#559](https://github.com/allagentsdev/allagents/issues/559)) ([481ddef](https://github.com/allagentsdev/allagents/commit/481ddef8e67ab414605ef1a159ce0bc1d1816862))


### Fixed

* **deps-dev:** bump the routine-updates group with 3 updates ([#563](https://github.com/allagentsdev/allagents/issues/563)) ([be4f7c9](https://github.com/allagentsdev/allagents/commit/be4f7c9c8331630bcea3ab7015036ad9fd340d7c))
* **plugin:** refresh copied artifacts from local sources ([#555](https://github.com/allagentsdev/allagents/issues/555)) ([38354b8](https://github.com/allagentsdev/allagents/commit/38354b8deb3299a74f8764d08fb1c5a03ccfa8ac))
* **plugin:** restore project remote marketplace updates ([#557](https://github.com/allagentsdev/allagents/issues/557)) ([4d5fca0](https://github.com/allagentsdev/allagents/commit/4d5fca0f4f11d6ec5f812ef9df33cd330605a33c))
* **plugin:** simplify finance formulas and add an editable example ([#560](https://github.com/allagentsdev/allagents/issues/560)) ([f40533b](https://github.com/allagentsdev/allagents/commit/f40533bfc2a63d7686dc67831b87eae9afd8de06))

## [1.20.0](https://github.com/allagentsdev/allagents/compare/v1.19.1...v1.20.0) (2026-10-10)


### Added

* **plugin:** add finance financial-modeling skill ([#550](https://github.com/allagentsdev/allagents/issues/550)) ([0326dc1](https://github.com/allagentsdev/allagents/commit/0326dc1122927e81b749701fed2671474badce9c))
* **workspace:** add an opt-in pi engineering template ([9403b02](https://github.com/allagentsdev/allagents/commit/9403b02f04048318cdc6417def3ec5092c8cac10))


### Fixed

* **plugin:** distinguish and target native package installations ([d83a352](https://github.com/allagentsdev/allagents/commit/d83a35235721c3d5c6fabec054bb465f3aa3ac79))
* **sync:** accept pi releases above the minimum version ([d00f234](https://github.com/allagentsdev/allagents/commit/d00f234b212d1bce7d0845d036f1942db1823784))

## [1.19.1](https://github.com/allagentsdev/allagents/compare/v1.19.0...v1.19.1) (2026-10-08)


### Fixed

* **deps-dev:** bump @biomejs/biome ([#546](https://github.com/allagentsdev/allagents/issues/546)) ([4536ce3](https://github.com/allagentsdev/allagents/commit/4536ce340435c8f4ce395cad383047a5fbd48083))
* **deps:** release root dependency updates as patches ([#542](https://github.com/allagentsdev/allagents/issues/542)) ([66ad792](https://github.com/allagentsdev/allagents/commit/66ad792906787abe101ad22f54e2df47e4d9e11d))

## [1.19.0](https://github.com/allagentsdev/allagents/compare/v1.18.0...v1.19.0) (2026-09-30)


### Added

* **workspace:** discover nested workspace templates ([#536](https://github.com/allagentsdev/allagents/issues/536)) ([c1acd58](https://github.com/allagentsdev/allagents/commit/c1acd584670fab0dff735b9ac8e71a9b981bf306))

## [1.18.0](https://github.com/allagentsdev/allagents/compare/v1.17.1...v1.18.0) (2026-09-29)


### Added

* **mcp:** select plugin servers for file installs ([#533](https://github.com/allagentsdev/allagents/issues/533)) ([e7b27b2](https://github.com/allagentsdev/allagents/commit/e7b27b2397d69822896d78b1f1e8639046c931b8))


### Fixed

* **mcp:** offer project destination before workspace setup ([#535](https://github.com/allagentsdev/allagents/issues/535)) ([fd51a9c](https://github.com/allagentsdev/allagents/commit/fd51a9cbdf65758c693dba68c0987cf830cb3a58))
* **plugin:** reject skill filters for native installs ([#532](https://github.com/allagentsdev/allagents/issues/532)) ([26de7e7](https://github.com/allagentsdev/allagents/commit/26de7e78a5a2fd0049fda8c1a4829e69af5ad192))

## [1.17.1](https://github.com/allagentsdev/allagents/compare/v1.17.0...v1.17.1) (2026-09-29)


### Fixed

* **claude:** scope project-scope plugin inventory to the selected project ([#531](https://github.com/allagentsdev/allagents/issues/531)) ([1d63045](https://github.com/allagentsdev/allagents/commit/1d630455846bae5ee0fd800703623f9aa72de2e8))
* **cli:** accept Claude synced plugin inventory scope ([#527](https://github.com/allagentsdev/allagents/issues/527)) ([13ff391](https://github.com/allagentsdev/allagents/commit/13ff39123ff307f27bfcc0daa8b207303588ff31))
* **cli:** report workspace update failures and use its canonical name ([#528](https://github.com/allagentsdev/allagents/issues/528)) ([5326497](https://github.com/allagentsdev/allagents/commit/5326497d77217c858f0beadb774d99e7c1419c42))

## [1.17.0](https://github.com/allagentsdev/allagents/compare/v1.16.7...v1.17.0) (2026-09-29)


### Miscellaneous Chores

* pin the next release to 1.17.0 ([#524](https://github.com/allagentsdev/allagents/issues/524)) ([140bc82](https://github.com/allagentsdev/allagents/commit/140bc828891e84cbe583620f9dbb5da46107a74f))

## [1.16.7](https://github.com/allagentsdev/allagents/compare/v1.16.6...v1.16.7) (2026-09-23)


### Fixed

* **cli:** check plugin sources before applying updates ([#516](https://github.com/allagentsdev/allagents/issues/516)) ([b1bcc45](https://github.com/allagentsdev/allagents/commit/b1bcc4509a72933d6f1397b8ba9a5af810a56dd0))
* **cli:** separate skill check and apply progress ([#515](https://github.com/allagentsdev/allagents/issues/515)) ([b4af16b](https://github.com/allagentsdev/allagents/commit/b4af16b258f3843945aa16b03baefadbb41f2890))
* **plugin:** remove the unused --force flag from marketplace add ([#518](https://github.com/allagentsdev/allagents/issues/518)) ([e9f4c52](https://github.com/allagentsdev/allagents/commit/e9f4c52f0d85b0465fdbdbea43250aa1bc656100))

## [1.16.6] - 2026-09-22

### Fixed

- The published project and user workspace JSON Schemas again carry the
  `default: []` annotation on the plugin and client collections — at project
  scope `mcpProxy.clients`, and at user scope `plugins`, `clients`,
  `mcpProxy.clients`, and `profiles.*.plugins` — restoring the defaults the
  previous schema generation dropped.

## [1.16.5] - 2026-09-22

### Fixed

- `allagents skill list` no longer fails with `plugins is not iterable` when the
  user workspace config omits the `plugins` key, as hand-written and
  profile-only configs do. An absent key now means no plugins are declared, and
  the command reports `No skills found.`

### Added

- Direct plugin and skill updates now name each source and show its result as it
  settles instead of staying silent until the whole run finishes. A TTY keeps
  one `Updating ...` line per source, and **Plugins → Update all** leaves the
  current source on its existing spinner; internal preflight and client
  synchronization add no separate status phases. Warnings and failures stay
  detailed, and JSON or redirected output remains one-shot and batched.

## [1.16.3] - 2026-09-21

### Fixed

- `plugin install --yes` and source-backed `skill add --yes` now use configured
  or default scopes and clients without opening interactive prompts.

## [1.16.2] - 2026-09-21

### Fixed

- Clients that share the canonical `.agents/skills/` destination now materialize
  it regardless of declaration order, so a workspace listing such a client
  before `universal` no longer skips syncing that destination.

### Added

- Skills now sync to a curated registry of client destinations: 49 skill-only
  destinations adopted from the pinned `skills@1.7.0` registry, limited to
  coding clients that consume skills directly. Non-coding platforms are
  intentionally excluded, and these destinations claim no instruction file,
  commands, agents, hooks, GitHub overlays, or MCP support. New ids include
  `goose`, `grok`, `qwen-code`, `tabnine-cli`, `warp`, and `zed`.
- Client ids may be written as compatibility aliases: `claude-code` resolves to
  `claude`, `github-copilot` to `copilot`, `gemini-cli` to `gemini`, `droid` to
  `factory`, `amp` to `ampcode`, `kiro-cli` to `kiro`, and `kimi-code-cli` to
  `kimi`. Aliases are accepted anywhere a client id or a `client:file` /
  `client:native` shorthand is accepted, and never create a second destination.
- Client selections are validated against the chosen scope: a client with no
  user-scope destination is rejected with `Client '<id>' does not support user
  scope`, and interactive client pickers list only the destinations valid for
  that scope. `workspace status` reports native resources only for clients with
  tracked state, so a declared but never-synced native client no longer adds an
  installed-CLI requirement.
- The published npm package is now a self-contained artifact: runtime
  dependencies are bundled into `dist/index.js` instead of being declared and
  installed separately, so installing the CLI pulls no dependency tree. Bundled
  third-party licenses ship as `dist/THIRD_PARTY_NOTICES.txt`.

## [1.16.0] - 2026-09-20

### Breaking Changes

- **MCP setup commands**: HTTP servers added with `allagents mcp add` now
  authenticate and route through AllAgents automatically. The public
  `--proxy` option was replaced by `mcp reauth <name>`. The generated
  `mcp proxy` helper remains internal.

  **Migration**: Remove `--proxy` from `mcp add` calls. Renew a managed
  server's credentials with `allagents mcp reauth <configured-name>` instead.

### Fixed

- Project-scoped Copilot MCP servers are now written to `.github/mcp.json`,
  which Copilot CLI discovers, instead of the unsupported
  `.copilot/mcp-config.json` project path.
- Interactive OAuth guidance for `mcp add` and `mcp reauth` now uses normal
  terminal output instead of the error channel. Callback URLs are entered
  through an abortable masked prompt, and failed reauthentication restores the
  previous working credentials.

### Added

- Added a thin first-party AllAgents skill that treats the installed CLI as
  authoritative and follows its progressive `--help --json` indexes and leaf
  contracts instead of relying on memorized commands.
- Added progressive machine-readable CLI help: concise root and group indexes
  lead to leaf contracts with usage guidance, interaction requirements,
  expected output, options, examples, and output schemas.
- Added `mcp tools` discovery and synchronous `mcp call` execution for project,
  user, and profile declarations, with direct HTTP/stdio connections, live
  input help, safe generated flags or exact JSON input, and complete
  human/JSON automation output with nonzero tool-error status.
- MCP commands now choose one declaration destination with `--scope
  project|user` or `--profile <name>`, which cannot be combined; without
  either, a command acts on the current project workspace.
- Added the official TradingView MCP plugin with OAuth-backed access to market
  data, analytics, watchlists, alerts, news, and screeners.
- Added automatic OAuth login to `allagents mcp add` and named credential
  renewal with `allagents mcp reauth`, including local loopback completion and
  remote callback URL paste with strict redirect and state validation.
- Generated HTTP MCP bridges now invoke the current pinned AllAgents version
  through cached `npx`, so managed MCP connections do not require a global
  AllAgents installation.
- Full MCP server management in the interactive TUI, including destination
  selection, listing, inspection, add, reauthenticate, and remove flows for
  project, user, and named-profile declarations. Client configuration updates
  automatically after mutations, with a contextual retry when an update fails.
- Interactive install targeting for `plugin install` and source-backed
  `skill add`: choose project or user scope, select clients, review the exact
  declaration, and confirm before mutation. Automation can use `--scope`,
  `--client`, and `--yes`; JSON, CI, and non-TTY runs remain prompt-free.
- GitHub marketplace URLs in plugin specs, such as
  `plugin@https://github.com/owner/repo`; AllAgents normalizes the URL to the
  canonical source and uses the existing marketplace registration flow.
- Interactive install confirmation now defaults to **Yes**, making Enter the
  happy path while retaining an explicit cancellation choice.
- Atomic publication of targeted plugin declarations, preserving existing
  plugin fields and writing per-plugin client overrides only when they differ
  from the selected scope's top-level clients.

## [1.15.0] - 2026-09-18

### Fixed

- `plugin update`, `skill update`, and `plugin marketplace update` now skip
  sources that already match their recorded revision. Unchanged plugins, skills,
  and marketplaces are no longer fetched, re-cloned, or re-applied; unchanged
  plugins and skills are reported as skipped instead of updated, while
  `plugin marketplace update` still reports a current marketplace as updated. A
  source shared by several plugins in one run is checked once.
- Project-scoped marketplaces keep their own cache directory under
  `~/.allagents/marketplaces/.projects/`, so a project marketplace no longer
  overwrites or reads the user-scope cache entry of the same name. Project
  caches left in the user cache root stay readable and are migrated when that
  marketplace is updated.
- Adding or replacing a marketplace is staged and committed in one step: when
  the clone, the manifest, or the registry write fails, the previous
  registration and cache are preserved instead of leaving a partial marketplace
  directory behind.
- `plugin marketplace list` reports each marketplace's version from the registry
  and cache that own it, so project-scoped entries no longer show the user-scope
  version or none at all.

### Added

- Pi and OMP as file-sync clients at project and user scope, including native
  runtime skill paths and agent instructions.
- Native Pi package and OMP marketplace-plugin lifecycle support for install,
  update, uninstall, status, and list output, with fail-closed trust and
  ownership checks.
- Global Pi and OMP profiles declared in `~/.allagents/workspace.yaml`, with
  preflighted install/status/remove commands, generated launchers, incremental
  managed-versus-referenced ownership state, and repeatable
  `allagents update --profile`.
- Pi profile MCP materialization with an explicitly declared, usable
  profile-scoped `pi-mcp-adapter`, plus native OMP named-profile marketplace
  lifecycle and revision verification.
- OpenCode global profiles using additive `OPENCODE_CONFIG` and
  `OPENCODE_CONFIG_DIR` overrides, file-installed skills and commands, strict
  settings, MCP serialization, generated launchers, and ownership-safe cleanup.
- Claude Code global profiles using isolated `CLAUDE_CONFIG_DIR` roots,
  additive MCP configuration, strict settings, native marketplace/plugin
  lifecycle, generated launchers, and ownership-safe cleanup.
- Copilot global profiles using isolated `COPILOT_HOME` and
  `COPILOT_CACHE_HOME` roots, with native marketplace/plugin lifecycle,
  skills, agents, and hooks, MCP configuration, strict settings, generated
  launchers, and ownership-safe cleanup.
- Codex global profiles using an owned `CODEX_HOME` and a `<profile>.config.toml`
  named profile, with a generated launcher that runs `codex --profile <name>`,
  MCP translation that keeps secret values unresolved, and ownership-safe
  cleanup.
- Versioned user and project workspace JSON Schemas generated from the runtime
  Zod models, with CI drift enforcement and YAML Language Server setup docs.
- Added `allagents profile list`, a read-only inventory of every declared
  profile plus each installed profile whose declaration is missing. Human and
  JSON output report each profile's overall status, whether it is declared and
  installed, its clients, and every launcher path with its PATH state. The
  command never opens a selector and changes no files or native state.

## [1.13.9] - 2026-09-14

### Fixed

- Marketplace registry writes are serialized per registry file and reload the
  latest saved state before merging their own change, so concurrent updates to
  plugins backed by the same marketplace no longer silently overwrite each
  other's changes. Concurrent temporary-file renames on Windows no longer make
  `allagents update` fail with `EPERM`.

## [1.13.8] - 2026-09-12

### Fixed

- A plugin that ships both `<name>.md` and `<name>.agent.md` for the same agent
  now syncs that agent once: the `.agent.md` file is kept, the `.md` twin is
  removed, and the survivor is tracked in sync state so later purges do not
  orphan it. Only files the synced plugins actually provide are considered, so
  unmanaged user files are never removed, and dry runs report the same dedup as
  a real sync.
- `plugin list` now identifies entries consistently: marketplace entries are
  headed by `plugin@marketplace`, while direct GitHub and local entries use a
  friendly final-segment name and show their effective source, including a
  configured Git ref. Every entry keeps `Type` and `Scope`, `Clients` appears
  when at least one file target or tracked native installation is known, and
  native clients are labeled explicitly. With `--json`, entries include the
  friendly `name`, raw `spec`, `marketplace`, `scope`, and `kind`, plus
  `clients` and `nativeClients` when present.

## [1.13.7] - 2026-09-10

### Breaking Changes

- **Plugin Git ref terminology**: Renamed workspace plugin `pin` to `ref`, CLI
  `--pin` to `--ref`, and sync-state `pinnedRef` to `requestedRef`. Inline
  `owner/repo@ref` sources are unchanged.

  **Migration**: Replace `pin:` with `ref:` in plugin objects and `--pin` with
  `--ref` in scripts. This is a clean cutover; the old names are not accepted.

### Fixed

- Windows native client commands are launched without a shell, so their
  arguments reach the client unchanged instead of being re-parsed by `cmd.exe`.
  Command shims are resolved to their real target and interpreter, and a shim
  that targets a `.bat`, `.cmd`, or `.ps1` file, or uses an interpreter other
  than `node`, is refused with an error instead of being executed.
- An unreadable marketplace registry now fails with an error naming the file
  instead of being treated as empty and overwritten, and registry writes are
  atomic, so an interrupted write can no longer truncate or corrupt the file.
  The existing file mode is preserved.
- `skill update` and the TUI's **Plugins → Update all** now include skills
  installed directly from a GitHub URL, including sources whose cache is shared
  with a plugin or marketplace entry; previously those standalone sources were
  left out of the update run.
- `skill add` accepts a URL that ends in `SKILL.md`, such as
  `https://github.com/owner/repo/blob/main/skills/pdf/SKILL.md`, and normalizes
  it to the containing skill directory.
- Plugin sources given as a deep GitHub URL that includes a branch, such as
  `https://github.com/owner/repo/blob/main/skills/example`, now resolve and
  cache at that branch, so repeated syncs reuse the same cache entry instead of
  cloning again.

### Added

- Workspace configuration supports an optional top-level `setup` list, and
  `allagents workspace setup` runs the entries that match the current platform
  and architecture. String entries run everywhere; object entries may restrict
  execution with `platforms` and `architectures`, and nonmatching entries are
  reported as skipped. Matching commands are shown immediately before they run,
  execute sequentially from the workspace root with inherited terminal I/O, and
  stop on the first nonzero exit or terminating signal. `workspace init`,
  `update`, and `workspace sync` never run setup commands, because workspace
  templates may come from untrusted remote sources. With `--json`, stdout holds
  one deterministic result document in declaration order, each entry reporting
  `succeeded`, `failed`, or `skipped`, while command announcements and output go
  to stderr.
- Added the first-party `engineering` plugin to this repository's marketplace,
  which ships the `pr-interactive-review` and `worktree` skills below.
- Added the `pr-interactive-review` skill to the engineering plugin. It turns a
  structured GitHub pull request review into a local interactive site with
  business context, verdict and metrics, status-grouped findings, severity and
  status filters, search, reviewed-commit source links, and local comments. It
  never posts to GitHub, keeps generated review data outside the repository, and
  binds to loopback unless `--expose` is passed.
- Interactive review findings are presented as present defects only when their
  cited evidence names a concrete triggering setup and an observable outcome;
  otherwise the finding becomes an evidence-seeking open question. Reviewer
  corrections are recorded as local lifecycle revisions instead of edits to the
  original review artifact.
- Every interactive review now carries a constrained
  `interactive-presentation.json` sidecar (eyebrow, headline, summary, context
  cards, and an optional mental model) consumed by the shared renderer;
  workspaces without presentation metadata still render using the review title,
  intent, and primer fields.
- Added the `worktree` skill to the engineering plugin, which adds and removes
  isolated Git worktrees under a sibling `<repo>__worktrees/` directory. It
  reuses an existing local branch, creates a tracking branch when the remote has
  one, and otherwise creates the branch from a start point or the remote default
  branch. `WORKTREE_ROOT` and `WORKTREE_REMOTE` override the parent directory
  and remote, and removal keeps Git's dirty-worktree protection unless `--force`
  is passed.

## [1.13.5] - 2026-08-20

### Fixed

- Marketplace registrations are validated before use: a marketplace name that is
  not a single directory name, a remote cache path that is a symbolic link, and
  a local source that points at a filesystem root or the home directory are
  rejected with an error instead of being registered or followed.
- Marketplace registry entries are treated as untrusted data. A failed refresh
  preserves the existing registration and its cached content, deletion is
  limited to cache paths AllAgents actually manages (any other path is kept and
  reported as a warning), and `plugin update` reports a marketplace it cannot
  access instead of failing the run.

### Added

- Added `allagents skill update [skill...] [--scope <scope>] [--yes]`, which
  checks installed remote skills for upstream changes, updates the surviving
  skills, and reconciles skills that were deleted upstream. A read-only
  preflight runs against disposable checkouts before any config or cache is
  changed. When an installed skill has disappeared upstream, interactive runs
  list the affected copies and ask once for the shared physical source:
  accepting removes the deleted selectors and advances that source, while
  declining keeps the local copies and skips every update from that source.
  Non-interactive runs — `--yes`, redirected input or output, CI, and `--json` —
  behave like declining, so unattended updates never delete skills. `--json`
  reports one status per physical source (`updated`, `removed`, `retained`,
  `skipped`, `failed`, `cancelled`); retained and skipped results exit 0, usage
  errors exit 2, and operational failures exit 1.

## [1.13.4] - 2026-07-30

### Fixed

- Copilot project sync now activates plugin hook declarations from `hooks.json`
  or `hooks/hooks.json` by combining them into the AllAgents-owned
  `.github/hooks/allagents.json` with each plugin's `COPILOT_PLUGIN_ROOT` bound,
  instead of copying the declaration verbatim where that variable would not
  resolve. A declaration that cannot be read, is not valid JSON, or lacks the
  version-1 `hooks` object envelope is reported and omitted without rejecting
  the plugin or suppressing its other artifacts, and `disableAllHooks: true`
  contributes no entries. Copilot package metadata under `.github/plugin/` is no
  longer copied into the project overlay.
- Repository hooks under `.github/hooks/` are never promoted into the
  user-global `~/.copilot/hooks/` directory. Copies that older versions may have
  left there are kept in place and reported for manual review, because their
  ownership was not tracked.
- Marketplace entries marked `strict: false` now define the complete set of
  plugin components, so skills, commands, agents, hooks, and MCP servers the
  entry omits are no longer inferred from the repository, and `.github/` content
  is not treated as a plugin artifact. Marketplace manifests are also read from
  `.github/plugin/marketplace.json`, which takes precedence over
  `.claude-plugin/marketplace.json` when a repository has both.
- `plugin update` and the TUI's **Plugins → Update all** now refresh
  marketplaces in the scope that declares each plugin, so project-scoped
  marketplace registrations are updated instead of being resolved against the
  user registry. A plugin installed in both scopes is updated once per scope.

## [1.13.3] - 2026-07-15

### Fixed

- Skill scanning during sync no longer aborts on unreadable directories: read
  failures are reported as warnings with remediation steps, symlinks and
  junctions are skipped, and the remaining plugins still sync.
- Installing or adding a plugin whose local source resolves to a filesystem root
  (for example a bare `\` on Windows) is now rejected instead of being written
  to `workspace.yaml`, where it later broke sync.
- User-scope sync now prints its `Warnings:` section like project-scope sync,
  instead of discarding warnings.

## [1.13.2] - 2026-07-13

### Fixed

- Interactive plugin install, update, and removal, plus skill updates from the
  plugins browser, no longer expose the internal sync step: progress reads
  `Updating...` and the final message names only the action (`Installed`,
  `Updated`, `Removed`).

## [1.13.1] - 2026-07-13

### Fixed

- User-scope sync resolves the home directory through the operating system
  instead of the `HOME` environment variable, so a mistranslated `HOME` (for
  example under Git Bash) can no longer make sync treat a drive root as home and
  walk into permission-restricted system folders.
- `allagents status` now finds the plugin cache for sources that pin a branch,
  instead of reporting a successfully installed branch-qualified source as not
  cached.
- `status` and `skill list` output shortens GitHub sources to `owner/repo`,
  dropping `/blob/<default-branch>/` and keeping `@<ref>` for non-default refs.
- `--agent-help workspace status` resolves the deprecated `workspace status`
  command path to `status` instead of failing with `Unknown command`.
- Workspace initialization prints `Updating plugins...` instead of
  `Syncing plugins...`, matching the wording used elsewhere.

### Added

- Codex project sync now installs plugin hooks: skills are copied into
  `.codex/skills/` and plugin hooks are merged into `.codex/hooks.json`,
  preserving hooks the user already declared there. Plugins can declare hook
  paths or inline hooks in `.codex-plugin/plugin.json`, falling back to
  `hooks/hooks.json`.
- `skill add owner/repo` now treats a bare GitHub source (`owner/repo`,
  `gh:owner/repo`, or a `https://github.com/...` URL) as a skill source and
  installs all of its skills, instead of failing as an unknown skill name. On a
  TTY it shows a picker with every discovered skill pre-selected so any can be
  deselected; non-TTY and `--json` runs install all of them.
- `skill add` shows the same picker for marketplace sources, grouping skills by
  plugin name, with every skill pre-selected and fallback to install-all in
  non-TTY and `--json` runs.
- Skill discovery is now recursive, so nested layouts such as
  `skills/research/llm-wiki/SKILL.md` are found and can be selected by leaf name
  or by their `category/skill` subpath. `skill add --list` no longer reports
  container directories without a `SKILL.md` as skills.
- `skill add` accepts a GitHub source as its positional argument together with a
  selector (`--skill`, `--list`, `--all`), and the new `--skill` flag takes a
  comma-separated list of skill names for multi-skill installs.
- `allagents status` now works without the `workspace` prefix, matching how
  `update` is exposed; `allagents workspace status` still resolves as an alias.
- `allagents status` and `allagents plugin list` label each entry as a `skill`
  or a `plugin`, with the same value in the JSON `kind` field and in the
  interactive status panel and plugins picker.
- Added a Claude Code plugin manifest for the `deepwiki` plugin, matching the
  other first-party plugins in the AllAgents plugin marketplace.

## [1.11.9] - 2026-05-21

### Fixed

- Plugin, marketplace, and remote workspace-repository git operations keep the
  inherited environment instead of a stripped one, so credential helpers,
  `~/.gitconfig`, SSH agent settings, and shell-configured proxies apply to
  clones and pulls again. Managed repository clone and pull now also run with
  interactive credential prompts disabled and Git LFS smudge skipped, which
  those paths previously allowed.

## [1.11.8] - 2026-05-21

### Fixed

- Installing from a GitHub URL that points at one skill directory now works: a
  URL such as `https://github.com/owner/repo/tree/main/skills/my-skill` passed
  to `allagents skill add` resolves the skills inside the referenced directory,
  records the repository as the canonical plugin source instead of accumulating
  a duplicate entry, and keeps working for later `allagents update` runs.
- `allagents skill search` ranks results by relevance: exact and prefix
  skill-name matches first, then namespace, description, owner, and repo
  matches, weighted by star count. Each result shows its star count and its own
  `SKILL.md` frontmatter description, falling back to the repository
  description.
- `allagents skill search --limit` now caps the merged result set rather than
  each underlying query, with a default of 15, and `SKILL.md` detection is
  case-insensitive. Results that duplicate workspace-synced skill files under
  hidden output directories such as `.agents/skills` or `.copilot/skills` are
  filtered out, and those directories no longer leak into skill namespaces.
- `allagents skill search` reads credentials from the `gh` credential store
  (`gh auth token`) when `GITHUB_TOKEN` and `GH_TOKEN` are unset, so an existing
  `gh auth login` is enough, and its unauthenticated error points at
  `gh auth login`.
- In a terminal, `allagents skill search` prints one summary line before the
  picker — `Showing N skills matching "query"` — instead of the full result
  table, and the picker prompt no longer repeats the result count.
- Removing a skill with `allagents skill remove` or from the TUI now removes the
  plugin entry itself when no other skill of that plugin stays enabled, and the
  TUI list refreshes immediately after a removal.
- The generated MCP proxy helper is now `allagents mcp proxy <serverUrl>`;
  `allagents mcp proxy-stdio` was a temporary name and is no longer accepted.
  Proxied client configurations are regenerated with the new name on the next
  update, so no manual edit is needed.

### Added

- `allagents skill search` accepts a bare query as shorthand, for example
  `allagents skill pr-search`, `allagents skill pr search`, or
  `allagents skill "pr search"`; all of them run the search instead of failing
  as an unknown subcommand. A single bare word is still treated as a subcommand
  name so typos remain visible.
- The install prompt after `allagents skill search` in a terminal is a
  searchable multi-select, so the plugins behind several selected results are
  installed in one pass; already-installed and failed repositories are reported
  separately.

## [1.11.0] - 2026-05-18

### Breaking Changes

- The canonical command group is the singular `skill`; `allagents skills` keeps
  working as a permanent alias with identical output. JSON envelopes and
  generated help now report `skill <subcommand>` as the command name.

  **Migration**: None required — `allagents skills ...` keeps working.
  Automation that reads the `command` field of JSON output should expect the
  `skill` prefix.

### Fixed

- Generated VS Code workspace files keep repository folder paths as written in
  `workspace.yaml` — relative paths stay relative — instead of rewriting them to
  absolute paths.
- OAuth login for proxied MCP servers opens the browser with each platform's
  native opener, including on Windows.
- `allagents skill add` and `allagents skill remove` no longer print the
  redundant `Syncing workspace...` and `Sync complete.` pair; the confirmation
  line and the per-client sync output are unchanged.

### Added

- Top-level `allagents init [path]` for creating a workspace; the previous
  `allagents workspace init` command remains a backward-compatible alias.
- `allagents skill search <query>` discovers skills on GitHub through the Code
  Search API, accepting `--owner`, `--page`, and `--limit` (1–100, default 30)
  and printing either a human table or the standard JSON envelope.
- Skill search also matches skills whose directory path contains the query even
  when their `SKILL.md` never mentions it, such as skills under
  `plugins/cargowise/skills/`, and reports each hit by its namespace-qualified
  name so identically named skills in different namespaces stay distinct.
  Duplicate hits for the same skill folder collapse into one result.
- `allagents skill add --list` (`-l`) lists the skills available at a `--from`
  source without installing anything, and `allagents skill add --all` installs
  every discovered skill from the source, including every skill of every plugin
  when the source is a marketplace.
- Skills and plugins can be pinned to a Git ref: an inline `owner/repo@<ref>`
  source (optionally with a `/subpath`), a `pin:` field on a workspace plugin
  entry, or `--pin <ref>` on `allagents skill add`. Pins are honored by
  `allagents update`, and combining `--pin` with an inline `@ref` is rejected.
- `--json=<field>,<field>` narrows command output to a per-command field
  allowlist and `--jq <expr>` pipes the JSON envelope through `jq`. Unknown
  fields exit 2 with the available fields listed, and `--jq` without `--json`
  exits 2.
- `allagents mcp add <name> <url> --proxy` serves an HTTP MCP server through the
  built-in AllAgents HTTP-to-stdio proxy for the targeted clients instead of the
  external `mcp-remote` package, and records the proxied intent per server under
  `mcpProxy.servers` in the workspace configuration so later syncs keep the
  rewrite. Generated client configs call the internal helper
  `allagents mcp proxy-stdio <serverUrl>`.
- The TUI Skills menu gained **Search online**, which prompts for a query, lists
  matching GitHub skills, and installs the plugin behind the selected result.

## [1.8.0] - 2026-04-10

### Added

- Added the `allagents mcp` subcommand for managing MCP servers declared in
  the workspace. `mcp add <name> <commandOrUrl>` writes a server to
  `workspace.yaml` and syncs it to configured clients, `mcp remove <name>`
  removes it and unsyncs it from clients, `mcp list` and `mcp get <name>`
  inspect declarations, and `mcp update` syncs MCP servers only without
  touching other artifacts. `mcp add` accepts `--transport`, repeatable
  `--arg`, `-e`/`--env`, and `--header`, plus `--client` to filter clients
  and `--force` to replace an existing server of the same name.
- Transport is detected from the command or URL argument, so `--transport`
  is only needed to override it; inconsistent combinations such as
  `--transport stdio` with a URL or `--arg` with an HTTP URL are rejected.
- Added a top-level `mcpServers:` field to `workspace.yaml` for declaring
  HTTP and stdio MCP servers directly instead of through a plugin. A
  per-server `clients:` filter limits which clients receive the server;
  without one it syncs to every configured client that supports
  project-scoped MCP.
- Only MCP servers AllAgents added are tracked and can be modified or
  removed. Servers added by hand to `.mcp.json` or
  `.copilot/mcp-config.json` are left untouched.
- Added a copy-and-run MCP proxy example workspace at
  `examples/workspaces/mcp-proxy`, which installs the deepwiki plugin and
  proxies its HTTP MCP server to Codex through `mcp-remote`.

## [1.7.2] - 2026-04-09

### Fixed

- Native plugin installs now name the client that ran the install, such as
  `installed via claude CLI`, instead of the generic
  `installed via native CLI`.

### Added

- Added managed workspace repositories: a repository entry with
  `managed: true` (or `sync`) is cloned when missing and pulled on every
  workspace sync, `managed: clone` clones it once and never pulls, and
  `managed: false` (the default) leaves the repository untouched.
  `allagents update` and `allagents sync` accept `--no-managed` to skip
  clone and pull operations, and clone, pull, and failure results are
  reported in the sync output and JSON payload.

## [1.7.1] - 2026-03-29

### Fixed

- Skills index entries no longer contain doubled path separators when a
  repository path in `workspace.yaml` ends with a trailing slash.

## [1.7.0] - 2026-03-29

### Fixed

- Repository skills are no longer inlined in `AGENTS.md`, where VS Code
  loaded them twice. Each repository's skills are now written to
  `.allagents/skills-index/<repo-name>.md`, `AGENTS.md` links the index
  files instead, and index files are removed once their skills are gone.
- Repository skill discovery is now opt-in: a repository contributes skills
  only when its `skills` field is `true` or a list of skill directories.

### Added

- Added MCP proxy support: the top-level `mcpProxy:` section in
  `workspace.yaml` rewrites HTTP MCP servers into stdio configurations that
  launch through `npx mcp-remote`, for clients that cannot consume HTTP MCP
  entries directly. The rewrite applies to both project- and user-scoped
  sync.

## [1.6.1] - 2026-03-27

### Fixed

- Repository skills with the same name across repositories are now
  deduplicated: skills under `.agents/` take priority, and otherwise the
  largest file wins. The generated section is titled "Repository Skills"
  instead of "Workspace Skills".

## [1.6.0] - 2026-03-27

### Added

- Workspace repositories now contribute their skills to the agent rules
  AllAgents writes into `AGENTS.md` and `CLAUDE.md`: each discovered skill's
  name, description, and location is listed in an `<available_skills>`
  block, so agents can find repository skills without reading
  `workspace.yaml`. Skills are discovered from the skill directories of the
  configured clients, parsed from `SKILL.md` frontmatter, and symlinked
  skill directories are skipped.
- Added a `skills` field to repository entries in `workspace.yaml` that
  accepts a list of skill directories relative to the repository root, or
  `false` to exclude the repository from the skills index.

## [1.5.0] - 2026-03-27

### Fixed

- `allagents plugin marketplace add` now replaces an existing marketplace
  entry instead of reporting that it already exists, so re-running the
  command updates the registration as intended.

### Added

- Added top-level `allagents update`, with `sync` as an alias, as the
  primary way to sync a workspace. `allagents workspace sync` continues to
  work.
- Workspace init and every sync-state save now create
  `.allagents/.gitignore` excluding `sync-state.json`, which records
  machine-local filesystem paths. Existing entries in the file are
  preserved.

## [1.4.11] - 2026-03-24

### Fixed

- Repository names defined on a folder in `.code-workspace` survive
  `workspace sync`: the name is written back to the matching repository entry
  in `workspace.yaml` and reported as an update, and removing the name from the
  workspace file clears it again.

## [1.4.10] - 2026-03-24

### Fixed

- Sync no longer fetches the same plugin source twice in one run: results
  fetched for the user scope are reused by the project scope, and GitHub
  marketplaces registered during the run are reused instead of being cloned or
  pulled again, including sources that name a branch such as `/tree/main/`.

### Added

- `ALLAGENTS_DEBUG=timing` prints a per-step sync timing breakdown to stderr.

## [1.4.8] - 2026-03-23

### Added

- The interactive TUI now shows the same detailed sync report as the headless
  commands for sync, init, and plugin install: per-client artifact counts,
  generated and failed file details, MCP server changes, warnings, and native
  plugin results.

## [1.4.7] - 2026-03-23

### Fixed

- `plugin list` no longer shows every plugin twice when run from the home
  directory, where the project and user workspace files resolve to the same
  path; plugins are reported once, at user scope.
- A failed workspace init in the TUI stops the spinner and reports the error
  instead of leaving a dangling animation that corrupted the display.

### Added

- Workspace repositories accept an optional `name` field, used as the folder
  name in the generated `.code-workspace` file.

## [1.4.6] - 2026-03-22

### Fixed

- `workspace init --from` parses GitHub `/blob/` URLs the same as `/tree/`
  URLs, so links copied from GitHub's file browser keep their subdirectory path
  instead of failing with "No workspace.yaml found".

## [1.4.5] - 2026-03-22

### Fixed

- A `workspace.source` that cannot be fetched, such as a private repository the
  current credentials cannot clone, no longer aborts `workspace sync`: the
  failure is reported as a warning, workspace file copying is skipped, and the
  remaining plugins still sync.
- Repositories cloned by `workspace init --from` seed the plugin and
  marketplace caches, so the following sync does not clone the same private
  repository again.
- Git clone failures caused by GitHub HTTP 5xx responses are reported as
  authentication problems with guidance to run `gh auth setup-git`, instead of
  as generic server errors.
- Marketplace scope is reported correctly when the user and project registry
  paths resolve to the same file, for example when running from the home
  directory: entries are listed once at user scope instead of appearing at
  project scope with a spurious override warning.

## [1.4.4] - 2026-03-22

### Fixed

- New user-scope workspaces no longer enable the `factory` and `ampcode`
  clients by default.

### Added

- `plugin install` at user scope prompts for client selection when no user
  `workspace.yaml` exists yet, matching project-scope behavior, instead of
  silently applying the default clients.
- The client selection prompt pre-selects `universal`, `copilot`, and `vscode`.

## [1.4.2] - 2026-03-20

### Fixed

- `plugin install` separates its progress line and success message from the
  surrounding sync output with blank lines.

## [1.4.1] - 2026-03-20

### Breaking Changes

- `allagents plugin install` no longer accepts `--force`/`-f`.

  **Migration**: Remove `--force` from `plugin install` invocations; replacing
  an already-declared plugin is now the default behavior.

### Fixed

- `plugin install` now reinstalls a plugin that is already declared, refreshing
  its files and running sync, instead of failing with "Plugin already exists".

## [1.4.0] - 2026-03-20

### Added

- Interactive TUI lists support type-to-filter search: marketplace plugin
  browsing, skills browsing, plugin install, and client selection accept typed
  input to narrow long plugin and client lists.
- The TUI menu shows a compact one-line workspace summary on repeat visits
  instead of repeating the full workspace note box.
- Long-running TUI actions use a single progress spinner whose message updates
  in place, instead of stacking separate action and sync spinners.
- Plugin and skill lists show the name prominently with type and scope metadata
  dimmed to the right, and skills browsing shows each plugin's skill count with
  a truncated preview instead of the full skill inventory.

## [1.3.0] - 2026-03-20

### Fixed

- MCP sync results name the raw client (`vscode`) instead of its `copilot`
  display alias. Artifact counts for skills, commands, agents, and hooks keep
  using the alias, since both clients share those paths.

### Added

- Plugins that define MCP servers now sync them for the Copilot CLI client:
  project-scoped servers are written to `.copilot/mcp-config.json` and
  user-scoped servers to `~/.copilot/mcp-config.json`, both in the
  `{"mcpServers": {...}}` format Copilot CLI reads.
- `allagents workspace update` is now an alias for `allagents workspace sync`.

## [1.2.0] - 2026-03-20

### Fixed

- Plugins with MCP servers now sync them for the `claude` client: project-scoped
  servers are written to `.mcp.json`, the file `claude mcp add --scope project`
  uses, and user-scoped servers are registered and removed through
  `claude mcp add/remove --scope user` under the same ownership tracking as
  other clients.
- Plugins with MCP servers now sync them for the `codex` client at project
  scope, writing `[mcp_servers.*]` sections to `.codex/config.toml` so Codex
  picks them up in trusted projects.

### Added

- Workspace client lists accept the `client:mode` shorthand, so
  `- claude:native` is equivalent to `- name: claude` with `install: native`.
- Sync output labels MCP server results with the client they were written for
  and warns when a plugin defines MCP servers but a configured client does not
  support MCP sync at the current scope.
- Each plugin header in sync output now shows its scope (`project` or `user`),
  and the duplicate per-client artifact summary that repeated the per-plugin
  results has been removed.

## [1.1.0] - 2026-03-20

### Added

- Plugins with MCP servers now sync them for the `vscode` client at project
  scope, writing entries to `<workspace>/.vscode/mcp.json` and tracking them in
  the project sync state so servers are added, updated, and removed with the
  plugin.
- `plugin install` output follows the Claude CLI flow: it announces
  `Installing plugin "<name>"...` and reports
  `✔ Successfully installed plugin: <name> (scope: project)` (or `user`) once
  the sync succeeds.
- `plugin install`, `plugin update`, and `plugin uninstall` no longer repeat the
  per-client artifact summary after their results, and their progress banner
  now reads `Updating workspace...` instead of `Syncing workspace...`.
- The deepwiki plugin is published from this repository's `allagents`
  marketplace, giving MCP access to AI-generated documentation for public
  GitHub repositories (`read_wiki_structure`, `read_wiki_contents`,
  `ask_question`).

## [1.0.15] - 2026-03-20

### Fixed

- Sync artifact counts no longer double-count a source that aliased clients such
  as `vscode` and `copilot` write to different directories; each artifact is
  counted once per client no matter how many directories it lands in.
- The overall sync summary no longer prefixes its totals with a redundant
  `Sync complete:` line.

### Added

- `workspace sync` prints a concise header before its per-plugin results:
  `Updating N plugin(s)...` followed by `✓ Successfully updated M plugin(s)`,
  replacing the separate "Syncing user workspace" and "Syncing project
  workspace" banners.

## [1.0.12] - 2026-03-20

### Fixed

- Sync output no longer double-counts artifacts when the same destination is
  written more than once.

## [1.0.11] - 2026-03-17

### Fixed

- Removing the last skill from a plugin's allowlist now keeps the allowlist
  empty instead of dropping it, so the plugin stays in allowlist mode with all
  of its skills disabled.

## [1.0.10] - 2026-03-17

### Fixed

- `skills add <skill> --from <url>` reuses a marketplace already registered at
  the user or project scope instead of registering a duplicate and warning that
  it overrides the user marketplace, and its marketplace path prints a single
  installing line instead of the marketplace-detection, lookup, and
  already-installed messages.

## [1.0.9] - 2026-03-17

### Fixed

- `skills add --from` now defaults to project scope unless `--scope user` is
  passed. Plain `skills add` keeps resolving the scope from the workspace
  config: project when a project workspace exists, otherwise user.
- Plugin lookup for skills resolves GitHub `{owner}-{repo}` names, so a skill
  whose plugin name differs from the workspace source no longer fails with
  "Plugin not found in workspace config", and `plugin install --skill` no
  longer reports "No skills found" after installation.

## [1.0.8] - 2026-03-17

### Fixed

- Skills from marketplaces whose plugins share one source directory are now
  attributed using each plugin's declared skill list, so a skill goes to the
  plugin that provides it instead of the first plugin discovered.

## [1.0.7] - 2026-03-16

### Fixed

- `skills add <skill> --from <url>` detects a `.claude-plugin/marketplace.json`
  source, registers the marketplace, and installs the owning plugin through the
  marketplace spec with only the requested skill enabled. Adding another skill
  from the same plugin extends the allowlist.

## [1.0.6] - 2026-03-16

### Added

- `skills add` accepts a GitHub repository or skill URL directly and
  auto-detects the skill to install, so the skill and plugin do not have to be
  named separately.

## [1.0.4] - 2026-03-14

### Fixed

- Skills that are only disabled no longer appear as deleted in sync output when
  a plugin is reinstalled with `--skill`. Deleted artifacts are reported as one
  deduplicated line instead of being grouped per client.

## [1.0.3] - 2026-03-14

### Fixed

- The "Deleted" line in sync output no longer repeats an artifact when several
  internal clients map to the same display name, such as vscode and copilot
  both displaying as "copilot".

## [1.0.2] - 2026-03-14

### Added

- Plugin detail in the TUI has an "auto-enable new skills" toggle that switches
  a plugin between allowlist and blocklist behavior, and browsing marketplace
  skills routes through that per-plugin toggle.

## [1.0.1] - 2026-03-14

### Breaking Changes

- `allagents workspace sync` no longer accepts the `--client`/`-c` option.

  **Migration**: Remove `--client` from sync invocations; sync operates on all
  configured clients.

### Fixed

- Sync warns when `workspace.yaml` configures no clients, and when a plugin has
  no effective clients and is skipped, instead of producing no work silently.
- `skills add` no longer claims that flat `SKILL.md` repositories are
  unsupported; the error points to `allagents skills list` for available
  skills.

### Added

- The TUI skills screen lists marketplace skills grouped by plugin when none
  are installed, adds a "Browse marketplace skills..." option when skills
  exist, and shows each plugin's skill names in the install picker.
- Skills repositories that keep `SKILL.md` at the repository root, as created
  by `npx skills init`, are detected and synced. The skill name is read from
  the frontmatter, falling back to the directory name.

## [1.0.0] - 2026-03-13

### Breaking Changes

- **Workspace schema v2**: Skill selection is now configured inline on each plugin entry rather than via top-level `disabledSkills`/`enabledSkills` arrays.

  **Before (v1):**
  ```yaml
  plugins:
    - superpowers@marketplace
  enabledSkills:
    - superpowers:brainstorming
  disabledSkills:
    - my-tools:verbose-logging
  ```

  **After (v2):**
  ```yaml
  version: 2
  plugins:
    - source: superpowers@marketplace
      skills: [brainstorming]
    - source: my-tools@marketplace
      skills:
        exclude: [verbose-logging]
  ```

  **Migration**: Automatic — existing `workspace.yaml` files are migrated to v2 format on the next `allagents workspace sync`. No manual action required.

### Added
- Top-level `allagents skills` command as shorthand for `allagents plugin skills`
- `allagents skills add --from <source>` to install a plugin and enable a skill in one step
- Auto-wrap support for flat SKILL.md repos (npx skills ecosystem compatibility)
- `allagents plugin install --skill` now works even when plugin is already installed
