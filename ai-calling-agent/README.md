# SK AI Calling Agent — development MVP

Isolated Node service; existing Android and backend remain unchanged. Not production ready. No live phone calls have been tested.

## Run
Node 22+, npm install, npm test (syntax check only), npm start. Deploy this directory as a separate persistent web service. GET /health shows readiness. Do not use free sleeping instances for production telephony.

## Environment (set through hosting secret manager; never commit keys)
PORT, MONGODB_URI, AGENT_DB=sk_ai_calls, ADMIN_TOKEN (random 32+ characters), STREAM_SECRET (random 32+ characters), OPENAI_API_KEY, OPENAI_REALTIME_MODEL=gpt-realtime, AI_VOICE=coral, EXOTEL_ACCOUNT_SID, EXOTEL_API_KEY, EXOTEL_API_TOKEN, EXOTEL_CALLER_ID, PUBLIC_WSS_URL=wss://your-host/voice, OUTBOUND_ENABLED=false.

Exotel must provision an authorized Indian voice number and AgentStream access. Configure inbound Voicebot applet to 8 kHz PCM and the /voice WSS endpoint with token query parameter. Confirm provider-specific authentication and IP allowlisting, secure URL logs and rotate secrets. Outbound uses Connect Voice AI; verify actual account's transport, request fields, caller identity and commercial calling eligibility before activation. No recording is stored. Request records expire after 30 days.

## Operator API
All admin requests require Authorization: Bearer ADMIN_TOKEN. POST /admin/consent accepts number (+91 mobile E.164), allowed boolean and documented evidence. POST /admin/call accepts number and requires authorized consent and enabled outbound; daily cooldown and local 10–18 hour guard. GET /admin/calls returns recent requests. Consent is not a substitute for provider DLT/DND compliance; validate before enabling. Opt-out pauses outbound until operator reconciles the correct customer identity. No automated bulk calls. Operator dashboard and opt-out reconciliation UI are pending.

## Integration gates
MIS-Both- exposes /api/customers, /api/orders, /api/enquiry and /api/paymentfollowup in MISBackend/index.js. Do not expose these wholesale to the model. Add authenticated scoped service endpoints and verify identity using a separate approved workflow before private order/payment lookups. Add idempotent lead creation and call outcome sync.
Metabsp uses official Meta Cloud API with authenticated tenant-scoped queues. Add a narrow integration for approved templates, explicit WhatsApp opt-in, correct tenant/number and delivery status. Do not treat queue acceptance as delivery. Currently record_request only saves a staff-review item in the agent database; no WhatsApp or MIS actions are executed. Human live transfer and payment follow-up are also not implemented.

## Before production
Verify inbound/outbound on a consenting test number, audio sample rates and interruptions, error/reconnect/timeout behavior, secret and caller identity handling, opt-out, access controls, abuse limits and billing caps, Mongo isolation, provider callbacks and legal compliance. Add integration and automated tests, dashboard with role controls, secure provider allowlist, verified MIS/MetaBSP integration, transfer flow and monitoring. Do not merge or deploy production until reviewed and tested.
