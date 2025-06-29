> [!IMPORTANT]
> Please note Zodiac is in a very incomplete demonstration state. Generating from speech recording, image generation, and full support for clipboard copying are not yet implemented, only the process of evaluating paths for models, text generation, and pasting in and out of console. Please check in with us as we continue to grow, or read about <A href="https://github.com/darkshapes/sdbx/wiki/Contribute">contributing</a>.

<img alt="A screenshot of two grey text fields. At the top, someone has entered 'What is crystalline intelligence vs liquid intelligence?' The bottom shows a reply stating 'Crystalline intelligence refers to traditional, rule-based knowledge acquisition and application. It's like a well-structured database where information is stored in a rigid format, similar to a crystal lattice. This type of intelligence excels in well-defined tasks with clear rules, such as chess or trivia games.
Liquid intelligence, on the other hand, represents adaptability and the ability to navigate uncertainty. It's dynamic and flexible, much like liquid, allowing individuals to thrive in novel situations requiring creativity, problem-solving, and social skills. This form of intelligence is increasingly valuable in our rapidly changing world where many tasks don't have straightforward solutions. Both forms of intelligence are important and serve different purposes, reflecting the evolving nature of human cognition and the diverse demands of modern life.'" src="https://github.com/darkshapes/zodiac/blob/main/img_src/screenshot.png">

To use Zodiac, you can use at least one of [Ollama](https://ollama.com/), [LMStudio](http://lmstudio.ai/), [Jan](https://jan.ai) [Cortex](http://cortex.so), [Llamafile](http://github.com/Mozilla-Ocho/llamafile), or [vLLM](https://github.com/vllm-project/vllm) sdbx (not yet! but soon) or a local HuggingFace cache (not yet! but soon...)
> > **All Systems (Optional)**<br>
> > ****[Install UV](https://github.com/astral-sh/uv#installation)****<br>
> > ****Run local LLMs: <br>****
Type into the top field, then adjust top and bottom input and output settings on the left. Left click or press tab key to focus out of top field, then tap **\`** (grave accent) to send your message along. To clear the log or any received input, hold shift and tap `backspace`. If you want to pick specific models, the box on the right lists available models that convert selected input to output. You can choose a model to add or remove it in the preferred list, indicated by the `*`.

The system can be served to a mobile device on the LAN (see `textual serve` command below). Because the interface runs in terminal console, Zodiac can also be run via ssh from a remotely-accessed computer.

### Keyboard Reference:
```
        Enter        : Send Input
        ALT-Backspace: Clear input
        `            : Begin recording audio
        Space        : Playback audio
        ESC          : Cancel Generation
        ESC/Ctrl-Qx2 : Quit
        Ctrl-Z       : Undo
        Ctrl-Shift-Z : Redo
        Ctrl-C       : Copy (only in console mode)
        Ctrl-V/⌘-V   : Paste (only in console mode)
        Ctrl-X       : Cut (only in console mode)
        Tab          : Switch Focus
Up/Down Arrow        : Change Option
```


### CLI Commands
```
zodiac  [-h] [-n] [-t]            = Run Zodiac in the current terminal window
  -h, --help   show this help message and exit
  -n, --net    Allow network access (for downloading requirements)
  -t, --trace  Enable full tracelogging
textual     console [-x EVENTS]              = Start a live console logging session (use before textual --dev/textual serve --dev)
textual     serve [--dev] zodiac             = Host a local server for web browser     (shows CSS edits live, reFRESH for Python edits)
textual     run --dev zodiac/__init__.py     = Run in command prompt using dev options (shows CSS edits live, reLAUNCH for Python edits)
astra                                        = Live graph pathing and feature diagnostic
```

> [!WARNING]
> Be aware that even though Zodiac is local first, huggingface/litellm/operating system may not be set up this way. Zodiac changes the options in Python, but you can also change environment settings to ensure that you are only using cached data before the program launches:
>
> <details ><summary>Linux/MacOS</summary>
>
> ```
> export HF_HUB_DISABLE_TELEMETRY=1
> export HF_HUB_OFFLINE=1
> export DISABLE_END_USER_COST_TRACKING=True
> export TELEMETRY=False
> ```
>  </details>
>
> <details ><summary>Windows</summary>
>
> ```
> set HF_HUB_DISABLE_TELEMETRY=1
> set HF_HUB_OFFLINE=1
> set DISABLE_END_USER_COST_TRACKING=True
> set TELEMETRY=False
> ```
>  </details>

Zodiac works by graphing available local model services, then pathing a route through the graph to complete the user request. The system relies heavily on the [Textual](https://github.com/Textualize/textual), [dspy](https://github.com/stanfordnlp/dspy), and [networkx](https://github.com/networkx/networkx) libraries.

Currently we support models hosted using:
- [Ollama](https://ollama.com/)
- [LMStudio](http://lmstudio.ai/)
- [Cortex](http://cortex.so)
- [Llamafile](http://github.com/Mozilla-Ocho/llamafile)

Support is being considered for:
[TensorBlock](https://github.com/TensorBlock/TensorBlock-Studio) and [VLLM](https://github.com/vllm-project/vllm) (Compile-only for cpu).

Support is planned for:
- STS/TTS/Image/Video/LoRA models and MLX from Huggingface/CivitAI/ModelScope using <a href="https://github.com/darkshapes/sdbx">sdbx</a>
- Model recognition for non-diffusers standards using <a href="https://github.com/darkshapes/nnll">nnll</a>
- No-code node-graph workflow modification using <a href="https://github.com/darkshapes/singularity">Singularity</a>