This laptop can run Ollama, but it can only rely on the CPU, and it is only suitable for running small models (1B–3B parameters). The experience will be on the slower side, and the integrated graphics (Intel UHD 620) basically cannot provide effective acceleration.

## Conclusion: Can it run? What can it run?

Your configuration is 16GB RAM + i5-8365U (4 cores) + Intel UHD 620 integrated graphics. The key facts are:

- **Ollama itself can be installed:** Official requirements only need Windows 10 22H2+ and 4GB of disk space. Your Windows 11 meets the requirements.

- **Integrated graphics are essentially useless:** Intel UHD Graphics 620 is not on Intel's official support list, and the official response explicitly states that it is "too slow for LLM use cases" and recommends using the CPU. The "128MB dedicated video memory" you see is actually virtual reporting by the driver, and the real video memory is dynamically allocated from system RAM.

- **The CPU is the main force, but the speed is limited:** Running 7B–8B models on CPU typically only achieves 2–10 tokens/second. Your i5-8365U is a low-power processor (base frequency 1.6GHz), and the actual speed may be at the lower end of this range

## What models can it run?

Based on it's 15.8GB usable RAM, the following models are realistic choices:

|               Model                | Parameter Size | Approximate Runtime Memory |                           Feasibility                           |
| :--------------------------------: | :------------: | :------------------------: | :-------------------------------------------------------------: |
|            llama3.2:1b             |       1B       |        ~1.3–1.8 GB         |                  ✅ Very smooth, fast response                  |
|            llama3.2:3b             |       3B       |        ~2.6–3.2 GB         |     ✅ Recommended choice, balance of capability and speed      |
|             qwen2.5:3b             |       3B       |          ~2–3 GB           |                           ✅ Feasible                           |
|         qwen3:4b-instruct          |       4B       |    ~2.5 GB (file size)     |                ✅ Feasible, but slightly slower                 |
| 7B–8B models (such as llama3.1:8b) |      7–8B      |          ~5–6 GB           |        ⚠️ Can run, but slow (possibly 2–5 tokens/second)        |
|           13B and above            |      13B+      |           10GB+            | ❌ Not recommended, memory is tight and speed is extremely slow |

**Key basis:** A 3B model (Q4 quantization) requires approximately 2.37 GB of RAM at runtime; a 1B model requires approximately 1.76 GB. 16GB RAM is sufficient to accommodate 3B–4B models, but running 7B–8B models will leave less headroom, and simultaneous use with other applications may cause lag.

## Installation and Usage Recommendations

1. **Install Ollama:** Download and install from the official website, or run `irm https://ollama.com/install.ps1 | iex` in PowerShell.

2. **Start with small models:** First run ollama run llama3.2:3b to verify everything works, and feel the actual speed.

3. **Close background applications:** CPU inference competes for memory bandwidth and computing power; closing browsers and other heavy applications can significantly improve speed.

4. **Don't expect GPU acceleration:** Ollama will automatically detect the GPU, but UHD 620 either won't be recognized or will be very slow. Don't spend time trying to get the integrated graphics working; the CPU is the correct path.

**One-sentence summary:** This laptop can "run" Ollama and can "barely use" small models of 3B and below, but don't expect smooth conversation or complex task processing. If the project requires running models of 7B or above, this machine is not sufficient.
