# OpenAI Transcription Ruby SDK for RunAPI

OpenAI-compatible audio transcription through RunAPI.

## Install

```bash
gem install runapi-openai-transcription
```

## Quick start

```ruby
require "runapi/openai_transcription"

client = RunApi::OpenaiTranscription::Client.new # reads RUNAPI_API_KEY
result = client.speech_to_text.run(file: "audio.mp3")
```

The result is a Hash for JSON response formats and a String for text or subtitle formats. Keep `RUNAPI_API_KEY` in the environment or your secret manager; never commit API keys.

## Links

- Model page: https://runapi.ai/models/openai-transcription
- API reference: https://runapi.ai/docs/api/openai-transcription/speech-to-text
- SDK docs: https://runapi.ai/docs/resources/sdks
- Repository: https://github.com/runapi-ai/openai-transcription-sdk

## License

Licensed under the Apache License, Version 2.0.
