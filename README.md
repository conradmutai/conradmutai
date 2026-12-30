# Hey, I'm Conrad

I'm a Computer Science student at Western University (graduating May 2028), and most of what's on here comes from me wanting to know how something actually works, so I end up building it from scratch. That's mainly been machine learning, and C++ and OpenGL when I want to work closer to the hardware.

**Looking for a Summer 2027 internship in software or machine learning engineering, ideally in Toronto or Vancouver.**

[Website](https://conradmutai.com) · [LinkedIn](https://www.linkedin.com/in/conradmutai) · [Email](mailto:conrad.mutai@gmail.com)

## What I'm working on

- **[I.N.T.A.C.T](https://github.com/Western-Artificial-Intelligence/I.N.T.A.C.T)** with Western AI: checking whether the circuits found in GPT-2 small still do their job once the weights are rounded to fewer bits. I've worked on finding the induction circuit, the metrics, and activation patching.
- **CUDA:** just getting started, and the first goal is a matmul kernel that I can profile against PyTorch.

## Projects

| Project | What it is | Built with |
| --- | --- | --- |
| **[Voxel Engine](https://github.com/conradmutai/Voxel-Engine)** | A Minecraft-style engine with infinite terrain, chunks loaded and meshed on a thread pool, and compressed saves to disk | C++, OpenGL |
| **[Autograd Engine](https://github.com/conradmutai/autograd-engine)** | Reverse-mode autodiff on NumPy arrays. Loss curves match PyTorch to within 1e-15 over 200 steps | Python, NumPy |
| **[Football Analysis Tool](https://github.com/conradmutai/Football-Tactical-Intelligence-and-Analysis-Tool)** | Takes match footage and works out player tracking, teams, possession and formations | Python, YOLO, OpenCV |
| **[Mini GPT-2](https://github.com/conradmutai/mini-gpt-2)** | A small transformer with the attention and blocks written by hand, trained on Formula 1 Wikipedia articles | Python, PyTorch |
| **[CNN From Scratch](https://github.com/conradmutai/CNN-From-Scratch)** | A CNN with backprop, BatchNorm and Adam all done by hand, reaching 98% test accuracy on MNIST | Python, NumPy |

My favourite bug so far was in that CNN: I wrote Adam's bias correction as `1/(beta**t)`, and it quietly skewed the whole training run without throwing a single error.

## What I use

**Languages:** Python, C++, C, Java, TypeScript, ARM assembly

**Tools:** PyTorch, TensorFlow, NumPy, OpenCV, OpenGL, Git

---

Away from the editor I'm usually at the gym, watching sports, or [writing far too much about One Piece](https://conradmutai.com/journal).
