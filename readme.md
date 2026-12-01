# The Benchmark AI · Transcriber Audio to text (powered by Qwen3-ASR)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thebenchmarkai/qwen-asr/blob/main/transcriber.ipynb)

Transcribes video and audio (10 minutes to 1 h 30 min) with word-level timings, and exports subtitles as SRT, VTT, ASS, TXT, JSON and CSV.

Version 1.0 · Calibration 1.0. [Versión en español](#español)

## Quick start

1. Click the badge above. Colab asks you to sign in with a Google account.
2. **Runtime › Change runtime type › GPU.** Use an NVIDIA GPU with at least 15 GB of VRAM. The release has been tested only on a T4 (free Colab); other GPUs have not been tested.
3. **Runtime › Run all.**
4. The first run downloads the package from this repository's release, installs PyTorch and downloads the models (about 6.1 GiB) into the Colab session. Models are downloaded again in every new session, so it takes a while. The loader shows each step with the time it measured. Keep the tab open.
5. When the loader finishes, the interface appears below it. Upload a video or audio file (up to 50 GiB), choose the language (or leave auto-detect), the subtitle styles and the formats, and press **Start transcription**.

If the interface does not appear, read the status line under the cell: it names the step that failed.

## What you get

- Subtitles in SRT, VTT, ASS, TXT, JSON and CSV, with one line per subtitle.
- Spanish and English, horizontal and vertical. Japanese, horizontal only.
- Duration from 10 minutes to 1 h 30 min. Outside that range, it warns and still processes.
- With Google Drive connected, jobs and the timing history are saved in `MyDrive/The Benchmark AI/Transcriber/`; the models are not. An interrupted job can be resumed from **Unfinished jobs**.

## Models

- Qwen3-ASR-1.7B and Qwen3-ForcedAligner-0.6B, downloaded from [Hugging Face](https://huggingface.co/Qwen) in each new session (Apache-2.0). No token is needed.
- Speaker identification is not available in this version. It uses pyannote.audio and will be enabled in a later version, once it has been tested in Colab with a token of its own.

## Privacy and security

- The source code is not published. The app is distributed as compiled binaries (`.so`) inside the release's ZIP.
- The notebook checks the ZIP's SHA-256 before using it. If the downloaded file does not match, the notebook asks you to upload the right file, and it stops if that one does not match either.
- The package runs in your Colab session. If you connect Google Drive, jobs and the timing history are saved there.
- The uploaded video is deleted from the server once its audio is extracted, unless you burn the subtitles into it (that keeps the original file in the session). The job's working copy of the audio is deleted when the job finishes.
- Besides Python packages from PyPI and ffmpeg from the Ubuntu package archive (apt), the notebook downloads only the package from GitHub and the models from Hugging Face.
- The interface loads the Inter typeface from Google Fonts. Your browser makes that request when the page opens; without it, the system font is used.

## Known limitations

- Word timings are not yet validated with real human speech. The calibration is described in [docs/calibracion.md](docs/calibracion.md).
- Subtitles are shown in blocks: several words of a block appear together, and many appear before they are spoken (sometimes more than a second).
- The timing corrections C-01 and C-02 are off by default. C-05 (trims silences at word edges) is on by default and still needs validation with real speech.
- Japanese vertical subtitles are not calibrated and are skipped with a notice.
- The English reading speed is provisional.
- Speaker identification has not been tested in Colab, and this version does not install pyannote.audio.

## Reporting problems

- Security issues: use the **Security** tab of this repository and report a vulnerability.
- Other questions: [thebenchmarkai.com](https://www.thebenchmarkai.com).

## Credits

- Qwen3-ASR and Qwen3-ForcedAligner by the Qwen team, Alibaba: [github.com/qwenlm/qwen3-asr](https://github.com/qwenlm/qwen3-asr).
- qwen-asr, transformers, accelerate, nagisa, PyTorch, ffmpeg and the other components listed in [notice](notice).

## License

PolyForm Noncommercial 1.0.0. Noncommercial use only. Commercial use requires a separate license from The Benchmark AI. See [license](license).

## Follow

[YouTube](https://www.youtube.com/@thebenchmarkai) · [Facebook](https://www.facebook.com/thebenchmarkai) · [Website](https://www.thebenchmarkai.com) · [Instagram](https://www.instagram.com/thebenchmarkai)

---

## Español

Transcribe video y audio (de 10 minutos a 1 h 30 min) con tiempos por palabra, y exporta subtítulos en SRT, VTT, ASS, TXT, JSON y CSV.

Versión 1.0 · Calibración 1.0. [English version](#the-benchmark-ai--transcriber-audio-to-text-powered-by-qwen3-asr)

### Inicio rápido

1. Haz clic en el botón de arriba. Colab pide iniciar sesión con una cuenta de Google.
2. **Entorno de ejecución › Cambiar tipo de entorno › GPU.** Usa una GPU NVIDIA con al menos 15 GB de VRAM. La versión se ha probado solo con una T4 (gratis en Colab); las demás GPU no se han probado.
3. **Entorno de ejecución › Ejecutar todo.**
4. La primera vez, el cuaderno descarga el paquete de la Release de este repositorio, instala PyTorch y descarga los modelos (unos 6,1 GiB) en la sesión de Colab. Los modelos se vuelven a descargar en cada sesión nueva, así que tarda. El cargador muestra cada paso con el tiempo que midió. Mantén la pestaña abierta.
5. Al terminar el cargador, la interfaz aparece debajo. Sube un video o audio (hasta 50 GiB), elige el idioma (o la detección automática), los estilos y los formatos, y pulsa **Iniciar transcripción**.

Si la interfaz no aparece, lee la línea de estado debajo de la celda: indica el paso que falló.

### Qué obtienes

- Subtítulos en SRT, VTT, ASS, TXT, JSON y CSV, con una línea por subtítulo.
- Español e inglés, horizontal y vertical. Japonés, solo horizontal.
- Duración de 10 minutos a 1 h 30 min. Fuera de ese rango avisa y procesa igual.
- Con Google Drive conectado, los trabajos y el historial de tiempos se guardan en `MyDrive/The Benchmark AI/Transcriber/`; los modelos no. Un trabajo interrumpido se reanuda desde **Trabajos pendientes**.

### Modelos

- Qwen3-ASR-1.7B y Qwen3-ForcedAligner-0.6B, descargados desde [Hugging Face](https://huggingface.co/Qwen) en cada sesión nueva (Apache-2.0). No se necesita token.
- La identificación de hablantes no está disponible en esta versión. Usa pyannote.audio y se activará en una versión posterior, cuando se pruebe en Colab con un token propio.

### Privacidad y seguridad

- El código fuente no se publica. La aplicación se distribuye como binarios compilados (`.so`) dentro del ZIP de la Release.
- El cuaderno comprueba el sha256 del ZIP antes de usarlo. Si el archivo descargado no coincide, te pide subir el correcto, y se detiene si ese tampoco coincide.
- El paquete se ejecuta en tu sesión de Colab. Si conectas Google Drive, ahí se guardan los trabajos y el historial de tiempos.
- El video subido se borra del servidor al extraer su audio, salvo que grabes los subtítulos en él (así el original se conserva en la sesión). La copia de audio de trabajo se borra al terminar el trabajo.
- Además de los paquetes de Python desde PyPI y de ffmpeg desde el archivo de paquetes de Ubuntu (apt), el cuaderno solo descarga el paquete de GitHub y los modelos de Hugging Face.
- La interfaz carga la tipografía Inter desde Google Fonts. Tu navegador hace esa petición al abrir la página; sin ella, se usa la letra del sistema.

### Limitaciones conocidas

- Los tiempos por palabra todavía no están validados con voz humana real. La calibración se describe en [docs/calibracion.md](docs/calibracion.md).
- Los subtítulos se muestran por bloques: varias palabras de un bloque aparecen juntas, y muchas se ven antes de decirse (a veces más de un segundo).
- Las correcciones de tiempo C-01 y C-02 están desactivadas por defecto. C-05 (recorta los silencios en los bordes de palabra) está activa por defecto y todavía debe validarse con voz humana real.
- Los subtítulos verticales en japonés no están calibrados y se omiten con un aviso.
- La velocidad de lectura en inglés es provisional.
- La identificación de hablantes no se ha probado en Colab, y esta versión no instala pyannote.audio.

### Reportar problemas

- Problemas de seguridad: usa la pestaña **Security** de este repositorio y reporta una vulnerabilidad.
- Otras preguntas: [thebenchmarkai.com](https://www.thebenchmarkai.com).

### Créditos

- Qwen3-ASR y Qwen3-ForcedAligner, del equipo Qwen de Alibaba: [github.com/qwenlm/qwen3-asr](https://github.com/qwenlm/qwen3-asr).
- qwen-asr, transformers, accelerate, nagisa, PyTorch, ffmpeg y los demás componentes de [notice](notice).

### Licencia

PolyForm Noncommercial 1.0.0. Solo uso no comercial. El uso comercial requiere una licencia aparte de The Benchmark AI. Consulta [license](license).

### Síguenos

[YouTube](https://www.youtube.com/@thebenchmarkai) · [Facebook](https://www.facebook.com/thebenchmarkai) · [Sitio web](https://www.thebenchmarkai.com) · [Instagram](https://www.instagram.com/thebenchmarkai)
