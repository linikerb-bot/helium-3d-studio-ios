# Helium · 3D Composer Studio (iOS Prototype)

Protótipo interativo mobile-first inspirado na demonstração **Helium · 3D Composer Studio** apresentada pelo Google em 18 de dezembro de 2026.

## Recursos principais
- Motor **100% Web Audio API** procedural (sem `<audio>` / `<video>` no modo principal) para evitar conflitos com `SpeechRecognition` no iOS Safari.
- Gerenciamento dinâmico de `navigator.audioSession` (`playback` / `play-and-record`) para contornar o modo silencioso e manter áudio + microfone simultâneos (incluindo AirPods).
- Controle contínuo por voz (`pt-BR` / `en-US`) com instância renovada e auto-restart WebKit.
- Modo **Cantarolar** (`getUserMedia` + autocorrelação → `topLine` MIDI quantizado na escala).
- Visualizador 3D neon em Canvas 2D + sobreposição `JSON_STREAM`.
- Painel **Compat. iOS** com diagnóstico em tempo real e motor WAV de reserva caso `AudioContext` esteja ausente.

> Protótipo independente e não oficial (sem afiliação com o Google).
