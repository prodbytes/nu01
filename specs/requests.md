# Request log

Requests that shaped the specification, oldest first. Each entry summarizes
what was asked and what changed. See [README.md](README.md) for the current
spec.

## 2026-10-08

1. **Create the nu01.com website repository.** A static site for the root
   domain: title "nu01.com is LEARNWARE", a description (learnable systems,
   video explanations at prodbytes.substack.com, freemium with premium for
   prodbytes members) and a hero rotating between "More than AI: people
   learning", presence, uplink and rbacr, with reviewed texts and
   generated images. RC/GA releases like prodbytes/presence, aimed at
   nu01.com (RC at rc.nu01.com); the current static site (a redirect to
   prodbytes.substack.com) is to be deleted and replaced. CLAUDE.md and
   AGENTS.md rules copied from presence and adapted.
2. **Internationalize it.** Bundles in English (default), Spanish,
   Portuguese and Catalan; one page per language.
3. **Test on RC before GA.** `release-ga.sh` refuses a commit that hasn't
   been live on rc.nu01.com; the user checks the RC first.
4. **Use the HTML5 UP Dimension template.** The page is now Dimension, with
   the heroes as its articles and a rotating hero line and background.

## 2026-10-10

1. **Move everything into the GitHub repository and add a dev server.**
   The site went onto a branch of `prodbytes/nu01` (created with a README
   on `main`). `devbox services up` now starts a dev server
   (process-compose: `scripts/dev.py` on http://localhost:8090/, rebuilt on
   every change, pages marked LOCAL) and a health monitor. The build gained
   a `local` stage.
2. **Run the local server on port 1415.** The dev server, the health
   monitor and the `local` build stage's origin moved from port 8090 to
   http://localhost:1415/ (still overridable with `NU01_PORT`).
3. **Set up local records on Route 53 so local HTTPS works.** Created the
   A record `local.nu01.com` → `127.0.0.1` in the `nu01.com` zone.
   `scripts/local-certs.sh` makes an mkcert certificate (devbox gained
   mkcert and openssl), and the dev server also serves
   https://local.nu01.com:1443/; the health monitor checks it.
4. **One health-check line per run, and the URLs once.** Every check on
   the line has an icon, a short label and ✅/❌ (each language page now
   has its own 🌐); the local URLs are printed once when the monitor
   starts, not on every run.
5. **Open external links in a new tab, and make it a rule.** Every link to
   another host, nu01.com subdomains included, now has `target="_blank"
   rel="noopener"` (template and bundles); the build fails on one without
   them, and CLAUDE.md states the rule.
6. **Add tabscan to the apps list, with its hero and all.** tabscan
   (scan guitar tabs with the phone, read them as text, share them) is the
   fifth hero: a nav button, a rotating hero line, an article with an
   illustration (`site/img/tabscan.svg`) linking to
   https://tabscan.nu01.com/app/, and a generated background
   (`site/images/bg-tabscan.jpg`), in all four languages.
7. **Link each project's GitHub repository.** The presence, uplink, rbacr
   and tabscan articles have a "Source on GitHub" button (in every
   language) to `github.com/prodbytes/<app>`, opening in a new tab.
8. **Fix the zone lookup in bootstrap, deploy and retire-legacy.** The
   AWS CLI (2.37) never matches `!Config.PrivateZone` in a query, so the
   scripts found no `nu01.com` zone and the deploy-roles stack failed
   (`HostedZoneId` None). They now test ``Config.PrivateZone==`false` ``.
9. **Say "free access" and "premium access" instead of "freemium".** The
   intro line and the meta description, in all four languages, now say
   every service offers free access to everyone, and premium access is
   included for all prodbytes members (first drafted with "role", which
   the user dropped for "access").
10. **Add a prodbytes link to the nav bar.** After the five heroes, the nav
    bar links to https://prodbytes.substack.com/ in a new tab. The hero
    script now only treats nav links with a hero as heroes. Six buttons
    overflowed narrower screens, so the bar tightens below 900px and
    stacks up to 640px.
11. **Make it clear you can sign up, get access to all the apps and support
    us.** Under the access line, a sentence says so and a "Sign up on
    Substack" button links to https://prodbytes.substack.com/subscribe, in
    all four languages.

## 2026-10-13

1. **Feature grigri, and publish it all.** grigri (matchmaking for climbing:
   swipe on plans, match when the whole group says yes, climb together) is
   the sixth hero: a nav button, a rotating hero line, an article with an
   illustration (`site/img/grigri.svg`), an "Open grigri" button to
   https://grigri.nu01.com/ and a "Source on GitHub" button to
   `prodbytes/grigri`, and a generated background
   (`site/images/bg-grigri.jpg`), in all four languages. With seven nav
   buttons, the tighter bar now starts below 1000px (was 900px). Published with the
   sign-up call (PR #11) through RC to GA.

## 2026-10-14

1. **Cut AWS cost.** Every stack is tagged `project=nu01` and `tenancy=GA`,
   `RC` or `shared` for cost allocation. The apps' 14 Route 53 health
   checks (about $24/month) are replaced by the `nu01-monitor` stack: a
   Lambda function checking the same endpoints every 5 minutes, with one
   alarm emailing `julio+health@nu01.com` ([monitor.md](monitor.md)).
2. **Keep the shared infrastructure here, and merge the app subzones.** The
   `nu01-route53-zone` and `nu01-route53-gmail` stacks moved from
   prodbytes/dsp (templates unchanged, now tagged); a new `nu01-dns` stack
   and `scripts/migrate-subzone.sh` merge grigri., tabscan., rbacr. and
   uplink.nu01.com ($0.50/month each) into the nu01.com zone one project at
   a time, keeping each subzone for 48 hours after its delegation is
   removed ([dns.md](dns.md)).

## 2026-10-17

1. **Links to open all apps.** uplink was the only app whose article had
   no link to open it; it now has an "Open uplink" button to
   https://uplink.nu01.com/ (above the source button, under the install
   one-liner), in all four languages. Every app now opens from its article.
