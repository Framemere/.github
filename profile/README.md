# Framemere

Generate video and images through a single API. Use one key to check which models you can call, submit tasks and download results. Billing depends on the model and is measured per second, per clip or per image.

[Documentation](https://tokport.io/docs) · [Pricing](https://tokport.io/pricing) · [API keys](https://tokport.io/dashboard/keys)

## Check access before generating

Set `FRAMEMERE_API_URL` to the API origin for your account without a trailing slash or `/v1`. Store `FRAMEMERE_API_KEY` in your server environment. This request lists available model IDs without starting a generation.

```bash
curl -fsS "$FRAMEMERE_API_URL/v1/models" \
  -H "Authorization: Bearer $FRAMEMERE_API_KEY"
```

To generate a video, send a prompt and model ID to `POST /v1/videos`. Save the returned task ID, poll `GET /v1/videos/{id}` and download the MP4 from `GET /v1/videos/{id}/content` when the status is `completed`.

[Video guide](https://tokport.io/docs/videos) · [Image guide](https://tokport.io/docs/images) · [OpenAPI](https://tokport.io/api/openapi) · [MCP](https://tokport.io/docs/mcp)

## Official SDKs

Existing package names and import paths remain compatible with earlier releases. See each repository for installation and examples.

| Language | Install | Repo |
| --- | --- | --- |
| Python | `pip install tokport` | [Framemere/tokport-python](https://github.com/Framemere/tokport-python) |
| TypeScript / JavaScript | `npm install @tokport/client` | [Framemere/tokport-js](https://github.com/Framemere/tokport-js) |
| Vercel AI SDK | `npm install @tokport/ai-sdk-provider` | [Framemere/tokport-js](https://github.com/Framemere/tokport-js/tree/main/packages/ai-sdk-provider) |
| Go | `go get github.com/TokPort/tokport-go` | [Framemere/tokport-go](https://github.com/Framemere/tokport-go) |

## Free tools

- [Cost calculator](https://tokport.io/tools/cost-calculator?utm_source=github&utm_medium=org_profile): estimate your monthly spend
- [Aspect ratio calculator](https://tokport.io/tools/aspect-ratio-calculator?utm_source=github&utm_medium=org_profile)
- [Prompt generator](https://tokport.io/tools/prompt-generator?utm_source=github&utm_medium=org_profile)
