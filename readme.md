# Tradutor Offline para usar LLM offline OLLAMA

- 1° criar ambiente virtual
```
python -m venv venv
```
- 2° Instalação de Bibliotecas (via pip, no venv):
```
pip install pyaudio speechrecognition vosk requests pyttsx3 pydub 
```
- 3° Baixe modelos Vosk:

Vá para https://alphacephei.com/vosk/models, baixe ex: vosk-model-pt-0.3 (para PT), vosk-model-en-us-0.22 (EN), vosk-model-es-0.42 (ES). 
Descompacte em pasta models/ no projeto. (Instruirei no código como carregar baseado na língua fonte).

- 4° Configuração de Áudio do Sistema:

Windows: Ative "Stereo Mix" em Som > Gravação (clique direito > Mostrar dispositivos desabilitados).
Linux: Use pactl load-module module-loopback para loopback.
macOS: Instale BlackHole ou Loopback (gratuito), configure como input.


- 5° Ollama: 
Vá ao site Ollama e baixe um modelo rapido e instale.
