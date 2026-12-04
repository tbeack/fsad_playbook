# CBP-845: Update Vertex AI row — guided setup on by default; HTTPS gateways fill model picker (rust-v0.174.0)

## Summary
Codex rust-v0.174.0 made terminal sign-in for Google Cloud Vertex AI and custom gateways available by default under "Sign in another way" — no need to enable `gcp_setup_wizard`. Compatible HTTPS gateways can now populate the model picker from their `/models` endpoint.

## Assessment
The Vertex AI row in the multi-provider table of `src/pages/codex.html` at ~line 1404 says:
> "As of rust-v0.167.0, enable `gcp_setup_wizard` to run a guided setup from the TUI under 'Sign in another way'"

This is now wrong. The guided setup is on by default and no longer requires `gcp_setup_wizard`. Update the row and add the `/models` endpoint note for custom gateways.

## Plan
In the Vertex AI table row (~line 1404):
1. Remove the `gcp_setup_wizard` opt-in requirement and replace it with a note that guided setup is on by default as of rust-v0.174.0.
2. Add: "Compatible HTTPS gateways can populate the model picker from their `/models` endpoint (rust-v0.174.0)."

## Acceptance Criteria
- The Vertex AI row no longer says you need to enable `gcp_setup_wizard`.
- The row notes that guided setup is on by default as of rust-v0.174.0.
- The `/models` endpoint note for custom gateways is present.