2. **Adjust tabscan's name and links: the app is now tabcam.** The
   article, its nav button and hero (`#tabcam`), its bundle keys
   (`tabcam.*`, in all four languages), the illustration
   (`site/img/tabcam.svg`) and background (`site/images/bg-tabcam.jpg`),
   the app link (https://tabcam.nu01.com/app/), the source link
   (https://github.com/prodbytes/tabcam), the README and the monitor's
   checks (tabcam.nu01.com and rc.tabcam.nu01.com, `tabcam_app`) all say
   tabcam. The DNS stack and migration script still name the old
   tabscan. subzone, whose records serve the redirects to tabcam
   ([site.md](site.md), [monitor.md](monitor.md), [i18n.md](i18n.md)).
3. **grigri's call says "Join", always.** Its headline changed from "Find
   someone to climb with" to "Join someone to climb with", and the same in
   Spanish, Portuguese and Catalan (which said "find" too); the spec
   records that it always says "Join".
4. **Push the update.** Released through RC to GA (`0.1.202610171247`).
   The monitor still checked tabscan after the rename, and its alarm was
   firing: `aws cloudformation deploy` keeps a parameter's previous value,
   so the new `Endpoints` default never reached the function.
   `scripts/deploy-monitor.sh` now passes the template's list on every
   deploy; redeployed, all 14 checks pass.

## 2026-10-18

1. **Report AWS cost per project, by day, by month and by profile.**
   `scripts/cost-report.py` (`make cost`, `devbox run cost`) reads Cost
   Explorer through every AWS CLI profile and writes a Markdown and a JSON
   report to timestamped files under `reports/costs/YYYY/MM/` (git-ignored).
   No AWS setup was needed: the `project` and `tenancy` cost allocation tags
   were already active and backfilled ([cost-report.md](cost-report.md)).

## 2026-11-08

1. **Merge the remaining app subzones into nu01.com and delete them, to
   save costs.** A check found none of the records of grigri., tabscan.,
   uplink. or tabcam.nu01.com in nu01.com yet (only their delegations), so
   nothing was deleted. `nu01-dns` gained a `MigrateTabcam` switch holding
   tabcam's aliases, local name and SES email records (DKIM, MAIL FROM,
   DMARC); tabscan's group lost local.tabscan. (deleted with TabScan) and
   its distribution defaults now name the redirect distributions.
   `scripts/migrate-subzone.sh` gained `tabcam`. Round 1 ran for tabscan,
   grigri, uplink and tabcam: their delegations are gone, all 37 subzone
   records answer from nu01.com, every site answers HTTPS and SES still
   reports tabcam.nu01.com verified. Round 2 and the deletions wait until
   2026-11-10 10:46 UTC ([dns.md](dns.md)).

## 2026-12-06

1. **Drop presence's and rbacr's RC.** Asked in the presence repo: "delete
   all related to RC" (presence and rbacr now release GA only). The
   monitor no longer checks `rc.presence.nu01.com/health` and
   `rc.rbacr.nu01.com/health` ([monitor.md](monitor.md)), and `nu01-dns`
   no longer holds the `rc.rbacr.nu01.com` A/AAAA aliases or the
   `RbacrRcDistribution` parameter ([dns.md](dns.md)). The RC stages of
   grigri, tabcam, tabscan and uplink are unchanged.

## 2026-12-23

1. **tabcam's old names survive a recreated distribution** (asked from
   tabcam on 2026-12-02: "do it all", after rc.tabcam.nu01.com stopped
   resolving). `tabcam-rc-web` was recreated on 2026-12-01 with a new
   CloudFront distribution, but `nu01-dns` still aliased
   rc.tabcam.nu01.com to the deleted one, so the name went dark and
   tabcam's RC deploys failed their old-name check (fixed by hand on
   2026-12-02). tabcam.nu01.com and rc.tabcam.nu01.com are now CNAMEs to
   tabs.cam and rc.tabs.cam (TTL 300 s), and the `TabcamDistribution` and
   `TabcamRcDistribution` parameters are gone; deployed. This branch
   carries #19's template (deployed since 2026-11-08) and #27's, as the
   stack has them. tabcam did its round 2 on 2026-12-02 (its site stacks
   validate the old names in nu01.com and write no records to the
   subzone); the subzone stays while `tabcam-email` owns records in it.
   `migrate-subzone.sh tabcam` says there's nothing left to do
   ([dns.md](dns.md)).
