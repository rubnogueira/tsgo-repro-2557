#### Repro TSGO 2557

- pnpm install
- Open `outside-root-on-purpose.ts`, click the line etc (not sure if it's related but it was one of my first clues).
- Start typing quickly and erase quickly the import of the `service1/index.ts` like the video. (it is easy to notice with the extension usernamehw.errorlens).
- Eventually it will stop working.

In this repro it takes time to reproduce, but in a real codebase it can happen quickly.

<video src="https://github.com/user-attachments/assets/b4c8ad61-6493-42a3-a044-65dfe2f23d11">