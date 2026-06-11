If you want completely local, FREE model hosting and agent development on Windows 11 with a Ryzen 9 9900X and an NVIDIA RTX 5080, here’s the part nobody tells you:

You CAN do it.  
It CAN be fast.  
It CAN be stable.  
It CAN be 100% offline.  
It CAN be fully agent‑ready.

But only if you set it up correctly.

If you don’t?  
Windows will gleefully sabotage you, Ollama will gaslight you, Vulkan will pick the wrong GPU, and your Radeon iGPU will hijack everything like a drunk raccoon in a server room.

So here’s the ACTUAL, CORRECT, NO‑BULLSHIT way to run local AI models and build agents for free — without suffering like I did.

------------------------------------------------------------
STEP 1 — Disable the iGPU in BIOS (the “I’m done playing games” fix)
------------------------------------------------------------
Your Ryzen 9 9900X includes a Radeon RDNA3 iGPU.  
Windows LOVES this thing.  
Ollama LOVES this thing.  
Vulkan REALLY loves this thing.

Your RTX 5080?  
Ignored like a middle child.

If the iGPU is enabled, Ollama will:
- misidentify the Radeon iGPU as the “discrete GPU”
- misidentify the RTX 5080 as “integrated”
- load models into shared RAM instead of VRAM
- ignore CUDA entirely
- run 8–12x slower
- leave your 5080 sitting there doing absolutely nothing

So the fix is simple:
- Enter BIOS
- Disable the Radeon iGPU
- Plug your monitor into the RTX 5080 (NOT the motherboard)
- Boot back into Windows

Boom.  
Hybrid graphics eliminated.  
Chaos neutralized.

------------------------------------------------------------
STEP 2 — Clean out every broken Ollama install
------------------------------------------------------------
If you ever used the PowerShell installer, you have ghosts.

Delete these:

C:\Program Files\Ollama\
C:\Users\<you>\ollama\
C:\Users\<you>\.ollama\
C:\Users\<you>\AppData\Local\Ollama\

Kill all processes:
taskkill /IM "ollama*" /F

This removes:
- duplicate installs
- broken PATH entries
- old llama.cpp builds
- corrupted Vulkan metadata
- CPU fallback issues

------------------------------------------------------------
STEP 3 — Install ONLY the official MSI
------------------------------------------------------------
The MSI:
- installs the Windows service correctly
- registers the API
- sets PATH properly
- includes the correct CUDA‑enabled llama.cpp build
- avoids the Vulkan/iGPU mess entirely

This is the ONLY correct installer for Windows.

------------------------------------------------------------
STEP 4 — Install NVIDIA drivers + CUDA (fresh)
------------------------------------------------------------
After disabling the iGPU, reinstall:

- NVIDIA drivers (clean install)
- CUDA toolkit (matching version)
- Optional: cuDNN (not required for Ollama, but good for dev)

This ensures:
- CUDA backend loads correctly
- RTX 5080 is the only compute device
- VRAM is detected properly
- Tensor cores are enabled

------------------------------------------------------------
STEP 5 — Verify CUDA backend (the “am I crazy?” test)
------------------------------------------------------------
Run:

ollama run llama3.1 --verbose

You MUST see:

using CUDA backend  
GPU layers: X  
VRAM used: XXXX MB  

If you see:
- CPU backend → something is wrong
- Vulkan backend → something is VERY wrong

------------------------------------------------------------
STEP 6 — Build your agents locally (the fun part)
------------------------------------------------------------
Once CUDA is confirmed, you can run:

- Llama 3.1 8B, 70B, 405B (if you have the VRAM)
- DeepSeek models
- Qwen models
- Mistral models
- Code models
- Embedding models
- Vision models (if supported)

All locally.  
All free.  
All offline.  
All GPU‑accelerated.

Your RTX 5080 becomes a full AI workstation.

Your Ryzen 9 9900X handles everything else.

------------------------------------------------------------
STEP 7 — Use Ollama’s HTTP API for agent development
------------------------------------------------------------
Ollama exposes a simple local API:

http://localhost:11434/api

Your agents can:
- generate text
- run chat models
- embed text
- load custom models
- stream tokens
- run tools
- integrate with MCP
- integrate with Node
- integrate with Python
- integrate with ANYTHING

All without cloud fees.  
All without rate limits.  
All without API keys.

------------------------------------------------------------
STEP 8 — Build your agent stack (the “why we did all this” moment)
------------------------------------------------------------
With CUDA working and the iGPU gone, you can now build:

- local coding agents  
- local research agents  
- local RAG systems  
- local multi‑agent frameworks  
- local dev assistants  
- local automation bots  
- local MCP servers  
- local OpenAI‑style APIs  
- local chatbots  
- local copilots  

Everything runs on your hardware.  
Everything is free.  
Everything is private.  
Everything is fast.

------------------------------------------------------------
STEP 9 — Verify GPU usage (trust nothing)
------------------------------------------------------------
Run:

nvidia-smi -l 1

Then run an Ollama request.

You should see:
- VRAM spike by several GB
- GPU utilization increase
- CUDA processes appear

If VRAM stays near zero:
- you are NOT using the GPU
- something is wrong
- go back to Step 1

------------------------------------------------------------
STEP 10 — Enjoy your fully local AI workstation
------------------------------------------------------------
You now have:
- a Ryzen 9 9900X CPU
- a Radeon iGPU (disabled)
- an RTX 5080 doing all the AI work
- Ollama running CUDA
- llama.cpp optimized for NVIDIA
- zero cloud dependencies
- zero monthly fees
- zero privacy concerns
- full agent development capability

This is the setup everyone WANTS but nobody documents correctly.

Now it’s documented.
Now it’s reproducible.
Now it’s yours.
