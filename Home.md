# GFBS-Auralis Wiki

## Overview

GFBS-Auralis is a sophisticated Minecraft mod that provides advanced 3D audio management capabilities. It offers a client-side sound engine with server-side control, enabling dynamic sound playback with precise spatial positioning, parameter control, and network synchronization.

- **Mod ID**: `gfbs_auralis`
- **Version**: 1.2.0
- **Minecraft**: 1.20.1 (Forge 47.4.13)

## Features

- **Advanced 3D Audio**: Real-time spatial sound with distance attenuation
- **Streaming Playback**: Real-time decoded playback for long audio files, conserving memory
- **Tween Animation System**: Smooth parameter transitions with multiple easing styles
- **Network Synchronization**: Server-controlled sound playback across multiple clients
- **Dynamic Parameter Control**: Real-time adjustment of volume, pitch, speed, position, and more
- **Bind System**: Attach sound sources to entities or block positions for automatic tracking
- **Priority-based Sound Management**: Intelligent sound eviction for optimal resource usage
- **Plugin System**: Extensible architecture for third-party plugins
- **Audio Processor API**: Custom PCM audio processing (EQ, reverb, etc.)
- **HRTF Support**: Optional OpenAL HRTF for enhanced spatial audio
- **Cross-dimensional Support**: Automatic sound synchronization when players change dimensions
- **Developer API**: Comprehensive API for mod developers

## User Guide (Commands)

### Basic Sound Control

**Play a Sound (Decoded Mode)**
```bash
/gfbs_auralis play <sound> <id> <volume> <pitch> <speed> <static> <position> <looping> <priority> <min-distance> <max-distance> [targets]
```

**Play a Sound (Streamed Mode)**
```bash
/gfbs_auralis streamed_play <sound> <id> <volume> <pitch> <speed> <static> <position> <looping> <priority> <min-distance> <max-distance> [targets]
```

**Pause a Sound**
```bash
/gfbs_auralis pause <id> [targets]
```

**Stop a Sound**
```bash
/gfbs_auralis stop <id> [targets]
```

### Parameter Adjustment

**Set Volume**
```bash
/gfbs_auralis regulating volume <id> <volume> [targets]
```

**Set Pitch**
```bash
/gfbs_auralis regulating pitch <id> <pitch> [targets]
```

**Set Speed**
```bash
/gfbs_auralis regulating speed <id> <speed> [targets]
```

**Set Position**
```bash
/gfbs_auralis regulating position <id> <x> <y> <z> [targets]
```

**Set Static**
```bash
/gfbs_auralis regulating static <id> <true|false> [targets]
```

**Set Looping**
```bash
/gfbs_auralis regulating looping <id> <true|false> [targets]
```

**Set Priority**
```bash
/gfbs_auralis regulating priority <id> <priority> [targets]
```

**Set Min Distance**
```bash
/gfbs_auralis regulating min-distance <id> <distance> [targets]
```

**Set Max Distance**
```bash
/gfbs_auralis regulating max-distance <id> <distance> [targets]
```

### Tween Animation

Smoothly transition sound parameters over time with easing:

```bash
/gfbs_auralis tween volume <id> <duration> <value> [easing-style] [easing-direction] [targets]
/gfbs_auralis tween pitch <id> <duration> <value> [easing-style] [easing-direction] [targets]
/gfbs_auralis tween speed <id> <duration> <value> [easing-style] [easing-direction] [targets]
/gfbs_auralis tween position <id> <duration> <x> <y> <z> [easing-style] [easing-direction] [targets]
/gfbs_auralis tween min-distance <id> <duration> <value> [easing-style] [easing-direction] [targets]
/gfbs_auralis tween max-distance <id> <duration> <value> [easing-style] [easing-direction] [targets]
```

Easing styles: `linear`, `quad`, `cubic`, `quart`, `quint`, `sine`, `expo`, `circ`, `back`, `elastic`, `bounce`
Easing directions: `in`, `out`, `in_out`

### Bind System

**Bind to Entity**
```bash
/gfbs_auralis bind <id> entity <target_entity> [targets]
```

**Bind to Block**
```bash
/gfbs_auralis bind <id> block <pos> [targets]
```

**Unbind**
```bash
/gfbs_auralis unbind <id> [targets]
```

## Developer Guide

### Server API Usage

The `AuralisServerApi` class provides static methods for server-side sound control:

