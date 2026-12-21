# [Framemere](https://framemere.com)

Generate images and videos with one API key. Explore [models](https://framemere.com/models), check [pricing](https://framemere.com/pricing), or browse the [gallery](https://framemere.com/gallery).

## Start with the API

[Create an API key](https://framemere.com/dashboard/keys) and store it in your server environment as `FRAMEMERE_API_KEY`. List the models available to your account without starting a generation.

```sh
curl -fsS https://api.framemere.com/v1/models \
  -H "Authorization: Bearer $FRAMEMERE_API_KEY"
```

Use the exact model ID from the response. Billing depends on the model and its unit, such as a second of video, a clip or an image.

[Quickstart](https://framemere.com/docs) · [Image guide](https://framemere.com/docs/images) · [Video guide](https://framemere.com/docs/videos) · [API reference](https://framemere.com/docs/reference)

## Official SDKs

| Language | Repository |
| --- | --- |
| Python | [framemere-python](https://github.com/Framemere/framemere-python) |
| JavaScript and TypeScript | [framemere-js](https://github.com/Framemere/framemere-js) |
| Vercel AI SDK | [Framemere provider](https://github.com/Framemere/framemere-js/tree/main/packages/ai-sdk-provider) |
| Go | [framemere-go](https://github.com/Framemere/framemere-go) |

Existing applications can keep their package names and imports. Each repository includes installation instructions and examples.
