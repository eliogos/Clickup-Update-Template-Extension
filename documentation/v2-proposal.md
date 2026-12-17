# V2 — Standalone Form Builder

## Product direction

V2 evolves the ClickUp Update Template userscript into a standalone web application.

The original userscript remains available in `main` while this direction is reviewed. V2 removes the dependency on ClickUp's DOM and the shortcut/modal injection workflow. Generated form output can instead be copied through the browser's native Clipboard API and pasted wherever it is needed.

## Core experience

### Home
A dashboard for:
- recently used forms
- recently created form templates
- lightweight usage analytics
- app updates / release notes

### Forms
The former **Editor** becomes **Forms**.

Users can create reusable form templates and compose them from rearrangeable blocks. A form is filled in, rendered into reusable output, and copied to the clipboard.

Initial block model should support the existing update-template use case while remaining generic enough for other workflows.

### Templates
Users can:
- create a template
- add/remove blocks
- reorder blocks
- configure block labels and values
- duplicate templates
- create a form from a template
- track recently used templates

### Radio
Keep the existing radio experience as an optional productivity feature in the standalone application.

### Analytics
Start local-first. Useful signals include:
- forms created
- forms completed/copied
- most-used templates
- recent activity

No sensitive form content should be required for analytics.

## Accounts and sync

Authentication and storage should remain separate concerns.

Possible identity providers:
- Google
- ClickUp, if its OAuth/user identity flow is useful to the eventual company deployment

Google Drive can be an **optional sync/storage provider** for a user's templates and settings rather than being treated as the application's identity system.

V2 should work without an account first where practical. Local data can be stored in IndexedDB and later synced after sign-in.

## Deployment

For the proposal/prototype phase, deploy from personal infrastructure:
- Cloudflare Workers/Pages, or
- Vercel

The architecture should remain portable so an approved version can later move to company infrastructure/site hosting.

## Migration from V1

### Keep / adapt
- form/update generation concepts
- variables
- drafts where they map to form instances
- appearance and typography settings
- accessibility preferences
- animation/motion work
- radio and waveform work
- useful template-building utilities

### Retire
- Tampermonkey metadata and resource loading
- ClickUp DOM integration
- ClickUp chat/editor discovery
- shortcut-triggered modal injection
- simulated paste
- popover detection used specifically for ClickUp
- assumptions that the application runs inside another website

## Proposed navigation

- Home
- Forms
- Templates
- Analytics
- Radio
- Settings
- About / Updates

## Implementation principles

- standalone, responsive web application
- local-first where practical
- native browser APIs before dependencies
- accessible keyboard and pointer interactions
- drag-and-drop must have an accessible non-drag alternative
- modular block schema so new block types can be added without rewriting the form engine
- preserve user privacy; do not upload form content merely for analytics
- keep deployment/provider-specific code behind small adapters

## Review scope

This branch establishes the V2 product direction. It intentionally preserves V1 on `main` so the standalone architecture can be reviewed before the existing ClickUp userscript is retired or migrated.