```java
// Play sound (decoded mode)
AuralisServerApi.playSound(
    "sound_id",           // Unique identifier
    soundEventId,         // ResourceLocation of sound event
    1.0f,                 // Volume (0.0-2.0)
    1.0f,                 // Pitch (0.5-2.0)
    1.0f,                 // Speed (0.1-5.0)
    false,                // Static positioning
    new Vec3(x, y, z),    // 3D position
    false,                // Looping
    50,                   // Priority (0-100)
    1.0f,                 // Minimum distance
    48.0f,                // Maximum distance
    targetPlayers         // Collection of ServerPlayer
);

// Play sound (streamed mode)
AuralisServerApi.playStreamedSound("sound_id", soundEventId, 1.0f, 1.0f, 1.0f,
    false, new Vec3(x, y, z), false, 50, 1.0f, 48.0f, targetPlayers);

// Control existing sounds
AuralisServerApi.pauseSound("sound_id", targets);
AuralisServerApi.stopSound("sound_id", targets);
AuralisServerApi.setVolume("sound_id", 0.5f, targets);
AuralisServerApi.setPitch("sound_id", 1.2f, targets);
AuralisServerApi.setPosition("sound_id", new Vec3(x, y, z), targets);

// Tween animation
AuralisServerApi.tween("sound_id", TweenControlPacket.Property.VOLUME, 0.5, 2.0f, targets);
AuralisServerApi.tweenPosition("sound_id", new Vec3(x, y, z), 3.0f, targets);

// Bind system
AuralisServerApi.bindEntity("sound_id", entityId, targets);
AuralisServerApi.bindBlock("sound_id", blockPos, targets);
AuralisServerApi.unbind("sound_id", targets);
```

## Configuration

Server-side configuration via `GFBsAuralisConfig`:

```properties
# Maximum concurrent sounds per player
maxConcurrentSounds=256

# Default volume setting
defaultVolume=1.0

# Enable remote sound playback
enableRemoteSounds=true

# Allow client->server sound state sync (not recommended)
allowClientSync=false
```

Client-side configuration:

```properties
# Maximum OpenAL sources (0 = auto-detect)
maxSources=0

# Reserve sources for vanilla sound engine
reserveSourcesForVanilla=8

# PCM chunk size for streamed sounds
streamedChunkSize=32768

# Maximum decoded PCM bytes for streamed sounds
maxStreamedBytes=16777216

# Distance attenuation curve exponent (1.0 = linear)
attenuationExponent=1.35

# Per-tick volume smoothing factor
volumeSmoothing=0.35

# Enable OpenAL HRTF if supported
enableHrtf=false
```

## Technical Details

### Sound Processing Pipeline

1. **Decoding**: OGG Vorbis files decoded to PCM via `OggVorbisDecoder`
2. **Audio Processing**: Registered `AudioProcessor` instances modify PCM data in-place
3. **Buffering**: PCM data cached in `SoundBufferCache`
4. **Source Management**: `OpenALSourcePool` handles OpenAL source allocation
5. **Spatial Processing**: Real-time distance attenuation and 3D positioning
6. **Network Sync**: Client-state synchronization via network packets

### Priority System

Sounds are managed by priority (0-100):
- Higher priority sounds are less likely to be evicted
- Non-looping, low-priority sounds are evicted first when resources are limited
- Automatic recycling of stopped sound sources

## For Users
- Use descriptive IDs for easy sound management
- Set appropriate min/max distances for spatial effects
- Use `streamed_play` for long audio files (music, ambience) to save memory
- Use `tween` commands for smooth transitions instead of abrupt parameter changes
- Use `bind` to keep sounds attached to moving entities or block positions
- Use priorities to ensure important sounds aren't interrupted
- Consider performance impact of too many concurrent sounds

## For Developers
- Always check `AuralisApi.isInitialized()` before API calls
- Prefer async creation (`createAsync` / `createStreamedAsync`) over synchronous
- Always `bind()` before `play()`, and `unbind()` after `stop()`
- `AudioProcessor.process()` runs on the audio thread — keep it fast, avoid blocking I/O
- Release sound instances properly when no longer needed
- Use appropriate sound formats (OGG Vorbis required)
- Handle network latency in real-time sound applications

## Compatibility

- Minecraft Version: 1.20.1 (Forge 47.4.13)
- Dependencies: LWJGL OpenAL, Forge Network API, SpongePowered Mixin (0.8.5)
- Client-side only for sound processing
- Server-side for sound control and synchronization

#### This document was written by AI.
