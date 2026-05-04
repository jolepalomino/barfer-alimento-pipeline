# Funnel v6.3 · Barfer Alimento

Canonical funnel — 4 HTML + spec + README. CopyBundle-derived (zero direct LLM calls in this step).

## Archivos

- `vsl.html` — landing con VSL centrado + quiz inline 11-pasos 3-zonas.
- `booking.html` — Step 2. Sesión del lead personaliza header + profile + tier.
- `gracias.html` — Step 3. N1 video (7 bloques) + WA + stats + nurture.
- `nocalificado.html` — Flujo para leads disqualificados.
- `funnel-spec.json` — Spec completa (copy + quiz + scoring + bundle hash).

## Nuevo en v6.3

- Quiz questions generadas desde CopyBundle.quiz_questions (ya vienen en español
  primera persona, diacríticos fix'd, adaptadas al avatar).
- CTAs desde CopyBundle.cta_variants.
- Paleta CSS inyectada desde brand-kit.json (no más hardcode carbon-gold).
- N1 Gracias utiliza bundle.angles + bundle.proof_variants.

## Deploy a GHL

1. Reemplazar `rj3cl9odz6` en `vsl.html` con el media_id real.
2. Configurar `webhookUrl` + `locationId` en CONFIG object.
3. Cambiar redirect paths a producción: `./booking.html` → `/booking-page`.
4. Mapear custom fields en GHL (quiz_tipo_negocio, lht_quiz_score, etc).
5. Embebé el iframe del calendario GHL en `booking.html`.
6. Embebé el video N1 en `gracias.html`.
7. Confirmá que `wa.me/` es correcto.

## Changelog

- v6.3 (2026-05-04): CopyBundle-consuming — no direct LLM. brandKit palette injection.
- v6.2: Canonical rebuild desde neuro-funnel-vsl.html producción.
