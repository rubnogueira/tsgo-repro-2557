#### Repro TSGO 2557

1 - pnpm install
2 - Open `outside-root-on-purpose.ts`, click the line etc (not sure if it's related but it was one of my first clues).
3 - Start typing quickly and erase quickly the import of the `service1/index.ts` like the video. (it is easy to notice with the extension usernamehw.errorlens).
4 - Eventually it will stop working.

In this repro it takes time to reproduce, but in a real codebase it can happen quickly.

<video src="https://github.com/rubnogueira/tsgo-repro-2557/raw/refs/heads/main/repro-2557.mp4">