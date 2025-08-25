# Configuration Guide

This document details all configuration options available in the Personal UGC Creator Workflow.

## AI Configuration

### Script Generation

```json
{
  "promptType": "define",
  "text": "Create a compelling 15-second faceless UGC video script...",
  "options": {
    "returnIntermediateSteps": false
  }
}
```

- `promptType`: Type of prompt (define, chat, etc.)
- `text`: Main prompt template
- `options`: Additional AI options

### Content Guidelines

- Keep scripts under 15 seconds
- Use natural, conversational language
- Include clear call-to-actions
- Focus on authentic experiences

## Video Settings

### Templates

```json
{
  "template": "base/ugc/lifestyle",
  "style": "natural",
  "captionPosition": "center"
}
```

Available Templates:
- `base/ugc/lifestyle`
- `base/ugc/product`
- `base/ugc/tutorial`
- `base/ugc/review`

### Voice Settings

```json
{
  "voiceId": "elevenlabs/eleven_multilingual_v2/FGY2WhTYpPnrIDTdsKH5"
}
```

### Animation

```json
{
  "animate_first_image": true,
  "animate_all": true,
  "text_to_image_model": "replicate/black-forest-labs/flux-dev",
  "image_to_video_model": "fal-ai/veo2/image-to-video"
}
```

## Platform Settings

### Instagram
```json
{
  "platform": "instagram",
  "contentType": "reel",
  "aspectRatio": "9:16"
}
```

### TikTok
```json
{
  "platform": "tiktok",
  "privacyLevel": "PUBLIC_TO_EVERYONE",
  "allowComments": true
}
```

### YouTube
```json
{
  "platform": "youtube",
  "privacy": "public",
  "notifySubscribers": true
}
```

## Scheduling

```json
{
  "schedule": {
    "type": "fixed",
    "time": "10:00",
    "timezone": "UTC"
  }
}
```

## Error Handling

```json
{
  "retryAttempts": 3,
  "retryDelay": 300,
  "errorNotification": true
}
```

## Performance Optimization

```json
{
  "caching": true,
  "cacheDuration": 3600,
  "parallel": true
}
```

## Environment Variables

Required variables:
- `BLOTATO_API_KEY`
- `OPENAI_API_KEY`
- `ELEVENLABS_API_KEY`

## Security Settings

```json
{
  "apiKeyEncryption": true,
  "secureConnections": true,
  "accessControl": {
    "enabled": true,
    "allowedIPs": []
  }
}
```

## Monitoring

```json
{
  "logging": {
    "level": "info",
    "format": "json"
  },
  "metrics": {
    "enabled": true,
    "interval": 60
  }
}
```

## Advanced Settings

See [Blotato API Documentation](https://help.blotato.com/api) for additional configuration options.
