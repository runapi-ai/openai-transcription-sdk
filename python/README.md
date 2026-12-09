# OpenAI Transcription Python SDK for RunAPI

OpenAI-compatible audio transcription through RunAPI.

## Install

```bash
pip install runapi-openai-transcription
```

## Quick start

```python
from runapi.openai_transcription import OpenaiTranscriptionClient

client = OpenaiTranscriptionClient()  # reads RUNAPI_API_KEY, or pass api_key="sk-..."
result = client.speech_to_text.run("audio.mp3")
```

`run()` returns the same terminal result whether the request completes directly or is accepted for background processing. The result is a dictionary for JSON response formats and a string for text or subtitle formats. Call `subscribe(location)` to resume an accepted request from its opaque Task Result URL.

Keep `RUNAPI_API_KEY` in the environment or your secret manager; never commit API keys.

## Links

- Model page: https://runapi.ai/models/openai-transcription
- API reference: https://runapi.ai/docs/api/openai-transcription/speech-to-text
- SDK docs: https://runapi.ai/docs/resources/sdks
- Repository: https://github.com/runapi-ai/openai-transcription-sdk

## License

Licensed under the Apache License, Version 2.0.
