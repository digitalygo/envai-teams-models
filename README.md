# Envai Teams Models

Public model catalog for Envai Teams. It has no root index or default model. Consumers discover JSON arrays from a single Git revision under <inference provider>/<lab>/models.json (or <inference provider>/models.json for a direct provider). The identity is the pair of inference_provider and model_id; the latter is the exact ID accepted by that inference provider.

## OpenRouter

- routing.only is a comma-separated string of OpenRouter provider or endpoint slugs. Parse and trim it into provider.only on the request. This is an allowlist, not a priority order. A base slug can include variants or regions from the same provider; use the full slug when a specific variant is required. Do not retry outside the allowlist. See [OpenRouter routing](https://openrouter.ai/docs/guides/routing/provider-selection).
- pricing is a flat object of finite nonnegative JSON numbers. Token rates (prompt, completion and any listed cache rates) are **per token**, not per million tokens. Initial values come from the standard or explicitly selected first-party [OpenRouter endpoint](https://openrouter.ai/docs/api/api-reference/endpoints/list-all-endpoints-for-a-model), not the router-wide aggregate. They are a reference snapshot, not a guarantee of effective charges: overrides, promotions and service tiers may change actual rates. Consumers decide currency, conversion and billing. An absent price is not zero.
- Description text is based on the [OpenRouter model description](https://openrouter.ai/docs/api/api-reference/models/list-all-models-and-their-properties). When adding a model, provide an Italian translation if upstream doesn't provide one. Consumers discover endpoint-specific limits and supported parameters at runtime rather than inferring them from the description.
- Before adding a model, check its exact ID and confirm that the requested lab actually serves that ID on OpenRouter. If only resellers are available, do not add a reseller fallback implicitly.
