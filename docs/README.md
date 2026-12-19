<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <a href="https://stefanmschulz.github.io/3DTV">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/readme/banner-light.svg">
      <img src="assets/readme/banner-light.svg" width="100%" alt="3DTV: A Feedforward Interpolation Network for Real-Time View Synthesis (VISAPP 2027)">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://stefanmschulz.github.io/3DTV"><img src="https://img.shields.io/badge/Project-Page-0f766e?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjEwIi8%2BPHBhdGggZD0iTTEyIDJhMTQuNSAxNC41IDAgMCAwIDAgMjAgMTQuNSAxNC41IDAgMCAwIDAtMjAiLz48cGF0aCBkPSJNMiAxMmgyMCIvPjwvc3ZnPg%3D%3D&labelColor=161a1d" alt="Project page"></a>
  <a href="https://arxiv.org/pdf/2604.11211"><img src="https://img.shields.io/badge/Paper-PDF-0f766e?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xNSAySDZhMiAyIDAgMCAwLTIgMnYxNmEyIDIgMCAwIDAgMiAyaDEyYTIgMiAwIDAgMCAyLTJWN1oiLz48cGF0aCBkPSJNMTQgMnY0YTIgMiAwIDAgMCAyIDJoNCIvPjxwYXRoIGQ9Ik0xNiAxM0g4Ii8%2BPHBhdGggZD0iTTE2IDE3SDgiLz48cGF0aCBkPSJNMTAgOUg4Ii8%2BPC9zdmc%2B&labelColor=161a1d" alt="Paper (PDF)"></a>
  <a href="https://arxiv.org/abs/2604.11211"><img src="https://img.shields.io/badge/arXiv-2604.11211-0f766e?style=for-the-badge&logo=arxiv&logoColor=white&labelColor=161a1d" alt="arXiv"></a>
  <a href="https://github.com/StefanMSchulz/3DTV"><img src="https://img.shields.io/badge/Code-Soon-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161a1d" alt="Code on GitHub (soon)"></a>
</p>

<p align="center">
  Source of the project page for our VISAPP&nbsp;2027 paper.<br>
  3DTV synthesizes novel views from only three input cameras in a single feed-forward pass:<br>
  <b>40&nbsp;FPS</b> at 1024×1024 on an RTX&nbsp;4090, with <b>no per-scene training</b>.
</p>

<p align="center">
  <a href="https://stefanmschulz.github.io/3DTV#method">
    <img src="assets/figures/teaser.webp" width="80%" alt="3DTV overview: Delaunay view selection, depth-guided feed-forward synthesis and a comparison with GPS-Gaussian+">
  </a>
  <br>
  <sub>Delaunay view selection (left), depth-guided feed-forward synthesis (centre) and a comparison with GPS-Gaussian+ (right).</sub>
</p>
