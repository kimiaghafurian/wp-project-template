# AGENTS.md — [Project name]

> One shared instruction file for every AI agent and tool (Claude Code, Codex, Cursor, Copilot, Gemini, and others).
> Copy it to the root of each repository and fill in every `[ ]`. Keep it under ~200 lines.
> Tool-specific files (CLAUDE.md, GEMINI.md, …) only point here. Never duplicate rules in them.

## 0. If you are an AI agent, start here
1. Read this whole file before doing anything.
2. Read `docs/STATUS.md` to see what is in progress and what was decided last.
3. Read the spec for your task in `docs/specs/`. If there is none, stop and ask for one (section 7).
4. Work in small steps, run the checks in section 6 after each, and update `docs/STATUS.md` before you finish.
5. When something here is unclear or conflicts with the task, ask the human. Do not guess.

## 1. Project in one paragraph
- **What:** [e.g. WooCommerce plugin that adds identity verification at checkout]
- **For whom:** [target customer and the problem they have]
- **Status:** [idea / building / live]
- **Stack:** WordPress [6.x], WooCommerce [9.x], PHP [8.1+], MySQL [8], Node [20] for build tools
- **Owner:** Kimia Ghafurian ([kimiaghafurian.com](https://kimiaghafurian.com), hello@kimiaghafurian.com). Final say on scope, design and anything customer-facing.

## 2. Golden rules (never break)
1. Small steps. One logical change per commit. Do not refactor code outside the task.
2. Follow the approved spec. No spec, no new feature.
3. Run the checks (section 6) after every step. If they fail, stop and report.
4. Never commit secrets, `.env`, `wp-config.php`, database dumps or customer data.
5. Ask the human before: deleting files, changing the database schema, adding a dependency, touching payments or personal data, deploying anywhere.
6. Customer first: every change must make sense to the end user, not just pass tests.

## 3. Coding standards
- **WordPress Coding Standards** (WPCS) for PHP, JS and CSS, enforced by PHPCS.
- PHP: `declare(strict_types=1);` in new files, type hints, no short tags.
- Prefix everything with `[prefix]_` (functions, options, hooks, meta keys) or use namespace `[Vendor]\[Plugin]`.
- Text domain `[text-domain]`. Every user-facing string goes through `__()`, `esc_html__()` etc. RTL-safe CSS (Persian support).
- Prefer WordPress APIs to custom code: Settings API, REST API, `WP_Query`, `wp_remote_*`, Transients.
- WooCommerce: CRUD objects only (`wc_get_order()`, `$order->get_meta()`), never direct post-meta queries. Keep HPOS compatibility.
- Enqueue assets with `wp_enqueue_script/style` and a version. No inline `<script>` blocks.
- Comments explain *why*, not *what*. PHPDoc on public functions.

## 4. Folder and file structure
```
[plugin-slug]/
├── [plugin-slug].php      # header + bootstrap only
├── uninstall.php          # clean-up on delete
├── includes/              # PHP classes, one per file, PSR-4 autoload
│   ├── Admin/
│   ├── Frontend/
│   ├── REST/
│   └── Integrations/      # WooCommerce, third-party APIs
├── templates/             # overridable view files
├── assets/{css,js,img}/   # built files
├── src/                   # JS/SCSS sources
├── languages/
├── tests/{unit,integration,e2e}/
├── docs/
│   ├── specs/             # one-page spec per feature
│   └── STATUS.md          # shared hand-off log between humans and agents
├── AGENTS.md              # this file: the single source of truth
└── CLAUDE.md              # pointer to AGENTS.md
```

## 5. Security rules (every change is checked against these)
- **Escape late, on output:** `esc_html()`, `esc_attr()`, `esc_url()`, `wp_kses_post()`, `esc_js()`. Never echo raw variables.
- **Sanitize early, on input:** `wp_unslash()` then `sanitize_text_field()`, `absint()`, `sanitize_email()` etc.
- **Nonces** on every form, AJAX and state-changing request: `wp_nonce_field()`, `check_admin_referer()`, `check_ajax_referer()`. REST routes always have a real `permission_callback`.
- **Capabilities** before every privileged action: `current_user_can( '[capability]' )`. `is_admin()` is not a permission check.
- **SQL:** always `$wpdb->prepare()`. No string-built queries.
- **Files:** `defined( 'ABSPATH' ) || exit;` at the top of every PHP file. Validate uploads with `wp_check_filetype_and_ext()`.
- **Personal data** (IDs, documents, phone numbers): store the minimum, encrypt at rest where possible, never log it, support WordPress privacy export/erase. Follow GDPR and KVKK.
- **Secrets** live in `wp-config.php` constants or environment variables, never in the repo.

## 6. Commands (run after every step)
```bash
composer install                 # PHP dependencies
npm install && npm run build     # assets
composer run lint                # PHPCS + WPCS  (vendor/bin/phpcs)
composer run lint:fix            # auto-fix      (vendor/bin/phpcbf)
composer run analyse             # PHPStan level [5]
composer run test                # PHPUnit unit + integration
npm run test:e2e                 # Playwright end-to-end, if present
```
Local site: [http://[project].local] · WP_DEBUG on locally.

## 7. How we work (spec first)
1. **Spec:** a one-page spec in `docs/specs/[feature].md` (template: `docs/specs/_TEMPLATE.md`).
2. **Plan:** the agent proposes files to touch, steps, and the test for each step.
3. **Approve:** the human approves or changes the plan. Nothing is built before this.
4. **Build:** one small step (reviewable in under 5 minutes).
5. **Check:** run section 6 and report the result in 2–3 lines.
6. **Record:** update `docs/STATUS.md`; add lasting decisions to section 9.

### Delegating to several agents
- One agent owns one task at a time. Write the owner and task in `docs/STATUS.md` before starting.
- Each agent works on its own branch: `[agent]/[short-task-name]`, e.g. `codex/otp-retry`.
- Hand-off note in `docs/STATUS.md`: what was done, what is left, what is unsure.
- A different agent (or role) reviews the work before merge.

## 8. Voice and quality bar (for any text a customer will read)
- Write like a person, not a brochure. Short sentences, concrete examples, no filler words such as "seamless", "robust", "elevate", "unlock", "in today's fast-paced world".
- One idea per sentence. Read it aloud: if it sounds like an ad or a robot, rewrite it.
- Languages: [English / Persian / Turkish]. Write natively in each, never translate word for word.

## 9. Decisions log
| Date | Decision | Why |
|------|----------|-----|
| [YYYY-MM-DD] | [e.g. Use REST API instead of admin-ajax] | [reason] |
