We generate the Swift code using swift-openapi-generator. As we apply complex transformations to the original OpenAPI specification, we use a Python tool to do this. Run the generation with 

```bash
make regenerate
```

As this is a Swift package, you can find the code of the Swift package dependencies in the ".build/checkouts/" directory. Look at that folder when you need to understand how to use the code from the Swift package dependencies.


The package exposes DeepgramTypes and Deepgram, with package traits `URLSession`
(default) and `AsyncHTTPClient` (opt-in) gating transport dependencies and factories
in Sources/Deepgram/. Keep transport imports guarded by `#if URLSession` /
`#if AsyncHTTPClient` and out of Types. Swift 6.2 or newer is required by the
resolved dependency graph; migration was verified with Swift 6.4.

Import Deepgram and use the factory enabled by your active trait(s):

```swift
let urlSessionClient = Client.urlSession(
    serverURL: URL(string: "https://api.deepgram.com")!,
    authentication: .apiKey(apiKey)
)
let asyncHTTPClient = Client.asyncHTTPClient(
    serverURL: URL(string: "https://api.deepgram.com")!,
    authentication: .apiKey(apiKey)
)
```

The shared authentication middleware prefixes ApiKeyAuth values with `Token `.
Keep this Deepgram customization when changing authentication. JWTs use `.bearer`.
The upstream spec omits security requirements; keep the root authentication
alternatives in the overlay. Regenerate operation security metadata rather than
editing Authentication/GeneratedSecurity/OperationSecurity.swift directly.
The old DeepgramTypes.AuthenticationMiddleware(apiKey:) was removed; callers use
Deepgram.AuthenticationMiddleware(authentication:) or factory authentication.

Both factories and the authenticating custom-transport initializer default to
Configuration(dateTranscoder: DeepgramDateTranscoder()), accepting ISO-8601
with or without fractional seconds. Preserve explicit configuration forwarding.
Standalone JSONDecoder needs its own dateDecodingStrategy.

After regeneration, run `swift build` and `make test-offline`. These checks cover
Token/JWT authentication, missing credentials, dynamic credential providers,
whole- and fractional-second response decoding through all client helpers, and caller overrides.
Factory date tests use a middleware response fixture; authentication tests use a
terminal mock transport. No live service is contacted.
The preserved transcription test is opt-in through DEEPGRAM_RUN_LIVE_TESTS=1;
never run it without explicit intent or print local credentials. Preserve existing
local sample files. The live test reads credentials from ProcessInfo, avoiding
branch-based package dependencies. Do not read `.env` during offline verification.

Generated sources are split into Types+*.swift by the resolved generator. Keep
manual changes outside GeneratedSources. `make regenerate` preserves existing
factory helpers, overlay, tests, documentation, and manifest.
