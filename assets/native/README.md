# Bibliotecas por plataforma

Las bibliotecas nativas se incluyen en los paquetes de cada versión de [Releases](https://github.com/extramz/Overpowered-Bomberman-Releases/releases). El catálogo de recursos comunes no instala código ejecutable.

| Directorio | Uso |
| --- | --- |
| windows/x64 | DLL de Windows x64. El controlador input_sdl3 usa SDL3.dll. |
| linux/x64 | Reservado para bibliotecas .so de Linux. |
| macos/x64 | Reservado para bibliotecas .dylib de macOS Intel. |
| macos/arm64 | Reservado para bibliotecas .dylib de Apple Silicon. |
| android/arm64-v8a | ABI de 64 bits de Android. Las bibliotecas se integran en el APK. |
| android/armeabi-v7a | ABI de 32 bits de Android. Las bibliotecas se integran en el APK. |

Los directorios reservados indican la organización prevista. La disponibilidad de cada plataforma se consulta en los archivos de la versión publicada.
