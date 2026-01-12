GFBS-Auralis Wiki

Overview

GFBS-Auralis is a sophisticated Minecraft mod that provides advanced 3D audio management capabilities. It offers a client-side sound engine with server-side control, enabling dynamic sound playback with precise spatial positioning, parameter control, and network synchronization.

Features

• Advanced 3D Audio: Real-time spatial sound with distance attenuation

• Network Synchronization: Server-controlled sound playback across multiple clients

• Dynamic Parameter Control: Real-time adjustment of volume, pitch, speed, position, and more

• Priority-based Sound Management: Intelligent sound eviction for optimal resource usage

• Cross-dimensional Support: Automatic sound synchronization when players change dimensions

• Developer API: Comprehensive API for mod developers

User Guide (Commands)

Basic Sound Control

Play a Sound
/gfbs_auralis play <sound> <id> <volume> <pitch> <speed> <static> <position> <looping> <priority> <min-distance> <max-distance> [targets]


Pause a Sound
/gfbs_auralis pause <id> [targets]


Stop a Sound
/gfbs_auralis stop <id> [targets]


Parameter Adjustment

Set Volume
/gfbs_auralis regulating volume <id> <volume> [targets]


Set Pitch
/gfbs_auralis regulating pitch <id> <pitch> [targets]


Set Position
/gfbs_auralis regulating position <id> <x> <y> <z> [targets]


Set Looping
/gfbs_auralis regulating looping <id> <true|false> [targets]


Developer Guide

Server API Usage

The AuralisServerApi class provides static methods for server-side sound control:
// Play sound to specific players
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

// Control existing sounds
AuralisServerApi.pauseSound("sound_id", targets);
AuralisServerApi.stopSound("sound_id", targets);
AuralisServerApi.setVolume("sound_id", 0.5f, targets);


Client API Integration

For client-side sound manipulation, use the AuralisApi:
// Check if engine is initialized
if (AuralisApi.isInitialized()) {
    // Create and control sound instances
    AuralisSoundInstance sound = AuralisApi.create(soundEvent);
    sound.setVolume(1.0f)
         .setPitch(1.0f)
         .setPosition(vec3)
         .setLooping(true);
    
    AuralisSoundInstance.bind(sound);
    sound.play();
}


Architecture

Core Components

1. AuralisAL: OpenAL wrapper managing audio context and device
2. AuralisEngine: Main sound engine handling instance management
3. OpenALSourcePool: Resource pool for OpenAL audio sources
4. SoundBufferCache: Cache for decoded audio buffers
5. NetworkHandler: Packet system for client-server communication

Network Protocol

The mod uses a custom packet system (SoundControlPacket) with the following actions:
• PLAY: Initiate sound playback

• PAUSE/STOP: Control playback state

• SET_* actions: Modify sound parameters in real-time

Configuration

Server-side configuration via GFBsAuralisConfig:
# Maximum concurrent sounds per player
maxConcurrentSounds=16

# Default volume setting
defaultVolume=1.0

# Enable remote sound playback
enableRemoteSounds=true


Technical Details

Sound Processing Pipeline

1. Decoding: OGG Vorbis files decoded to PCM via OggVorbisDecoder
2. Buffering: PCM data cached in SoundBufferCache
3. Source Management: OpenALSourcePool handles OpenAL source allocation
4. Spatial Processing: Real-time distance attenuation and 3D positioning
5. Network Sync: Client-state synchronization via network packets

Priority System

Sounds are managed by priority (0-100):
• Higher priority sounds are less likely to be evicted

• Non-looping, low-priority sounds are evicted first when resources are limited

• Automatic recycling of stopped sound sources

Best Practices

For Users

• Use descriptive IDs for easy sound management

• Set appropriate min/max distances for spatial effects

• Use priorities to ensure important sounds aren't interrupted

• Consider performance impact of too many concurrent sounds

For Developers

• Always check AuralisApi.isInitialized() before API calls

• Release sound instances properly when no longer needed

• Use appropriate sound formats (OGG Vorbis recommended)

• Handle network latency in real-time sound applications

Troubleshooting

Common Issues:
• "Engine not initialized": Mod is still loading or client-side only

• "No free OpenAL sources": Too many concurrent sounds, increase pool size or adjust priorities

• Sound not playing: Check resource location and file permissions

• Network sync issues: Verify player connection and packet handlers

Compatibility

• Minecraft Version: 1.20.1+ (Forge)

• Dependencies: LWJGL OpenAL, Forge Network API

• Client-side only for sound processing

• Server-side for sound control and synchronization

- This document was written by AI.