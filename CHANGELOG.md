# AI Grader Central Config Changelog

## 1.2.2 (2026-12-07)

### Changed
- Supports Moodle 5.3. The declared supported range now runs to Moodle 5.3 (tested on 5.3.2), so the plugins overview no longer warns that this plugin does not support the site's Moodle version. Also tidies the code so it passes Moodle's own plugin checks (code style, documentation and build files only; no change to how it works). Nothing to do after upgrading.

## 1.2.1 (2026-11-28)

- Bring your own AI licences are now signed with the LMS Labs production key and checked at https://lms-labs.com/licence. Sites using the old default address move to the new one on upgrade; a custom address is left alone.
- The Bring your own AI page offers every LMS Labs plugin that can use your own AI, when it is installed.

## Version 1.2.0 (27 November 2026)

### One yearly plan per plugin
- Bring your own AI is now sold per plugin: one flat plan at US$500 a year plus GST for each LMS Labs
  plugin, with no tiers and no bundles. The page lists each installed LMS Labs plugin with its own
  Subscribe and Manage buttons.
- Keys for several plugins are kept side by side. The daily check, renewals, grace banner and billing
  portal work per key, and removing one plugin's key leaves the others alone.
- Site-wide keys bought before 1.2.0 keep working until they end.

## Version 1.1.0 (26 November 2026)

### Bring your own AI
- New page: Site administration > Plugins > Local plugins > Bring your own AI.
- A yearly LMS Labs "Bring your own AI" licence lets every LMS Labs plugin run AI on the site's own
  providers instead of LMS Labs credits. Subscribe from the page; the key installs itself after payment.
- Choose a source per kind of AI (text, images, voice, reading images, video): LMS Labs credits,
  Moodle AI (Moodle 4.5+), or your own Anthropic, OpenAI, Google or ElevenLabs key. Video stays on credits.
- Own-key and Moodle AI calls go from the Moodle site straight to the provider, never through LMS Labs.
- Daily licence check, 14-day grace period, admin warning banner while payment is due.
- Usage table: calls on your own AI per plugin over the last 30 days (no personal data).
- API for LMS Labs plugins: `\local_aiconfig\byok\ai::uses_own_ai()`, `text()`, `image()`, `speech()`.
- `text()` takes a `schema` option for structured output: enforced by OpenAI (strict JSON schema) and
  Anthropic (forced tool), and given in the prompt to Gemini and Moodle AI. JSON answers cut off at the
  token limit are reported as failures instead of being returned half-written.
- `text()` takes a `timeout` option (seconds) for long generations that run from a scheduled task.
- Anthropic structured answers keep empty objects (`{}`) as objects.
- `speech()` takes a `format` option: `mp3` (default) or `ogg` (Ogg Opus) for plugins that play Ogg audio.
- `image()` takes a `reference` picture to edit (own OpenAI GPT image key only; `image_edits()` says when
  it is available), for plugins that draw a picture in steps.
- `speech()` takes a `samplerate` option for Google voices.
- `speech()` takes a `rate` option (speaking rate) for Google and OpenAI voices.

## Version 1.0.16 (24 August 2026)

### Marketplace and documentation
- Replaced the placeholder README with accurate installation, credential-priority, compatibility,
  shared-credit and support guidance.
- Clarified that compatible integrations read Central Config when implemented; the plugin does not
  make every Moodle plugin inherit credentials automatically.
- Clarified that Central Config stores credentials and does not consume AI credits itself.
- Aligned public release metadata with Moodle 4.0 to 5.0 support.

## Version 1.0.2 (December 2025)

### Bug Fix
- Corrected ZIP folder structure (aiconfig/) for proper Moodle installation
- Previous versions had files at root level instead of inside plugin folder

## Version 1.0.1 (December 2025)

### Role-Based Access Control
- Added support for `lmshsadmin` role to manage Site ID and API Key
- Settings page now checks for `local/aiconfig:manage` capability in addition to site admin access
- Custom roles with this capability can now configure AI Grader credentials

## Version 1.0.0 (December 2025)

### Initial Release
- Centralized Site ID and API Key configuration for all AI Grader ecosystem plugins
- Helper functions: `local_aiconfig_get_siteid()` and `local_aiconfig_get_apikey()`
- `local_aiconfig_is_configured()` function to check configuration status
- Priority-based fallback pattern: Central Config > Plugin-specific settings
- GDPR-compliant privacy provider
- Full Moodle 4.0 - 5.x compatibility

### Initial integration list
The following plugins were documented as integrations at the time of the initial release:
- AI Essay Grader (quiz_aigrader)
- AI Essay Maker (local_essaymaker)
- AI Knowledge Check (mod_knowledgecheck)
- AI Quiz (mod_aiquiz)
- AI Content Creator (mod_contentcreator)
- AI Practical Assessment (mod_practicalassessment)
- AI Verify ID (mod_verifyid)
- AI Video Conference (mod_aivideoconf)
- AI Moodle Support (local_moodlesupport)
- RTO Compliance (local_rtocompliance)

### Installation
1. Download local_aiconfig_v1.0.2.zip
2. Install via Site Administration > Plugins > Install plugins
3. Configure Site ID and API Key in Local plugins > AI Grader Central Config
4. Compatible plugins can read these credentials when their integration is enabled

### Granting Access to Custom Roles
To allow a custom role (e.g., `lmshsadmin`) to manage AI Grader settings:
1. Go to Site Administration → Users → Permissions → Define roles
2. Edit the role (or create a new one)
3. Grant the capability: `local/aiconfig:manage`
4. Users with this role can now access Central Config settings
